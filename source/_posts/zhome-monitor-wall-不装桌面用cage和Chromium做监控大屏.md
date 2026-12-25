---
title: "zhome-monitor-wall：不装桌面，用 cage 和 Chromium 做一块监控大屏"
date: "2026-12-25 11:50:00"
tags:
- prometheus
- 监控
- docker
- wayland
- chromium
- cage
- 运维
index_img: "/images/thumbs/monitor-wall-cover.webp"
---

家里的群晖 NAS 放在机柜里，接了一台机柜显示器。显示器和 KVM 之前用于运维调试，平时基本用不到。我希望它们日常也能派上用场，显示一些监控信息就行。

`zhome-monitor-wall` 就是为这个写的。它从 Prometheus 查当前状态，整理成四页监控页面，再由容器里的 Chromium 直接显示到那台显示器上。不用装桌面环境，也不用登录，容器启动后直接进入监控页。

下面先写它显示什么、怎么装，再讲各层怎么配合，以及 DRM/KMS、Wayland、seatd 和 page flip 这些底层机制。文中的 IP、域名、主机名都是示例值。

<!-- more -->

![不装桌面的监控大屏：从 Prometheus 到外接屏](/images/monitor-wall-cover.svg)

## 它能做什么

它把 Prometheus 里的当前状态整理成四页适合远看的大屏，通过 Chromium 直接送到显示器，不经过桌面环境。

| 页面 | 显示内容 |
| --- | --- |
| 全局总览 | 主机在线状态、CPU/内存/负载、容量前三、最慢探测链路、采集器状态 |
| 服务探测 | 域名从各观测点访问的成功率、平均延迟、最慢链路和观测点矩阵 |
| 容器负载 | 活跃容器、CPU/内存占用排行、OOM 次数、网络和磁盘写入 |
| 存储安全 | 文件系统容量和使用率、SMART 温度、健康状态和通电时间 |

![四页信息架构：总览、探测、容器和存储](/images/monitor-wall-pages.svg)

四页每 12 秒自动切换一次，页面上的数据会跟着 Prometheus 定期刷新；刷新时保留当前页，不会跳回第一页。

数据全部通过 Prometheus 查询得到，来源是 node_exporter、cAdvisor、blackbox_exporter、smartctl_exporter，以及可选的 Caddy。页面用颜色标记需要关注的项目：容量达到 85% 变黄、90% 变红；SMART 温度达到 50°C 变黄、60°C 变红；单条探测链路达到 500ms 变黄。

服务也可以当普通网页看：本机启动后，用浏览器打开 `http://127.0.0.1:8787/` 就是同一套页面。用 Docker 的 kiosk 模式时，页面由容器里的 Chromium 打开。

本文配了一个只有假数据的 [demo 页面](/demo/zhome-monitor-wall/)，四页的实际显示效果如下。里面的 IP、域名、主机、容器和磁盘都是编的，点开图片可以看大图。

<div class="monitor-wall-demo-grid">
  <figure>
    <img src="/images/monitor-wall-demo-overview.webp" alt="演示页 · 全局总览（假数据）" width="1920" height="1080">
    <figcaption class="image-caption">全局总览</figcaption>
  </figure>
  <figure>
    <img src="/images/monitor-wall-demo-probes.webp" alt="演示页 · 服务探测（假数据）" width="1920" height="1080">
    <figcaption class="image-caption">服务探测</figcaption>
  </figure>
  <figure>
    <img src="/images/monitor-wall-demo-containers.webp" alt="演示页 · 容器负载（假数据）" width="1920" height="1080">
    <figcaption class="image-caption">容器负载</figcaption>
  </figure>
  <figure>
    <img src="/images/monitor-wall-demo-storage.webp" alt="演示页 · 存储安全（假数据）" width="1920" height="1080">
    <figcaption class="image-caption">存储安全</figcaption>
  </figure>
</div>

## 如何使用

### 准备配置

服务只需要一个 `config.yaml` 和一个能查询的 Prometheus。下面这份是示例配置：

```yaml
prometheus_url: http://prometheus:9090

hosts:
  - ip: 192.0.2.10
    role: 主站
  - ip: 192.0.2.11
    role: 备份主机

probe_locations:
  - site-a
  - site-b

domain_order:
  - www
  - git
  - status
  - docs

domain_suffixes:
  - .example.com
  - .internal.example

container_hosts:
  - host: host-a
    label: 主机 A
```

`prometheus_url` 写 Prometheus 根地址，不带 `/api/v1/query`。`hosts[].ip` 要和 node_exporter 的 target 地址（去掉端口）对上；`probe_locations` 对应 blackbox 的 `probe_location` 标签；`container_hosts[].host` 对应 cAdvisor 的 `host` 标签；`domain_order` 和 `domain_suffixes` 决定探测矩阵里域名的显示顺序和短名称。配置解析会拒绝未知字段，写错字段名会直接导致启动失败，这是故意的。

Prometheus 侧按自己的方式配置采集即可：node_exporter 的 job 名为 `node`，cAdvisor 的 job 名为 `cadvisor`，黑盒探测 job 以 `blackbox` 开头；Caddy 指标是可选的。`smartctl_exporter` 没有强制的 job 名，服务用的是 `smartctl_device*` 指标族。第一次部署建议先在 Prometheus 的查询界面把几个 target 和标签对一遍，再打开监控页。

### 本机运行

```bash
go run . -config config.yaml -addr 127.0.0.1:8787 -refresh 15s
```

或者构建成单个二进制：

```bash
go build -o zhome-monitor-wall .
./zhome-monitor-wall -config config.yaml
```

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `-config` | `/etc/zhome-monitor-wall/config.yaml` | 配置文件；也可用 `MONITOR_WALL_CONFIG` |
| `-addr` | `:8787` | 监听地址；容器里默认改为 `127.0.0.1:8787` |
| `-refresh` | `15s` | 后台刷新间隔，Go duration，最小 1 秒 |

| 路径 | 行为 |
| --- | --- |
| `GET /` | 嵌入的单页；不要求登录 |
| `GET /api/snapshot` | 返回内存里的最近快照，`Cache-Control: no-store`；首次采集成功前是 503 |
| `GET`/`HEAD /healthz` | 只说明进程活着，不代表 Prometheus 可用 |

`/api/snapshot` 包含 `generated_at`、`kpi`、`hosts`、`probes`、`containers`、`storage`、`collection` 等部分。服务启动时先拉取一次，之后在后台定时刷新；第一次还没成功时接口返回 `503 {"error":"snapshot not ready"}`。一旦成功过，后续刷新失败会保留上一份成功快照，页面不清空，只标记快照状态。Prometheus 短暂不可用时，墙上仍然是最后一份有用数据，而不是一串 0。

### 作为电视墙运行

这才是项目的目标形态。容器里有三样东西：Go 服务、cage（Wayland 合成器）和一个跑 `--kiosk` 的 Chromium。画面经 `/dev/dri` 由内核直接输出到显示器，不需要宿主机的桌面会话或 X11。

```bash
docker build -t zhome-monitor-wall-kiosk:latest .

docker run -d \
  --name zhome-monitor-wall-kiosk \
  --restart unless-stopped \
  --device /dev/dri:/dev/dri \
  --device /dev/input:/dev/input \
  -v /run/udev:/run/udev:ro \
  -v "$(pwd)/config.yaml:/etc/zhome-monitor-wall/config.yaml:ro" \
  -e TZ=Asia/Shanghai \
  zhome-monitor-wall-kiosk:latest
```

`--device /dev/dri` 用于 DRM 输出和 GPU；`/dev/input` 和 `/run/udev` 只有需要鼠标键盘时才映射；不需要 `--privileged`。`config.yaml` 以只读方式挂进容器，不打进镜像。容器里的 Go 服务只监听回环地址 8787，不发布到宿主机。

| 环境变量 | 默认值 | 用途 |
| --- | --- | --- |
| `KIOSK_OUTPUT_MODE` | `1920x1080@60` | 首选输出模式；留空则使用显示器首选模式 |
| `KIOSK_GPU` | `1` | 设为 `0` 时 Chromium 用软件光栅，cage 仍用 GLES2 合成 |
| `KIOSK_DRM_CARD` | 自动 | 多卡时指定 `cardN`；默认选 status 为 connected 的卡 |
| `WLR_DRM_NO_ATOMIC` | `1` | legacy page flip；可设为 `0` 尝试 atomic |
| `KIOSK_CDP_PORT` | 空 | 排障时在容器回环上开 Chromium DevTools 端口 |
| `KIOSK_BACKEND` | 空 | 仅验证用 `headless`，不产生真实画面 |

`KIOSK_CDP_PORT` 只监听容器内的回环地址，不要用 `docker -p` 暴露到外部，排障完就关掉。`KIOSK_BACKEND=headless` 是没有 DRM 设备时验证“Chromium 能不能打开页面”的入口，它不输出显示器信号，所以不能拿来证明屏幕真的被点亮了。

第一次启动，日志里应该依次看到 Go 服务就绪、seatd 启动、选中 DRM 卡、cage 开始运行、libseat 成功打开容器内的 seatd，最后出现 `kiosk running`。如果停在 `Could not open seat` 或 `/dev/dri` 权限错误，先查启动日志和容器内设备节点的实际 GID；入口脚本会根据设备的真实 GID 把 `kiosk` 用户加入对应组，不需要修改宿主机的用户组。

还有一个容易忽略的点：容器运行期间新插入的 `/dev/input/eventN` 不会被已经运行的容器自动看见，`docker restart zhome-monitor-wall-kiosk` 即可，不需要删除重建。Docker 是在容器启动时重新扫描 `/dev/input` 的，它不会转发宿主机的 udev 热插拔事件。

## 详细技术架构

![一个容器里的四层：应用、合成、授权、内核](/images/monitor-wall-arch.svg)

把一个能显示画面的系统分成四层：应用、合成、授权、内核。图中的主机、容器和内核是边界，不是性能层次。画面上一次更新要穿过这些层，输入则反着走一遍。

### Go 监控服务

Go 进程启动后做四件事：加载配置；向 Prometheus 发只读查询，生成一份快照；把快照保存在内存里并定时刷新；通过 `127.0.0.1:8787` 提供 `/api/snapshot`。前端页面用 `//go:embed web` 打进二进制。二进制运行时不写数据文件：配置从外部只读挂载，状态只存在于内存。

查询按领域拆成几组，避免一个页面各自计算一套口径：

- 基础资源：node_exporter 的 `up`、CPU 空闲时间的 5 分钟平均、`MemAvailable/MemTotal`、5 分钟负载和每个文件系统的容量。
- 服务探测：blackbox_exporter 的 `probe_success` 与 `probe_duration_seconds`，按域名和观测点聚合 5 分钟窗口。
- 容器：cAdvisor 的 CPU rate、working set 最大值、网络和磁盘写 rate、OOM 计数；只统计 `name` 非空的容器。
- 存储：smartctl_exporter 的健康位、温度、通电小时、错误日志和属性原始值。
- 采集健康：每个 job 的 `up` 目标数对预期目标数；node 的预期数来自配置，其余 job 取 Prometheus 当前能看到的 `up` 序列数量。

每个面板都有固定的窗口和聚合方式，比如 CPU 使用率是 5 分钟 rate，容器 CPU 用核数、内存用 GiB；阈值只影响颜色。页面只消费 `/api/snapshot` 这一份 JSON，不需要理解各种 exporter 的指标名。口径集中在后端，四页之间不会各算各的。

### 页面与刷新节奏

![数据流：抓取、快照缓存、串行轮询与 12 秒轮播](/images/monitor-wall-dataflow.svg)

页面的两条时间线是分开的：

- 数据刷新：`fetch('/api/snapshot')` 完成后才用 `setTimeout` 排下一次，15 秒只是目标间隔。慢请求不会让请求堆积。
- 页面轮播：首次拿到数据后启动一个每 12 秒切页的计时器；数据刷新只更新内容，不重建这个计时器，所以不会停在某一页不走，也不会提前翻页。

刷新失败时保留上一次画面，只更新顶部的状态提示。页面没有外部字体、CDN 或额外脚本，所有样式和逻辑都在那一个 HTML 文件里；改完后必须重新 `go build` 才会进入二进制。

### cage：只装一个应用的 Wayland 合成器

cage 是运行在 wlroots 上的小型 Wayland 合成器。它把显示输出、输入设备和客户端连接起来，但默认只给一个应用显示空间——它的用途不是桌面，而是 kiosk。项目在容器里编译固定的上游 cage 0.1.4，加了三个补丁：使用子项目提供的 wlroots 0.15、适配 wlroots 0.15 的 API，以及增加 `CAGE_OUTPUT_MODE` 输出模式选择。

cage 不能以 root 运行，会直接报 `Unable to drop root ... refusing to start` 之类的错误，所以入口用 `runuser -u kiosk` 启动它。Go 和 seatd 仍以 root 运行：前者要读配置并监听回环端口，后者要通过 libseat 打开 DRM 设备。真正接触图形接口的 cage 和 Chromium 是低权限的 `kiosk` 用户。

镜像编译 cage 时关闭了 XWayland，运行时没有 X11 路径。Chromium 以 `--ozone-platform=wayland` 直接创建 Wayland surface，cage 作为合成器把 surface 合成到 DRM 输出上。Chromium 的典型参数是：

```text
--kiosk --ozone-platform=wayland
--use-gl=angle --use-angle=gl --ignore-gpu-blocklist --enable-gpu-rasterization
```

`--kiosk` 去掉标签栏和地址栏，页面自己负责切页和鼠标操作。GPU 参数让 Chromium 走 Mesa EGL；显卡或驱动不合适时可以用 `KIOSK_GPU=0` 回退到软件光栅。没有桌面、没有窗口管理器，也没有第二个应用，屏幕上的每一帧都是：Chromium 生成 buffer → cage 合成 → DRM/KMS 扫描出去。

### 输入：键鼠是怎么进来的

![画面路径与输入路径：两条不同的链](/images/monitor-wall-paths.svg)

输入走的是另一条独立链路：

```text
/dev/input/eventN → 内核 evdev → udev 数据 + libinput → cage 的 seat → Wayland 事件 → Chromium → 页面 DOM
```

只挂 `/dev/input` 不够，libinput 还需要 `/run/udev` 里的设备信息来识别键盘和鼠标；所以需要同时只读挂载它。没有键鼠时，`WLR_LIBINPUT_NO_DEVICES=1` 让 cage 照常启动；有映射时，`WLR_BACKENDS=drm,libinput` 里的 `libinput` 必须存在，否则 wlroots 只初始化 DRM 后端，根本不会来读输入设备。

设备节点由 root 的 seatd 通过 libseat 打开，再把事件交给 cage；`kiosk` 用户不需要加入 `input` 组。页面会把鼠标移动、按下和滚轮当作活动，3 秒无操作后给 `<html>` 加一个类把光标隐藏，下一次操作再出现——在电视墙上，鼠标指针一直停在画面中央很难看。

因为没有地址栏，键盘能做的主要是页面自己的事件：`←`/`→` 切页、点击底部分页圆点、选中文字。没有输入网址、刷新或开新标签页的浏览器入口。要输入中文还得另外配输入法，这不在当前方案里。

### 授权：seatd、libseat 和非 VT 模式

wlroots 0.15 的 DRM 后端需要 libseat 提供 seat 会话，才能打开 `/dev/dri/cardN` 并确保自己是 DRM master。常见做法是在宿主机跑 seatd，但那要求把宿主机的 seatd socket 暴露进容器，还会和宿主机的会话管理耦合。

项目在容器里跑了一个私有的 seatd，socket 在 `/run/seatd.sock`。普通的 seatd 启动时会要求 VT 和 tty0 权限，容器里通常没有；设置 `SEATD_VTBOUND=0` 后，seatd 以不绑定 VT 的方式运行，只负责打开设备、通过 libseat 把设备交给 cage，并设置 DRM master。宿主机的 seatd 和 logind 不受影响，也不需要 `--privileged`。

seatd 以 `-u kiosk -g kiosk` 启动，`kiosk` 才能连上 `/run/seatd.sock`。如果 socket 只留给 root，cage 会报 `Could not open seat`。同理，容器里的 `/dev/dri/cardN` 所属的 GID 不一定和宿主机上看到的一样，入口会读取容器内设备的真实 GID，把 `kiosk` 加入对应组；不能简单依赖 `--group-add`，也不能假设两边的数字相同。

tini 作为容器的 PID 1，负责转发信号和回收僵尸进程；`tini -g` 还会把终止信号发给同一个进程组里的子进程。任何一个关键进程退出，入口都会清理其余进程并退出，之后由 Docker 的重启策略拉起容器。

### 启动顺序

![从容器启动到画面出现：启动顺序](/images/monitor-wall-startup.svg)

顺序不是随便排的：显示服务必须在 cage 拿到 DRM master 并设置好模式之后才切过来；Go 必须先就绪，Chromium 才不会打开一个 503；seatd 必须先有 socket，cage 才能打开 seat。

入口脚本先启动 Go，轮询 `/healthz`，最多等 45 秒；然后读取 `/sys/class/drm` 找到连接了显示器的 `cardN`，记录对应的 render 节点；启动非 VT 的 seatd，确认 socket 就绪；最后才用 `runuser -u kiosk` 启动 cage 和 Chromium。`/healthz` 只表示 Go 进程活着，首次 Prometheus 快照可能是稍后才成功；页面在数据到达前显示等待状态，所以 Chromium 可以先启动。

cage 拿到 KMS 输出后，显示器的扫描源才会从内核控制台切到容器里的 Wayland 输出。系统启动前期的 BIOS、GRUB 阶段仍然显示在原来的显示路径上，直到这个容器接管。服务完全退出后，DRM 释放，显示器回到内核控制台。

## 排障：先问卡在哪一层

| 日志或现象 | 先查什么 |
| --- | --- |
| `no DRM card` | `/dev/dri` 是否映射、宿主机 `/sys/class/drm` 是否有连接着的输出 |
| `Could not open seat` | seatd 的 socket 权限、`SEATD_VTBOUND=0`、`LIBSEAT_BACKEND=seatd` |
| `/dev/dri` permission denied | 容器内 `/dev/dri` 的实际 GID 是否被加进 kiosk 的组；日志里的 `granted kiosk access` |
| `Failed to add backend drm` 或 EGL/GLES2 错误 | 镜像里的 Mesa DRI 是否齐全；可试 `WLR_DRM_NO_MODIFIERS=1` |
| 黑屏但日志有 `kiosk running` | connector 的 status；自定义模式是否被显示器接受、是否回退；用 `KIOSK_CDP_PORT` 看页面状态 |
| 键鼠没有反应 | 设备是否映射；`WLR_BACKENDS` 是否含 `libinput`；是否重启过容器让新设备节点出现 |
| 中文显示成方框 | 容器里是否装有 Noto CJK 字体 |

排查时看两个点最省事：一是容器内 cage 进程打开的 fd 里有没有对应的 `eventN`，这只在 `docker exec -u kiosk` 下读 `/proc/<pid>/fd` 才能看到真实路径；二是日志里 KMS 的输出模式是被接受还是回退。这两条能区分“设备没给进来”和“设备给了但服务没读”。

## 底层原理

### DRM、KMS 和 framebuffer

Linux 图形栈里，DRM（Direct Rendering Manager）是内核的显卡和显示子系统接口，KMS（Kernel Mode Setting）是其中管理显示模式的部分。用户空间并不直接把像素写到屏幕上；它申请 framebuffer，再告诉 KMS 用哪个 plane 扫描哪块 framebuffer。CRTC 负责时序，plane 负责合成层，connector 是 HDMI、DP 或 eDP 这类物理接口。

Chromium 通过 Wayland 把一帧 buffer 交给 cage，cage 的 wlroots DRM 后端把这块内存登记成 DRM framebuffer，再把这个 framebuffer 放到 primary plane 上。之后每一帧的“更新”都是换引用，不是搬像素。

![page flip：换一块 framebuffer，不是复制一次屏幕](/images/monitor-wall-pageflip.svg)

page flip 是一次地址切换：

1. 应用提交新的 framebuffer，放入队列。它仍指向显存里的某块内存。
2. 内核等到下一个 vblank（垂直消隐期），把 primary plane 的 `fb_id` 从 A 改成 B。
3. `scanout` 从 B 开始；同时内核发出 flip 完成事件。
4. cage 收到完成事件后，知道 A 已经不再被显示器读取，可以把 A 放回复用池；Chromium 下一帧再提交新 buffer。

`fb_id` 只是引用，所以 page flip 不需要 CPU 或 GPU 把整屏内容再 memcpy 一遍。等 vblank 是为了让地址切换发生在扫描线从屏幕底部回到顶部的消隐期；要是一帧扫到一半就换地址，上半屏是旧帧、下半屏是新帧，就是 tearing。正常的浏览器和合成器都是按帧提交，没有新内容时不需要翻页。

`WLR_DRM_NO_ATOMIC=1` 时，cage 走传统的 `drmModePageFlip`，只切主 framebuffer；设为 `0` 时使用 atomic API，可以把 plane、光标、输出状态打包一起提交。项目默认用 1，是因为部分 i915 平台在 atomic 提交下会返回 EBUSY；legacy 更保守。两者最终都由内核在合适的时机切换扫描地址。这里说的是最简单的 primary plane 情况，多平面和光标 plane 是同一套 KMS 对象的更多用法。

### GPU 路径与软件回退

Chromium 有 GPU 进程时，光栅和合成会走 Mesa EGL/GLES，在 `/dev/dri/renderD128` 上渲染，再把 buffer 共享给合成器；没有可用 GPU 或设置 `KIOSK_GPU=0` 时，Chromium 走软件光栅，通过 `wl_shm` 提交共享内存 buffer。cage 不关心 Chromium 用什么方式画，它只需要拿到符合 Wayland 协议的 buffer；只是软件路径的 CPU 占用更高，分辨率越高越明显。

不要混淆两件事：`KIOSK_GPU=0` 只影响 Chromium；cage 自己的 wlroots 合成器仍然使用 GLES2（`WLR_RENDERER=gles2`），所以镜像里始终要带 Mesa 的软件 GL（没有硬件加速时由 llvmpipe 顶上）。

输出模式同理：补丁在 cage 启动时调用 wlroots 的自定义模式接口，尝试设置 `CAGE_OUTPUT_MODE`（默认 `1920x1080@60`）。能否接受这个时序由内核和显示器共同决定；如果失败，cage 会记录错误并回退到显示器报告的首选模式，而不是让屏幕彻底没信号。把 `KIOSK_OUTPUT_MODE` 设为空就是完全上游 cage 的行为。

### 只读和安全边界

这套东西的权限边界很小：容器只读挂载配置文件；映射 `/dev/dri`、可选的 `/dev/input` 和只读的 `/run/udev`；不挂宿主根目录，不挂 Docker socket，不用 `--privileged`；服务只监听容器回环地址，不发布 8787。cage 和 Chromium 在 `kiosk` 用户下运行；Go 和 seatd 仍以 root 运行，但职责有限。

如果要暴露到公网，前面应该有一层带鉴权的反向代理；只给内网或本地看的话，保持回环监听就行。页面通过 `go:embed` 打包，没有 CDN、外部字体或独立脚本；改 `web/index.html` 后要重新 `go build` 才会进二进制。这些都是为了让它能长期运行在一个不需要人维护的小环境里。

### 验证边界

服务层：`gofmt -l *.go` 应无输出，`go vet ./...`、`go test ./...`、`go build .` 应通过；本地起服务后，`/healthz` 和 `/api/snapshot` 返回正常；浏览器里检查四页、刷新数据后保留当前页、约 12 秒自动切页，以及 1366×768、1920×1080、3840×2160 下无页面滚动、无卡片溢出。

kiosk 层：`docker logs` 看启动链；`docker exec -u kiosk ... ls -l /proc/<cage-pid>/fd | grep input` 看 cage 是否真的打开了设备节点。`headless` 模式只能证明 Chromium 能加载页面——它没有真实的显示输出。即使日志里没有报错，最终仍需在带外接屏的原生 amd64 机器上确认显示模式被接受、画面出现、键鼠事件生效。如果环境里拿不到 DRM 设备，就应该记录“未验证出图”，不能把 headless 结果当作出图成功。

## 最后

这个项目里三个看起来不相干的东西——Go 服务、cage/Chromium、DRM/KMS——各自都只负责一小段：Go 负责把 Prometheus 的数据变成一份小而稳定的快照；cage 负责让一个 Wayland 客户端独占显示和输入；内核负责在正确的时机把正确的 framebuffer 送去扫描。拆开看都不复杂，难的是边界：谁拿权限、谁监听哪里、什么时候刷新、什么时候切页。

真正把它装到墙上之后，最有用的能力反而是“什么都不做”：Prometheus 短时不可用时保留上一份数据；输入设备重新插拔后 `docker restart` 就能恢复；GPU 不行就退回软件渲染；显示器不接受自定义模式就退回首选模式。它们不华丽，但让这块屏可以一直亮着。

<style>
/* 四页截图按 2×2 排列，手机上也保持两列 */
.post-content .markdown-body .monitor-wall-demo-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem 0.9rem;
  margin: 1.5rem 0 2rem;
}
.post-content .markdown-body .monitor-wall-demo-grid figure {
  min-width: 0;
  margin: 0;
}
.post-content .markdown-body .monitor-wall-demo-grid a.fancybox {
  display: block;
}
.post-content .markdown-body .monitor-wall-demo-grid img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  margin: 0;
  border-radius: 4px;
}
.post-content .markdown-body .monitor-wall-demo-grid figcaption.image-caption {
  display: block;
  margin: 0.5rem 0 0;
  font-size: 0.85rem;
  line-height: 1.3;
  opacity: 0.7;
  text-align: center;
}

/* 架构图的文字比较密，桌面端让图铺满文章卡片；手机上仍然自适应 */
@media (min-width: 768px) {
  .post-content .markdown-body img[src*="monitor-wall-"]:not([src*="monitor-wall-demo-"]) {
    width: 125%;
    max-width: none;
    margin-left: -12.5%;
  }
}
@media (max-width: 767.98px) {
  .post-content .markdown-body .monitor-wall-demo-grid {
    gap: 0.7rem 0.55rem;
  }
  .post-content .markdown-body .monitor-wall-demo-grid figcaption.image-caption {
    font-size: 0.78rem;
  }
  .post-content .markdown-body img[src*="monitor-wall-"]:not([src*="monitor-wall-demo-"]) {
    max-width: 100%;
  }
}
</style>
