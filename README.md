# dsh-default-lan-access

让 DeepSeek Harness Web GUI 可在局域网内被其他设备访问的 DSH 插件（可信内网专用）。
同一局域网下，手机/平板/电脑打开浏览器即可直接访问你某台设备上的 DSH——无需 SSH、无需内网穿透，npm 一键安装。

[![npm version](https://img.shields.io/npm/v/dsh-default-lan-access)](https://www.npmjs.com/package/dsh-default-lan-access)
[![License](https://img.shields.io/npm/l/dsh-default-lan-access)](LICENSE)

- **npm**: https://www.npmjs.com/package/dsh-default-lan-access
- **GitHub**: https://github.com/gausszhou/dsh-default-lan-access

> 已适配新版 DSH（在 `0.3.0-rc.2` 上验证）：使用 `webStartup` 服务、绑定具体本机 IPv4（新版拒绝 `0.0.0.0` 等未指定地址）、自动扩展 `connection.trustedHosts`，并兼容新版浏览器令牌认证流程。

## 功能

1. **局域网绑定（具体地址）**：新版 webserver 在加载配置时硬性拒绝 `0.0.0.0`、`::` 等通配地址。
   本插件自动从本机网卡选择一个**具体的非回环 IPv4**作为 `webserver.host`
   （优先物理网卡，跳过 `docker`/`veth`/`br-*`/`virbr`/`vmnet`/`tun`/`tap`/`wg`/Tailscale 等虚拟接口和
   `169.254.*` 链路本地地址；只有虚拟接口可用时再回退到它们，全无则回退 `127.0.0.1`）。
   启动时仍可用 `--host <本机IP>` 显式指定监听地址（不会覆盖用户的显式选择）。
2. **放行局域网 authority**：把本机当前所有非内部 IPv4（局域网 `192.168.x`、Tailscale `100.x`、VPN 等）
   并入 `connection.trustedHosts`，同时保留所有 `--trusted-host` 参数，避免从局域网 IP 访问 `/api`
   时被 Host/Origin 栅栏 403 拦截。
3. **crypto.randomUUID polyfill**：浏览器只在安全上下文（HTTPS/localhost）暴露
   `crypto.randomUUID`，局域网明文 HTTP 下不存在，会导致依赖它的前端/第三方插件 RPC 失败。
   本插件向每次返回的 index.html 注入兜底实现（标准 UUID v4，`crypto.getRandomValues` 生成）。
   新版 DSH 核心已自带安全上下文无关的 UUID 实现，polyfill 仅作为兼容兜底，在安全上下文下为空操作。
4. **手机/窄屏自动适配**（v0.1.2+）：屏幕宽度 ≤820px 时自动切换为紧凑移动排版，
   无需任何配置。包括：
   - 字号压缩与排版收紧（消息流、代码块、标题层级）
   - 输入框 `font-size:16px`，规避 iOS 聚焦自动放大
   - 按钮加大触控目标、去除点击延迟（`touch-action:manipulation`）
   - 弹层/对话框全屏化（100dvh + 安全区适配），模型选择等浮层固定定位防遮挡
   - 深色/浅色主题下均生效（跟随 DSH 本身）

   > 适配 CSS 移植自 [dsh-lan-gate](https://github.com/hchao3335-maker/dsh-lan-gate)
   > （MIT License），取其窄屏兜底层，仅保留排版适配，不含其网关/审批功能。

## 安装（DSH自己安装）
把这个项目的链接贴给DSH，让它自己安装即可。

## 安装（从 npm）

```sh
dsh plugin --profile web add dsh-default-lan-access
```

> 需要 pnpm（`npm i -g pnpm`）。本地开发安装可用
> `dsh plugin --profile web add file:/path/to/dsh-default-lan-access`。

安装后重启服务生效：

```sh
launchctl kickstart -k gui/$(id -u)/com.dsh.web   # 如果用 launchd 常驻
```

## 使用与登录

启动后日志会打印一行带进程令牌的登录地址，例如：

```text
dsh web: listening on 192.168.4.199 over plain HTTP; restrict this port to a trusted proxy or network
dsh web: http://192.168.4.199:3080/?token=...
```

因为插件会自动绑定到本机局域网 IPv4，这条 URL 本身就是局域网可访问的登录入口：
在手机/其他电脑上打开它即可换取签名 Cookie（默认 30 天），之后直接访问
`http://<本机IP>:3080/`。也可以把日志中的 token 粘贴到登录页，或在已登录设备的
**设置 → 远程连接** 中生成登录链接/配对码。

> 新版 DSH 默认要求浏览器令牌认证：未携带 Cookie 直接访问 `http://<本机IP>:3080/` 会返回 401
> 并显示登录页。`trustedHosts` 只是 Host/Origin 栅栏，不是身份认证；真正的访问控制由 DSH 的
> 启动令牌 + 签名 Cookie 完成。插件不会绕过认证，也不会伪造“本机宿主所有权”来解锁本机专属操作。

常用启动参数继续有效：`--port`、`--host`、`--trusted-host`、`--public-url`、
`--tls-cert`/`--tls-key`。需要在本机访问时可用 `--host 127.0.0.1`；插件仍会把其他本机 IPv4
加入 `trustedHosts`，便于配合端口转发。

## 卸载

```sh
dsh plugin --profile web remove dsh-default-lan-access
```

卸载后 webserver 恢复默认仅 `127.0.0.1`，polyfill 与移动端 CSS 不再注入。

## 安全提醒

- 插件会把 Web 服务绑定到一个非回环的本机 IPv4，该地址所在网络内的设备都能连接登录入口。
  现在 DSH 有令牌认证，但明文 HTTP 会以未加密方式传输令牌与 Cookie，**仅限家庭/公司可信内网使用**，
  公共 WiFi 请勿开启；出外网访问建议叠加 Tailscale 等隧道或配置 TLS。
- 不要将启动日志中的 `?token=...` 登录链接发给不可信的人（它就是进程凭据）。
- 建议用路由器/防火墙限制来源 IP，或自行收紧 `trustedHosts` —— 插件默认信任本机所有非内部 IPv4。
- 少数依赖浏览器判断“本机回环”的宿主本地界面操作（例如设置页里的“打开配置文件”）在远程页面仍不显示；
  普通对话、会话管理、模型/设置 API 在认证后可用。需要完整本机能力时仍可在服务器本机打开
  `http://127.0.0.1:3080`，或通过 SSH 端口转发访问。

## 技术说明

- 绑定：bundle patch 覆盖 `webserver` 行并完整重述该行所有配置键（`host`、`port`、`tls`、
  `compression`、`compressionLevel`、`compressionThresholdBytes`）。`host` 通过单行 `!!js`
  表达式读取 `ctx.webStartup.host`（用户显式 `--host` 优先），否则枚举 `os.networkInterfaces()`
  选出本机具体 IPv4。不再使用 `webRuntime`（新版已移除）。
- 信任栅栏：覆盖 `connection` 行，将 `ctx.webStartup.trustedHosts` 与本机当前全部非内部 IPv4
  去重合并写入 `trustedHosts`。
- polyfill / 手机适配：代码行注入 `webServer`，用官方 `tapIndex` 钩子配合 `ctx.effect` 注册与释放，
  向 index.html `<head>` 注入内联脚本与 `<style>`；注入带唯一标记
  `<!--dsh-default-lan-access-->` 的幂等守卫，重复渲染不叠加，安全上下文下 polyfill 不生效。

## 许可证

MIT © gausszhou
