# 测试记录 · Test records

装之前运行 `bash install.sh --doctor`，它会说这台服务器能不能装。系统要求看[安装说明](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/deploy/linux/README.zh-CN.md#装之前先检查)。下面是每个版本实际测试过的系统。

Run `bash install.sh --doctor` first. It tells you whether this server is supported. Requirements are in the [installation guide](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/deploy/linux/README.md#check-first). Below are the systems each version was really tested on.

## v0.2.8

只改了 Linux 下的更新助手和控制台页面，程序主体与 v0.2.7 相同。这一版没有在虚拟机上运行；下载进度显示、检查期间隐藏旧报错由自动测试核对。arm64 的包只做了编译、内容和签名核对，没有启动测试。

Only the Linux updater helper and the console page changed; the host program itself is the same as in v0.2.7. This version was not run in a virtual machine; the download progress display and hiding the old error during a check are covered by automated tests. The arm64 package was built and its contents and signature checked, but not started.

## v0.2.7

在虚拟机里测试，都是 x86_64：Ubuntu 24.04 从 v0.2.6 升级，升级后 `doctor` 显示没有需要处理的事；首页攻击列表和软件包脚本、被替换程序不再报警的逻辑由自动测试核对。arm64 的包只做了编译、内容和签名核对，没有启动测试。

Tested in x86_64 virtual machines: Ubuntu 24.04 upgraded from v0.2.6, after which `doctor` reported nothing needing attention; the list of attacks on the home page and the rules that keep package scripts and replaced programs from raising alerts are covered by automated tests. The arm64 package was built and its contents and signature checked, but not started.

## v0.2.6

在虚拟机里测试，都是 x86_64：Ubuntu 24.04 全新安装，从浏览器通过安全入口打开控制台、换安全入口、开关公网访问；Alibaba Cloud Linux 3（宝塔、nginx、PHP 7.4）从 v0.2.5 升级，再卸载、全新安装，确认审计自动接上、防火墙放行 18083、可以浏览器访问。arm64 的包只做了编译、内容和签名核对，没有启动测试。

Tested in x86_64 virtual machines. Ubuntu 24.04: fresh installation, the console opened in a browser through the entrance, the entrance changed, browser access switched off and on. Alibaba Cloud Linux 3 with BT panel, nginx and PHP 7.4: upgrade from v0.2.5, removal, fresh installation; auditing was connected and port 18083 opened in the firewall by the installer, and the console answered in a browser. The arm64 package was built and its contents and signature checked, but not started.

## v0.2.5

在虚拟机里测试，都是 x86_64：Alibaba Cloud Linux 3（宝塔、nginx、PHP、WordPress）测过从 v0.2.4 升级、卸载、重装；Ubuntu 22.04 测过从 v0.2.4 升级、回滚到 v0.2.4、再升级、卸载、重装。arm64 的包只做了编译、内容和签名核对，没有启动测试。

Tested in x86_64 virtual machines. Alibaba Cloud Linux 3 with BT panel, nginx, PHP and WordPress: upgrade from v0.2.4, removal, reinstallation. Ubuntu 22.04: upgrade from v0.2.4, rollback to v0.2.4, another upgrade, removal, reinstallation. The arm64 package was built and its contents and signature were checked. It was not started.

## v0.2.4

v0.2.4 在隔离虚拟机中测试过：装有宝塔面板（nginx、MySQL、PHP 与 WordPress）的阿里云 Linux 3，x86_64 上的 Ubuntu 22.04（1 GB）、Ubuntu 24.04（4 GB）、Debian 12（2 GB）。从 v0.2.3 升级后，保留新状态回滚，再次升级。在阿里云 Linux 3 上还测试了完整卸载、重新安装，以及卸载后立即安装。arm64 包为交叉构建并核对了包内容与签名，本版本未在 ARM64 机器上启动测试。

Tested for v0.2.4 in isolated virtual machines: Alibaba Cloud Linux 3 with BT Panel (nginx, MySQL, PHP and WordPress), Ubuntu 22.04 (1 GB), Ubuntu 24.04 (4 GB) and Debian 12 (2 GB) on x86_64. The upgrade from v0.2.3 was rolled back with the newer state kept and then repeated. On Alibaba Cloud Linux 3 a full uninstall, a fresh install and an install immediately after uninstall were also tested. The arm64 package was cross-built and its contents and signature were verified; it was not started on an ARM64 machine for this version.

## v0.2.3

v0.2.3 在隔离虚拟机中测试过：x86_64 上的 Ubuntu 24.04（4 GB）、Ubuntu 22.04（1 GB）、Debian 12（2 GB），以及模拟 arm64 的 Debian 12。在 x86_64 上从 v0.2.2 升级后，保留新状态回滚，再次升级。Ubuntu 24.04 的系统日志默认不接收审计记录，运行 `sudo donghuang enable-audit` 后才会接收。

Tested for v0.2.3 in isolated virtual machines: Ubuntu 24.04 (4 GB), Ubuntu 22.04 (1 GB) and Debian 12 (2 GB) on x86_64, and Debian 12 on emulated arm64. The x86_64 upgrade from v0.2.2 was rolled back with the newer state kept and then repeated. On Ubuntu 24.04 the journal does not receive audit records until `sudo donghuang enable-audit` is run.

## v0.1.67：签名包安装、升级和旧告警保留

[v0.1.67 发行包](https://github.com/1994qrq/donghuang-releases/releases/tag/v0.1.67) 已在 Ubuntu 22.04.5、Ubuntu 24.04.5、Debian 12 和 Rocky Linux 9.9 的 x86_64 主机上安装，另在 Ubuntu 24.04.5 原生 ARM64 上安装。Ubuntu/Debian 各项环境通过 14 项安装与管理检查，Rocky 通过 16 项。CentOS Linux 7（systemd 219、yum）的验收结果为**安装前明确拒绝**。

从已安装的 v0.1.66 升到 v0.1.67，再从备份回退到 v0.1.66；三个阶段都确认原管理密钥可登录、非默认端口不变、运行版本正确。专门用于旧数据兼容验证的一条「仅观察」记录，在三个阶段仍是原来的动作、理由和证据，没有因当前白名单被改写为「曾豁免」或「已拦截」。

切换为公开稳定版后，又在干净的 Ubuntu 22.04 上、不登录 GitHub、不指定版本运行首页安装命令，实际启动 v0.1.67，密钥登录和控制台签名更新检查均成功。

## v0.1.66：签名安装与从上一稳定版升级

[v0.1.66 发行包](https://github.com/1994qrq/donghuang-releases/releases/tag/v0.1.66)在以下环境用公开安装入口实际验证：

| 环境 | 结果 |
|---|---|
| Ubuntu 22.04.5、24.04.5 和 Debian 12，x86_64 | 各通过 14 项安装和管理检查，含管理员登录、改密钥、改端口、同版重跑及恢复。 |
| Ubuntu 24.04.5，原生 ARM64 | 同样通过 14 项；程序在 ARM 处理器上实际启动。 |
| Rocky Linux 9.9，x86_64 | 通过 16 项，包含只留下发行版 yum 入口时补齐依赖。 |
| CentOS Linux 7，x86_64、systemd 219、只有 yum | 不支持。普通用户可离线诊断；root 尝试安装时，在写入程序或服务前明确拒绝。 |
| 已安装公开稳定版 v0.1.63 | 经同一公开签名入口升级到 v0.1.66，再从备份回退到 v0.1.63。三个阶段均核对运行版本、非默认端口、原管理密钥及公开更新频道。 |

如果升级后单份漏洞历史已超过 48 MiB，旧版 v0.1.63 读不了，新版会拒绝该次回退并保留证据。上述回退测试使用旧版能读取的数据。

提升为 GitHub Latest 后，又在全新 Ubuntu 22.04 主机上运行首页的原命令：没有指定版本、没有 GitHub 凭据，实际启动 v0.1.66，管理员登录和控制台的签名更新检查均通过。

后台升级另用相同的 x86_64 发行包在三台 Debian 12 上验证：已有任务释放后，不再提交安装请求，默认配置、仅用计时器和仅用已就绪的路径监视器均完成备份、安装和就绪检查。建议保持两个 systemd 单元启用；若手动关闭定时器，密集操作可能错过路径通知。

## v0.1.63：同样有 yum，结果为什么不同？

[本次签名发行包](https://github.com/1994qrq/donghuang-releases/releases/tag/v0.1.63)已在 Ubuntu 22.04.5 / 24.04.5、Debian 12、Rocky Linux 9.9 的 x86_64 系统上从零安装；Ubuntu 24.04.5 另在原生 ARM64 上安装。四个 Ubuntu/Debian 环境各通过 14 项安装与管理验证，Rocky 通过 16 项。在独立环境中，从 v0.1.62 升到 v0.1.63 再回滚后，两次都核对了原密钥、非默认端口和实际运行版本。Alibaba Cloud Linux 3 的独立现场记录见下方 v0.1.62。

| 真实环境 | 公开安装器的结果 |
|---|---|
| CentOS Linux 7 (Core)，x86_64，systemd 219，只有 yum | **不支持安装。** 普通用户断网运行 `--doctor` 得到“不兼容”和退出码 2。root 安装也在创建安装锁、程序或服务之前退出，系统包清单没有变化。 |
| Rocky Linux 9.9，x86_64，只有发行版的 yum 命令可用 | **安装成功。** 在官方镜像中暂时移开 dnf 命令，保留 yum 及其 DNF 4 实现。安装器实际用 yum 补齐依赖；依赖齐全后，即使再移开 yum 命令，签名检查、同版重跑和程序恢复仍然成功。 |

CentOS 7 缺少当前主服务所需的 systemd 功能。建议在新的 Rocky 9 或 Ubuntu 24.04 主机验证并迁移业务；在别的机器安装不能给原机提供整机防护。发行版的包管理器在安装时补依赖，与控制台可执行哪些自动软件包修复是两件事。

发布为稳定版后，另在全新 Ubuntu 22.04 云镜像执行 README 中未指定版本的一键安装命令，未使用 GitHub 凭据。实际启动版本为 v0.1.63，管理员登录及控制台对签名稳定版的更新检查均通过。

## v0.1.62：安装占用与此前的现场核验

这是安装、登录和版本管理的验收，不代表各发行版的漏洞情报覆盖程度完全相同。测试使用与 [GitHub Release](https://github.com/1994qrq/donghuang-releases/releases/tag/v0.1.62) 相同的签名包。

| 系统 | 架构 | 实际做过的验证 |
|---|---|---|
| Ubuntu 22.04.5 LTS、24.04.5 LTS | x86_64 | 官方云镜像独立启动内核与 systemd，空机安装及管理流程 |
| Ubuntu 24.04.5 LTS | ARM64 | 原生 ARM 执行，空机安装及管理流程 |
| Debian 12 Bookworm | x86_64 | 官方云镜像独立启动内核与 systemd，空机安装及管理流程 |
| Rocky Linux 9.9 | x86_64 | 官方云镜像独立启动内核与 systemd，空机安装及管理流程 |
| Alibaba Cloud Linux 3.2104 U13.4 | x86_64 | 公开包从零安装 v0.1.60，再升级 v0.1.62；受限 sudo 搜索路径中的短命令、原密钥登录、同版重复安装 |

五个空机环境各执行 14 项检查，包括端口已占用时不安装、保留第三方同名命令、拒绝不属于 root 的同名文件、交互式首次完整密钥、重定向不显示密钥、重跑不重启、自选和随机新密钥均能登录且旧密钥被拒绝、失败的端口切换恢复原配置与实际服务。另有一项使用两个真实发行包从 v0.1.60 升至 v0.1.62 后回滚，每一步均核对原密钥、非默认端口 28172 和运行版本。

安装位置为标准系统目录；在 GitHub 开发镜像上，如果构建账户可修改 `/usr/local/bin`，安装器会拒绝把 root 管理命令放在这里。原生 ARM 等专项测试先记录这项拒绝，再在一次性测试机上使用 root 所有的独立目录。安装器不会改客户的目录权限、sudoers 或网站反代。

发行包大小：x86_64 **20.7 MiB**，ARM64 **19.3 MiB**。阿里云实验机首次安装前后同一文件系统可用空间相差约 **42 MiB**。运行后的漏洞情报、证据、升级快照另计，不把首次安装体积作为长期磁盘上限。

Debian 13 和其他未列出的 RHEL 系及 Anolis 版本属于兼容目标，未在本次逐一执行完整验收；ARM64 的本次安装实测限于 Ubuntu 24.04。
