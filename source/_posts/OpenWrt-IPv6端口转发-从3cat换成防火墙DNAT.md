---
title: "OpenWrt IPv6 端口转发：从 3cat 换成防火墙 DNAT"
date: "2026-12-22 16:55:00"
tags:
- openwrt
- ipv6
- caddy
- 运维
index_img: "/images/thumbs/openwrt-ipv6-dnat-cover.webp"
---

之前 IPv6 的入口一直是用 OpenWrt 上的 3cat 转发的。DDNS 的 AAAA 记录指向路由器，3cat 监听端口，再把 TCP 连接转发到内网的 Caddy。IPv4 走的是防火墙端口转发，所以 Caddy 日志里记录的是真实客户端地址；IPv6 走 3cat，日志里永远是路由器的内网地址。

原因是 3cat 底层的 3proxy tcppm 做的是 TCP 代理：客户端连到路由器，路由器再新建一条到 Caddy 的连接。Caddy 看到的是路由器，不是客户端。tcppm 也没有 PROXY protocol 之类的选项，只改 Caddy 配置解决不了。

<!-- more -->

## 为什么换成 DNAT

要让 Caddy 看到客户端源地址，转发必须在网络层做。防火墙的 IPv6 DNAT 会把数据包的目的地址改成内网服务器地址，源地址不动；回包时再由 conntrack 做反向 NAT。这样 Caddy 收到的连接源地址就是客户端原来的 IPv6 地址。

IPv6 没有 IPv4 那种地址枯竭问题，通常不需要靠 NAT 才能上网。这里的 DNAT 只做入站端口映射，和 IPv4 的端口转发是同一套 conntrack 机制：内核记录“谁连了哪个端口、该转给谁”，回包时再按记录改回去。它不终结 TCP，所以 Caddy 看到的对端就是真实客户端。

| 方案 | 结果 |
| --- | --- |
| 3cat / 3proxy tcppm | TCP 代理，源 IP 丢失，不支持 PROXY protocol |
| HAProxy + PROXY protocol | 能保留源 IP，但多一个进程，Caddy 也要开 listener wrapper |
| 防火墙 IPv6 DNAT | 不增加进程，源 IP 保留；需要给 ULA 配一条默认路由 |

我最后选了第三种。

DNAT 的目标不能写服务器的 GUA。家庭宽带的 IPv6 前缀通常由 PPPoE 拨号后下发，重拨或运营商调整后会变，写死 GUA 的规则迟早失效。所以内网服务器的地址用 ULA，前缀固定，例如 `fd00:1::/48`。

整个方案分四步：

1. 在 OpenWrt 上开 DHCPv6，给内网服务器分配固定的 ULA 后缀。
2. 加一条源地址为 ULA 前缀的 IPv6 默认路由。
3. 在防火墙里加 IPv6 端口转发，目标写服务器的 ULA。
4. 停掉 3cat 对应的实例，保留配置作为回滚。

动手前先备份 `/etc/config/network`、`/etc/config/firewall` 和 `/etc/config/3cat`。

## 1. ULA 和 DHCPv6 静态租约

OpenWrt 的 ULA 前缀在「网络 → 接口 → 全局网络选项」里，配置项是 `network.globals.ula_prefix`。本文用 `fd00:1::/48` 举例。

### 为什么是 ULA

IPv6 地址有 128 位，按用途分几类：

| 类型 | 前缀 | 用途 |
| --- | --- | --- |
| 全球单播（GUA） | `2000::/3` | 公网可路由，由 ISP 下发；家庭宽带的前缀会随拨号变化 |
| 唯一本地地址（ULA） | `fc00::/7`（当前使用 `fd00::/8`） | 类似 IPv4 私有地址，只在本地/内网路由，不进入公网 |
| 链路本地 | `fe80::/10` | 同一链路内使用，RA、NDP、下一跳；不能跨路由器 |
| 组播 | `ff00::/8` | IPv6 没有广播，NDP/RA 等都靠组播 |
| 环回 | `::1/128` | 本机 |

ULA 的定义在 [RFC 4193](https://www.rfc-editor.org/rfc/rfc4193)。`fc00::/7` 里有一位 L 标志：L=1 才是当前可用的 `fd00::/8`，L=0 的 `fc00::/8` 保留未分配，所以实际使用的是 `fd00::/8`。一个 ULA 前缀的结构大致是：

```text
| 7 bit FC | L=1 | 40 bit Global ID | 16 bit Subnet ID | 64 bit Interface ID |
|<-------- 48 bit 前缀 -------->|
```

`fd00::/48` 是其中 Global ID 全 0 的特例。它合法、够短、好记，适合家里只有一张网的情况；但 RFC 4193 建议 Global ID 随机生成，避免以后把两个 ULA 网络接在一起时地址冲突。OpenWrt 首次启动时会运行 [`12_network-generate-ula`](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/etc/uci-defaults/12_network-generate-ula)，默认生成的是随机的 `fdXX:XXXX:XXXX::/48`，不是固定的 `fd00::/48`。本文用 `fd00:1::/48` 是为了演示简单；如果你的网络以后会和别的 ULA 站点互联，建议换一个随机前缀。

### 打开 DHCPv6

「网络 → 接口 → LAN → DHCP 服务器 → IPv6 设置」里改：

- DHCPv6 服务：服务器模式
- RA-Service：服务器模式
- RA Flags：管理配置 (M) + 其他配置 (O)
- Enable SLAAC：保持开启

这四个选项经常一起勾上，但作用不一样：

| 选项 | 作用 | 为什么这么选 |
| --- | --- | --- |
| DHCPv6 服务：服务器模式 | 路由器作为 DHCPv6 服务器，响应客户端的 IA_NA / IA_PD 请求，分配地址、前缀和 DNS 等 | 静态租约和地址池都靠它；关掉就只剩 SLAAC |
| RA-Service：服务器模式 | 路由器周期性地发 Router Advertisement，通告前缀、默认路由和 M/O 标志 | IPv6 主机靠 RA 发现网络；关掉 RA，主机可能连默认路由都没有 |
| RA Flags：M + O | M（Managed）告诉主机“去 DHCPv6 要地址”，O（Other）告诉主机“去 DHCPv6 要 DNS/域名等其他配置” | 要让客户端知道有 DHCPv6 服务，至少得让它看到 M 或 O |
| Enable SLAAC：保持开启 | 主机用 RA 里的前缀自己生成地址，也就是无状态自动配置 | 保持兼容；开 M 不会自动关 SLAAC，客户端可能同时有一个 SLAAC 地址和一个 DHCPv6 地址 |

M 和 O 只是 RA 里的标志位，真正分配地址的是 DHCPv6 服务；RA 负责“通告”，DHCPv6 负责“发地址”。两者都开并不冲突。SLAAC 生成的地址后缀通常来自 EUI-64 或隐私扩展，和静态租约里的 `hostid` 不是一回事。如果只想让服务器用 DHCPv6 地址，可以在服务器上单独关掉 SLAAC，或者在客户端里禁用自动配置；路由器端不必为了这一台机器关掉 M。

UCI：

```bash
uci set dhcp.lan.dhcpv6='server'
uci add_list dhcp.lan.ra_flags='managed-config'
uci commit dhcp
/etc/init.d/odhcpd reload
```

`ra_flags` 是 list，已有的 `other-config` 不要重复添加。

### 固定后缀

「网络 → DHCP/DNS → 静态地址分配」里找到主机，编辑「IPv6 后缀（16 进制）」。比如要 `::10`，填 `0010`。LuCI 的校验要求偶数位十六进制，填 `10` 会报错，写 `0010` 等价。

这里的 `10` 是十六进制，等于十进制的 16；`0010` 只是补足偶数位。DHCPv6 给主机分配的是单个 `/128` 地址，不是把整个 `/64` 分给它。`hostid` 只决定接口标识的低位，前缀仍然来自 RA/DHCPv6 当前通告的前缀。

UCI（把 `@host[0]` 换成实际的主机段）：

```bash
uci set dhcp.@host[0].hostid='0010'
uci commit dhcp
/etc/init.d/odhcpd reload
```

odhcpd 会把这个后缀套用到所有有效前缀上，所以服务器会同时拿到 GUA 的 `2001:db8:1::10/128` 和 ULA 的 `fd00:1::10/128`。GUA 前缀仍然会变，但 ULA 是固定的。

### DUID 的问题

DHCPv6 服务器不是只按 MAC 找静态租约的。协议里的客户端标识是 DUID，odhcpd 会先按 DUID + IAID 匹配，匹配不到再尝试从 DUID 里提取 MAC。常见的 DUID 有几种：DUID-LLT（1）和 DUID-LL（3）里带 MAC；DUID-EN（2）是厂商号加厂商自定义 ID；DUID-UUID（4）是一个 UUID。只有带 MAC 的那两种，才能让“只填 MAC”的静态租约自动匹配上。

我遇到的 Linux 服务器用的是 systemd-networkd，默认生成了 DUID-EN（厂商号是 systemd 的 43793，后面跟 machine-id 的哈希）。静态租约里只填了 MAC，匹配不上，结果它从动态池里拿了个随机的后缀，不是配置里写的那个。DUID-EN 的好处是换网卡也不变；坏处是它和 MAC 没有关系。

可以在路由器的租约表里看 DUID：

```bash
ubus call dhcp ipv6leases
```

然后在静态地址分配里把 DUID 填上：

```bash
uci set dhcp.@host[0].duid='00020000abcd000102030405060708'
uci commit dhcp
/etc/init.d/odhcpd reload
```

只填 DUID 也行，不一定要同时填 MAC。反过来，如果客户端是 Windows、macOS 或多数 NAS，DUID 里带 MAC，只填 MAC 通常就能匹配。旧版 odhcpd 的 `mac` 字段只接受一个字符串，写多个 MAC 的 list 可能匹配不上，这种情况直接填 DUID 更稳。

改完后，已经拿到旧租约的客户端不一定马上换地址，需要让它重新申请。systemd-networkd 可以用：

```bash
sudo networkctl reconfigure eth0
```

我用的 systemd 版本里，`networkctl renew` 只续 DHCPv4，不会触发 DHCPv6。也可以直接重启 `systemd-networkd`。其他系统就重启对应的 DHCPv6 客户端。

验证：

```bash
ip -6 addr show eth0 | grep fd00
```

应该能看到 `fd00:1::10/128`。

## 2. 给 ULA 加一条默认路由

这一步很容易漏。DNAT 本身是通的，但回包会出问题。

OpenWrt 的 IPv6 默认路由通常长这样：

```text
default from 2001:db8:1::/64 via fe80::1 dev pppoe-wan
```

注意前面的 `from`。这条路由只匹配源地址在 `2001:db8:1::/64` 里的包。DNAT 之后，内网服务器回包的源地址是 ULA，路由器查路由时会发现没有匹配的默认路由：

IPv6 一台主机可能同时有 GUA、ULA、链路本地等多个前缀，所以 Linux 支持按源地址选路由。OpenWrt 把 WAN 的默认路由限定在 WAN 前缀内，避免 ULA 或其他来源的包误用这条路由；代价就是 ULA 回包需要自己的一条默认路由。这个查找发生在反向 NAT 之前，源地址还是 `fd00:1::10`，找不到路由就直接 `Network unreachable` 了。

```text
RTNETLINK answers: Network unreachable
```

所以需要加一条：

```text
default from fd00:1::/48 dev pppoe-wan
```

在 LuCI 里是「网络 → 路由 → 静态 IPv6 路由 → 添加」：

- 接口：`wan`
- 路由类型：`unicast`
- 目标：`::/0`
- 网关：留空（PPPoE 下会生成 link-scope 路由；不是 PPPoE 就填上游网关）
- 高级设置里的「源 / Source」：`fd00:1::/48`
- metric：默认或 1024 都行

对应的 UCI：

```text
config route6
    option interface 'wan'
    option target '::/0'
    option source 'fd00:1::/48'
```

这里有个容易误会的地方：LuCI 把 `source` 解释成「preferred source address」，但 netifd 对 IPv6 实际写入的是 `RTA_SRC`，也就是 `from` 语义，正好是我们要的源前缀约束。如果要的是 `RTA_PREFSRC`（首选源地址），这个字段不适用。OpenWrt [issue #13720](https://github.com/openwrt/openwrt/issues/13720) 说的就是这个区别。

应用后验证：

```bash
ip -6 route show | grep 'from fd00:1::/48'
ip -6 route get 2001:db8:ffff::1 from fd00:1::10
```

第二条不应该再报 `Network unreachable`，而应该显示走 `pppoe-wan`。

网关留空依赖 netifd 在 PPPoE 接口上生成 link-scope 路由。如果没生成，就填当前 IPv6 默认路由的下一跳；如果上游 BRAS 的 link-local 地址会变，可以再写 hotplug 脚本在 `wan_6` up/update 时更新。也可以试试把 WAN 接口的 `sourcefilter` 关掉，但不同 OpenWrt 版本行为不太一样，我没有把这个当主方案。

## 3. 防火墙加 IPv6 DNAT

「网络 → 防火墙 → 端口转发 → 添加」：

- 名称：`web-v6`
- 协议：TCP（需要 HTTP/3 再选 UDP）
- 限制地址族：IPv6 only
- 源区域：`wan`
- 外部端口：`8443`
- 内部区域：`lan`
- 内部 IP：`fd00:1::10`
- 内部端口：`8443`

对应的 UCI：

```text
config redirect
    option name 'web-v6'
    option target 'DNAT'
    option src 'wan'
    option dest 'lan'
    option family 'ipv6'
    option proto 'tcp'
    option src_dport '8443'
    option dest_ip 'fd00:1::10'
    option dest_port '8443'
```

原来的 IPv4 端口转发保留，再单独加一条 IPv6-only 的规则。不要选「IPv4 和 IPv6」然后填 IPv6 目标地址，LuCI 会报地址族不匹配。

IPv6 本身不需要 NAT 才能上网；这里的 NAT 只是入站端口映射。fw4 的 IPv6 DNAT 写在 nftables 的 `dstnat_wan` 链里，包被改写目的地址后再进入 `forward_wan`。默认规则里已经有 `ct status dnat accept`，所以不用再单独写 forward 规则。

这里用的是端口转发（DNAT），不是「通信规则」。通信规则只是 filter，负责放行到路由器自己的流量，不会把包转给内网服务器。

如果服务要 HTTP/3，协议选 TCP+UDP，或者再补一条 UDP 的 redirect。只加 TCP 的话 HTTP/3 不通，浏览器会回退到 HTTP/2。

## 4. 停用 3cat，确认服务监听 IPv6

「服务 → 3cat」里把对应实例的「启用」取消，保存并应用。对应的配置不要删，留着回滚。

UCI：

```bash
uci set 3cat.<instance>.enabled='0'
uci commit 3cat
/etc/init.d/3cat stop
/etc/init.d/3cat disable
```

3cat 停掉后，它自己加的放行规则也会被移除；现在唯一的 IPv6 入口是防火墙里的 DNAT。确认端口上没有 tcppm 了：

```bash
ss -lntp | grep 8443
```

如果还有 3cat 的进程在监听，说明实例没停干净。

另外，内网服务本身必须监听 IPv6。Caddy 的站点写 `:8443` 一般会同时监听 IPv4 和 IPv6；如果写了具体的 IPv4 绑定，要改成 `[::]:8443` 或双栈。

sshd 也有类似问题。`AddressFamily any` 只是允许 IPv6，不保证一定监听；如果原来有 `ListenAddress 0.0.0.0`，要再加一行：

```text
ListenAddress ::
```

改完用 `ss -lntp | grep :22` 确认能看到 `[::]:22`。

## 验证

路由器上：

```bash
nft list chain inet fw4 dstnat_wan | grep 8443
```

应该能看到 `meta nfproto ipv6 tcp dport 8443 ... dnat fd00:1::10:8443`。

路由：

```bash
ip -6 route show | grep 'from fd00:1::/48'
```

外部客户端：

```bash
curl -6 -v https://[2001:db8:ffff::1]:8443/
```

如果域名解析正常，也可以直接：

```bash
curl -6 -v https://router.example.com:8443/
```

SSH 之类的 TCP 服务：

```bash
ssh -6 -p 22022 user@2001:db8:ffff::1
```

最后看 Caddy 的 access log，`remote_ip` 应该是客户端的公网 IPv6，而不是路由器的内网地址。`remote_ip` 是直接连到 Caddy 的对端地址，适合用来确认链路是否透传；如果 Caddy 配了 `trusted_proxies`，`client_ip` 可能取的是 `X-Forwarded-For`，不要只看 `client_ip`。

## 几个坑

- ULA 只在内网用，不要给 ULA 配公网 AAAA 记录。公网 AAAA 仍然指向路由器的 GUA，DNAT 的目标才是 ULA。
- `fd00::/8` 才是本地 ULA；`fc00::/8` 是保留段。`fd::` 会被解析成 `00fd::`，不是 `fd00::`。
- 改 `ula_prefix` 会让 LAN 里所有设备的 ULA 地址一起变，旧的 DNAT 和防火墙规则要同步改。
- DHCPv6 的 `hostid` 只固定后缀，不固定 GUA 前缀。GUA 前缀变了，ULA 地址不变。
- 只填 MAC 的静态租约在 DUID-EN 客户端上可能不生效；要么填 DUID，要么把客户端改成 DUID-LL。
- `networkctl renew` 不触发 DHCPv6，要用 `networkctl reconfigure`。
- `route6` 的 `source` 对 IPv6 是 `from`，不是首选源地址。
- 3cat 配置先别删，防火墙规则和 3cat 实例都留着，出问题可以很快切回去。

整体改完之后，IPv6 和 IPv4 一样都是防火墙 DNAT，Caddy 日志里终于能看到真实的客户端 IPv6 地址了。
