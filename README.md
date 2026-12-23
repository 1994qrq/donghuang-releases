# 东皇钟 · Donghuang for Linux

[官网 / Website](https://safe.anyroute.top/) · [v0.2.3](https://github.com/1994qrq/donghuang-releases/releases/tag/v0.2.3) · [对应源码 / Source](https://github.com/1994qrq/donghuang-host/tree/ed0ef91474f4e4394dc8919caa33137a6aeaf33a) · [兼容性 / Compatibility](COMPATIBILITY.md)

**v0.2.3** · 网站会写 PHP 缓存文件，或者系统是 Ubuntu 24.04，建议升级。旧版本在记录同一个缓存文件反复改写时，可能写出几百 GB 数据；也可能在一条审计记录都没收到时，仍显示审计活跃。升级后运行 `sudo donghuang doctor` 查看记录是否送达，没有送达时用 `sudo donghuang enable-audit` 打开接收。暂停自主运行不会关闭紧急停服。

Upgrade if your sites write PHP cache files, or if you run Ubuntu 24.04. Earlier versions could write hundreds of gigabytes while recording the same cache rewrite, and could report auditing as active when no audit record arrived. After upgrading, `sudo donghuang doctor` shows whether records arrive. If they do not, run `sudo donghuang enable-audit`. Pausing autonomy leaves emergency stops enabled.

[全部改动和已知限制](https://github.com/1994qrq/donghuang-host/blob/ed0ef91474f4e4394dc8919caa33137a6aeaf33a/docs/RELEASES.zh-CN.md) · [All changes and known limits](https://github.com/1994qrq/donghuang-host/blob/ed0ef91474f4e4394dc8919caa33137a6aeaf33a/docs/RELEASES.md)

**一键安装 / Install with Bash** · Linux amd64 / arm64 · systemd 235+ · Python 3.10+ · nftables

在服务器的 Bash 终端执行，需 curl、sha256sum 和管理员权限。安装器验证签名清单，只下载当前架构的包。安装会部署系统服务、特权助手与网络规则。请先保留备用登录通道。

Run in a Bash terminal with curl, sha256sum and root or sudo. Keep a recovery login open. The installer checks the signed manifest, downloads the matching architecture and sets up system services, privileged helpers and network rules. You do not need GitHub credentials, Docker, Go or Node.js.

```bash
(set -eu; f=$(mktemp); trap 'rm -f -- "$f"' EXIT; curl -qfsS --proto '=https' https://safe.anyroute.top/install.sh -o "$f"; echo "516e70ef6de7a8780fb3f90302850f6be106f8a342147d73e95be05dc012b6d8  $f" | sha256sum -c -; if [ "$(id -u)" = 0 ]; then bash "$f"; else sudo bash "$f"; fi)
```

The command pins the installer, which follows the latest signed stable channel. Compare its SHA-256 with `516e70ef6de7a8780fb3f90302850f6be106f8a342147d73e95be05dc012b6d8` from a trusted copy of the source. You can also [verify a specific release offline](https://github.com/1994qrq/donghuang-host/blob/ed0ef91474f4e4394dc8919caa33137a6aeaf33a/deploy/linux/README.md). Start in observe mode, then access the loopback console over SSH. Switch languages at sign-in or in the top bar. Raw evidence, AI replies and server messages may remain in their original language.

**Updates and recovery.** Review the version menu, wait for active tasks to finish and confirm installation. Check free space for the archive, backups and rollback. Users of a `vX.Y.Z-local.1` build at or below the signed version can switch to the signed channel with the installer above. Use [operator instructions](https://github.com/1994qrq/donghuang-host/blob/ed0ef91474f4e4394dc8919caa33137a6aeaf33a/deploy/linux/CUSTOMER.md) for service management, recovery and removal. Use the new installer for older ARM systems. Check the target version’s history limits before downgrading.

**Licence.** Project code in v0.2.3 is [AGPL-3.0-only](https://github.com/1994qrq/donghuang-host/blob/ed0ef91474f4e4394dc8919caa33137a6aeaf33a/LICENSE). [Third-party notices](https://github.com/1994qrq/donghuang-host/blob/ed0ef91474f4e4394dc8919caa33137a6aeaf33a/THIRD_PARTY_NOTICES) · [Source and issues](https://github.com/1994qrq/donghuang-host) · [Security policy](https://github.com/1994qrq/donghuang-host/blob/ed0ef91474f4e4394dc8919caa33137a6aeaf33a/SECURITY.md).

## 安装、管理与恢复

上述命令固定安装入口的摘要，默认获取最新签名稳定版。下载本仓库的 `install.sh` 并核对摘要后，可运行 `sudo bash install.sh --check` 查询签名版本。首次安装可指定 `--port 28083`，固定本版用 `--version v0.2.3`。从 `vX.Y.Z-local.1` 可通过上述命令切换到签名频道。登录页与控制台顶栏均可切换中英文。旧 ARM 安装请使用新入口。

**先看本机能否安装：** 下载最新的 `install.sh` 后运行 `bash install.sh --doctor`。诊断本身不联网、不安装、不需要 `sudo`；会显示发行版、CPU、正在运行的 systemd 版本、包管理器以及当前能否满足基础依赖。退出码 0 表示基础条件齐全，2 表示平台不兼容，3 表示仍有依赖要补。`--check` 是检查签名发行版本，不代表本机已通过安装预检。

**CentOS Linux 7 不受支持。** 它通常运行 systemd 219，而主服务使用的 `StateDirectory=` 需要 systemd 235 或更新版本。安装 `dnf`、把 `yum` 链接成 `dnf` 或退出 Conda 都不能解决。建议新建 Rocky Linux 9 或 Ubuntu 24.04 主机，在迁移业务时再安装防护；装在另一台机器不能代替对原主机的保护。在受支持的现代 RPM 系统上，只有缺依赖时才需要 `dnf` 或 `yum`；安装器不会添加软件源或替换系统 Python。使用 `yum` 补依赖不代表可以用它执行自动软件包修复。

**第一次登录。** 安装成功会显示版本、回环地址、SSH 转发命令及完整管理密钥。把转发命令复制到**自己的电脑**运行，用平时 SSH 登录的账号和服务器地址，保持窗口打开；然后在自己电脑的浏览器打开输出的 `http://127.0.0.1:端口`。SSH 加密这段连接，不必开放新的公网端口。已在服务器设置 HTTPS 反代的用户也可以继续使用自己的域名。不要把管理密钥放在 URL 里。

登录后先看「总览」的采集状态，再到「资产漏洞 → 资产」确认监听服务。默认监测告警；不配置模型也能进行基础监测。首次资产和漏洞数据会在后台逐步出现。网站脚本写入、网站启动命令等检测需要系统日志接收审计记录。没有收到时运行 `sudo donghuang enable-audit`，它会先说明影响并询问；可能重启系统 journald。

**设置 AI。** 打开「AI 助手 → 模型」，添加或编辑当前模型。在「推理等级」可读取服务商声明的选项、手填或探测；选服务商默认就不发送等级。支持 OpenAI Chat、OpenAI Responses 和 Anthropic Messages。探测报告参数是否被接口接受，不据此断言模型一定使用了相应推理能力。

**管理 IP 白名单。** 在「防护 → IP 白名单」添加或移除服务器实际看到的管理来源。名单内的 IP 仍会留下能被传感器识别的探测告警，但东皇钟不会封这个 IP，也不会对它应用入站端口的来源限制和限速。云安全组和应用鉴权各自生效。到「专业视图 → 原始告警 → 查看」可看「发现时处置」。看到「未能定位目标服务」时，请核对日志与监听资产的映射；要核查服务本身的漏洞，请到「资产漏洞 → 漏洞」。

**日常管理。** 在服务器上运行 `sudo donghuang` 可见编号菜单，也可以直接执行：

| 命令 | 用途 |
|---|---|
| `sudo donghuang status` | 运行状态、实际版本、地址和 SSH 命令 |
| `sudo donghuang key` | 在交互终端显示完整管理密钥 |
| `sudo donghuang reset-key` | 生成新密钥并显示；验证旧密钥失效 |
| `sudo donghuang set-key` | 隐藏输入自选密钥（至少 32 个字符），再显示已生效的密钥 |
| `sudo donghuang port 28083` | 先检查占用，再修改并验证端口；失败恢复原配置 |
| `sudo donghuang update` | 下载并安装官方稳定版；同版本健康时不会重启 |
| `sudo donghuang enable-audit` | 让系统日志接收审计记录，并确认东皇钟真的收到；执行前会先询问 |

无人值守安装不会把密钥写进安装日志。忘记密钥时登录服务器，运行 `sudo donghuang key` 即可。已有 `DONGHUANG_HOST_TOKEN` 环境覆盖时，查看以运行中服务为准，更换要在原环境配置中完成。改端口或更换密钥会短暂重启主服务；已开启独立观察或正在执行处置时，管理命令会拒绝中断它。若使用反代，改端口还要同步反代的上游和 Host，菜单不会替你改网站配置。

**空间与更新。** 程序与管理命令在 `/usr/local/bin`，助手与版本在 `/usr/local/share/donghuang-host`，配置在 `/etc/donghuang`，主机私有数据在 `/var/lib/donghuang-host`。安装时只下载本机架构并清理临时目录。首次预检至少要求 `/var/tmp` 192 MiB、`/usr/local` 96 MiB、`/var/lib` 64 MiB 可用；升级还要按已有数据大小为备份预留空间。升级保留配置、密钥和处置记录，备份在 `/var/backups/donghuang/releases`。内存限制随主机容量选择，不需要额外的容器守护进程。

从 v0.1.66 的控制台起，打开「版本与更新」，确认后台升级后就可以关闭页面。已有 AI 会话、巡检、扫描和修复会先完成；面板显示等待原因，条件满足后自动备份、安装。排队时可取消，开始备份或结束已授权的观察后不可取消。未勾选提前结束时，会等待连续观察自然结束。预约只适用于确认的版本和安装包，24 小时仍未开始会过期，不会强制安装；结果和备份位置仍在同一面板中。

建议保留默认启用的 `donghuang-update-control.path` 和 `donghuang-update-control.timer`：任务完成时由路径事件唤醒助手，定时器每约 20 秒复查。手动停掉定时器后，连续操作可能错过一次唤醒而继续等待。

同版文件损坏可重跑已下载的安装器并加 `--repair`；不会重新生成管理员密钥。上一次升级的本机回滚入口为 `sudo donghuang-update --rollback`，回滚后仍检查服务状态。它不等于撤销业务系统上的处置。常规卸载：在解压的已验证发行包中执行 `sudo bash uninstall.sh`，默认保留配置和证据。

**回退前先看漏洞历史大小。** 从 v0.1.64 候选起，资源充足时单份漏洞历史可超过 48 MiB。v0.1.63 和更早的读取器不支持这样的历史；回滚会说明原因并保留当前版本。可用 `stat -c '%s 字节' /var/lib/donghuang-host/vulnerabilities/snapshot.json` 查看。需要恢复时，优先选支持当前历史的修正版；如必须回旧版，请先保全现有证据，在隔离环境验证升级前完整备份及业务记录后再安排恢复。不要删除快照凑到旧版上限。

**适用环境。** x86_64 与 ARM64、systemd、nftables、Python ≥ 3.10。面向 Ubuntu 22.04/24.04、Debian 12/13、Alibaba Cloud Linux 3 及可获得相应依赖的 Rocky/Alma/RHEL/Anolis 等系统。能安装与某发行版所有漏洞数据均已覆盖是两件事；实测平台以发布页逐项列出的记录为准。32 位、Alpine/OpenRC 和普通容器不在支持范围。
