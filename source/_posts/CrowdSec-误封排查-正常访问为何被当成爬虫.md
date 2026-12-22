---
title: "CrowdSec 误封排查：正常访问为何被当成爬虫"
date: "2026-12-23 01:00:00"
tags:
- macos
- 网络
- tailscale
- crowdsec
- 运维
index_img: "/images/thumbs/mac-network-debug-cover.webp"
---

换了 Wi-Fi 之后，Mac 上浏览器打不开 `https://home.example.com:8443/`，同域的 `nas.home.example.com:8443` 也打不开。刚开始以为是新网络的问题，后来发现服务在别的网络能访问，绕过代理也能访问，只有浏览器时好时坏。最后抓包定位到：公网 IP 被服务端的 CrowdSec 封了。

本文记录这次排查。文中的域名、IP 和端口都替换成了示例值。

<!-- more -->

## 现象

- Mac 接入新的 Wi-Fi，公网 IPv4 和 IPv6 都换了。
- 浏览器打开 `home.example.com:8443` 和 `nas.home.example.com:8443`，一直转圈，最后超时。
- 同一台 Mac 上执行 `curl --noproxy '*' https://home.example.com:8443/` 能拿到 302，`nas` 能拿到 200。
- 过一会浏览器偶尔又能打开，但刷新几次又不行。

## 先看代理和 DNS

Mac 开着系统代理（Clash Verge），Chrome 的请求会先到本机代理端口。Clash 日志里有一条很直接的报错：

```text
dial tcp 198.51.100.10:8443: i/o timeout
```

`198.51.100.10` 是 `home.example.com` 的公网 A 记录。也就是说，浏览器这条请求被解析到了公网 IP，然后直连超时。

同一时间，Tailscale 本身是正常的：

```bash
tailscale status
dig @<tailnet-dns> home.example.com
```

系统 DNS 会把 `home.example.com` 解析到 tailnet 内的地址，`curl --noproxy '*'` 也是走这个地址，所以能通。浏览器和 curl 看起来访问的是同一个域名，实际走的是两条完全不同的路径：

| 路径 | 解析结果 | 结果 |
| --- | --- | --- |
| 系统 DNS + 不走代理 | tailnet 地址 | 302，正常 |
| 系统代理 + Clash 自己的 DNS | 公网 IP | 超时 |

Clash 的规则里有 `GEOIP,CN` 直连，域名请求在匹配 GeoIP 之前会先解析；解析到公网 IP 后命中直连，于是请求打向了新网络到不了的那个公网地址。规则里的 `IP-CIDR,100.64.0.0/10,DIRECT,no-resolve` 对域名请求不会先做解析，所以没有把这条路径拦住。

另外还发现一个独立的问题：内网 DNS 控制面里配置的通配子域名 extra record 没有真正生效，`nas.home.example.com` 即使查询 tailnet DNS 也会返回公网 IP。这会让 `nas` 更容易走公网路径，但它不是最终原因——因为即使绕开代理，`home` 也仍然会时好时坏。

## 公网入口到底通不通

为了确认是不是新网络到不了公网入口，找了一台公网云主机测试：

```bash
nc -vz 198.51.100.10 8443
curl --resolve home.example.com:8443:198.51.100.10 \
  https://home.example.com:8443/
```

云主机上端口能连，curl 返回 302。说明公网入口和服务本身都是好的。

回到 Mac 所在的新网络，现象又不一样：

- `ping 198.51.100.10` 有回复；
- 到 22 端口是 `Connection refused`，能收到 RST；
- 到 80、443、8443 都是超时；
- IPv6 解析出了 AAAA，但直接 `no route to host`。

能收到 ICMP 回复和 RST，至少说明路由没有整体黑洞；但目标端口不回包。这里已经不太像“运营商把整个 IP 封了”，更像是服务端按来源地址做了过滤。

## 抓包：包到了服务器，但没有回包

先在路由器上抓：

```bash
tcpdump -ni any 'tcp port 8443 and host <client-public-ip>'
```

能看到来自当前公网出口的 SYN 从 WAN 进来，被 DNAT 到内网服务器，再从 LAN 发出去。也就是说端口转发这一步是正常的。

再到服务器上抓：

```bash
tcpdump -ni any 'tcp port 8443 and host <client-public-ip>'
```

SYN 已经到达服务器的网卡，但服务器没有回 SYN-ACK。Caddy 在 `*:8443` 上监听，系统防火墙的 INPUT 也是放行的。包已经到了，应用层却不回，剩下的可能就是内核里的丢包规则。

查看 iptables：

```bash
sudo iptables -L CROWDSEC_CHAIN -n -v
```

有一条规则把 `crowdsec-blacklists-1` 集合里的源地址直接 DROP，而且计数器一直在涨。再查集合：

```bash
sudo ipset test crowdsec-blacklists-1 <client-public-ip>
sudo cscli decisions list
```

当前公网 IP 确实在黑名单里。`cscli decisions list` 显示一条 ban：

- 场景：`crowdsecurity/http-crawl-non_statics`
- 事件数：44
- 时长：4 小时

## 为什么正常访问会被判成爬虫

看告警详情：

```bash
sudo cscli alerts inspect <alert-id>
```

告警发生在约 2 秒内，44 个请求都是 GET，状态码 304，URI 都是首页的图标接口：

```text
/api/card/icon/<id>
```

这些请求来自 Chrome，不是脚本。但 CrowdSec 的 `http-crawl-non_statics` 会把非静态资源的 GET/HEAD 按唯一文件名计数；首页图标接口没有静态文件扩展名，所以也被算进去了。场景用的是 leaky bucket：

```text
capacity: 40
leakspeed: 0.5s
distinct: evt.Parsed.file_name
```

44 个不同图标在 2 秒内到达，0.5 秒漏掉一个事件，桶里净增约 40 个，刚好溢出，于是触发 4 小时 ban。换成大白话：正常打开一次首页，图标请求太多，被安全组件误判成了批量抓取。

这也解释了为什么浏览器“时好时坏”：走 Tailscale 的请求，源地址是 tailnet 内网地址；走云主机代理的请求，源地址是云主机的公网地址。这两个地址都不在黑名单里，所以能通。只有走新网络公网出口的请求，源地址正好是被 ban 的那个 IP，才会超时。

所以“换了网络之后连不上”只是表象。换网络换了源 IP，而首页加载触发了 CrowdSec，新的源 IP 被 ban 了。

## 处理

先临时解封当前 IP：

```bash
sudo cscli decisions delete -i <client-public-ip>
```

删除后等几秒，`ipset test` 不再命中；从 Mac 直连公网入口，`home` 返回 302，`nas` 返回 200。

为了避免再次误伤，后面又做了两件事：

1. 在 Caddy 的 access log 里读取登录用户字段 `user_id`，给已登录用户加了一条 CrowdSec 白名单，认证流量不再进入后续场景计数。
2. 把 `http-crawl-non_statics` 的 `capacity` 从 40 调到 500，`leakspeed` 从 0.5s 调到 0.2s，给未认证流量留出余量。

顺便记一下参数的含义：`capacity` 是桶容量，`leakspeed` 是漏出事件的间隔，不是 QPS 限流器。`leakspeed: 0.5s` 表示每 0.5 秒漏掉一个事件，不是“只允许每秒 2 个请求”。总请求数可以远高于这个值，只有符合场景过滤条件、且按 `distinct` 去重后的事件才会入桶。

## 复盘

- 同一个域名在不同解析器下可能指向不同地址。系统 DNS、Tailscale split DNS、代理软件自己的 DNS 要分开看；`curl --noproxy '*'` 和走代理的请求不一定是同一条路。
- 判断公网入口是否正常，最好换一个网络或云主机测试。当前客户端访问失败，不等于服务端挂了。
- ICMP 能通、特定 TCP 端口超时，说明不是简单的路由黑洞。两端同时抓包，可以看到包到底到了路由器还是服务器，以及回包有没有出来。
- 服务端有 CrowdSec、WAF 或按来源 IP 的封禁时，换网络、换出口的表现会很像“新网络不通”。看 `cscli decisions`、`iptables` 和 `ipset` 比反复重启服务有用。
- 正常的页面加载也可能触发爬虫检测。图标、缩略图、API 请求数量一多，非静态资源的唯一文件名就会快速填满泄漏桶；告警里的 URI 和状态码能直接说明问题。

这次从“新网络到不了公网 IP”一路查到“SYN 到了服务器却被 DROP”，最后落在一条 4 小时的 CrowdSec 误封上。问题不在网络，也不在 Tailscale，而在服务端把一次正常的首页加载当成了爬虫。
