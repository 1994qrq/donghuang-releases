# 东皇钟 · Donghuang · 下载

[简体中文](#简体中文) · [English](#english)

## 简体中文

这里放东皇钟的安装包。想了解它是什么、怎么用，请看[源码仓库](https://github.com/1994qrq/donghuang-host)和[官网](https://safe.anyroute.top/)。

最新版本是 [v0.2.8](https://github.com/1994qrq/donghuang-releases/releases/tag/v0.2.8)。[这一版改了什么](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/docs/RELEASES.zh-CN.md)

在服务器上用 Bash 安装：

```bash
(set -eu; f=$(mktemp); trap 'rm -f -- "$f"' EXIT; curl -qfsS --proto '=https' https://safe.anyroute.top/install.sh -o "$f"; echo "3d5467ed9a0069461b2f39532854c509171d65822c9a094d53a0f6dab79ab2ae  $f" | sha256sum -c -; if [ "$(id -u)" = 0 ]; then bash "$f"; else sudo bash "$f"; fi)
```

安装前先另开一个 SSH 窗口留着。命令会核对安装脚本的 SHA-256，脚本再核对安装包的签名，然后装上最新的正式版。支持 amd64 和 arm64，需要 systemd 235 以上、Python 3.10 以上和 nftables。CentOS 7 装不了。

新装的服务器可以直接用浏览器打开控制台（`https://服务器IP:端口/安全入口`）。安装时显示下载进度和网速，审计和网站服务的重新加载自己做好。

已经装过的，在控制台的「版本与更新」里升级，或者运行 `sudo donghuang update`。

- 不能上网、想装指定版本、想自己验签、升级、回滚、卸载：[安装说明](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/deploy/linux/README.zh-CN.md)
- 打不开控制台、看不到告警：[常见问题](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/docs/OPERATIONS.zh-CN.md)
- 在哪些系统上测试过：[测试记录](COMPATIBILITY.md)
- 提问题：[Issues](https://github.com/1994qrq/donghuang-host/issues) · 报告安全漏洞：[私下联系](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/SECURITY.zh-CN.md)

安装脚本也可以从这个仓库下载 `install.sh`，它的 SHA-256 是 `3d5467ed9a0069461b2f39532854c509171d65822c9a094d53a0f6dab79ab2ae`。

## English

This repository holds the installation packages of Donghuang. For what it is and how to use it, see the [source repository](https://github.com/1994qrq/donghuang-host) and the [website](https://safe.anyroute.top/en/).

The latest version is [v0.2.8](https://github.com/1994qrq/donghuang-releases/releases/tag/v0.2.8). [What changed](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/docs/RELEASES.md)

Install it in Bash on the server:

```bash
(set -eu; f=$(mktemp); trap 'rm -f -- "$f"' EXIT; curl -qfsS --proto '=https' https://safe.anyroute.top/install.sh -o "$f"; echo "3d5467ed9a0069461b2f39532854c509171d65822c9a094d53a0f6dab79ab2ae  $f" | sha256sum -c -; if [ "$(id -u)" = 0 ]; then bash "$f"; else sudo bash "$f"; fi)
```

Open a second SSH session first and keep it open. The command checks the SHA-256 of the install script. The script checks the signature of the package and installs the latest release. It runs on amd64 and arm64 and needs systemd 235 or later, Python 3.10 or later and nftables. CentOS 7 does not work.

New installations open the console in a browser (`https://server-ip:port/entrance`). The download shows progress and speed, and the installer connects system auditing and reloads web servers by itself.

If you already have it, upgrade under “Version and updates” in the console or run `sudo donghuang update`.

- No internet access, a specific version, checking the signature, upgrading, rolling back, removing: [installation guide](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/deploy/linux/README.md)
- The console does not open, alerts are missing: [common problems](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/docs/OPERATIONS.md)
- Systems it was tested on: [test records](COMPATIBILITY.md)
- Questions: [Issues](https://github.com/1994qrq/donghuang-host/issues) · Security holes: [report privately](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/SECURITY.md)

You can also take `install.sh` from this repository. Its SHA-256 is `3d5467ed9a0069461b2f39532854c509171d65822c9a094d53a0f6dab79ab2ae`.

## License

Project code is [AGPL-3.0-only](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/LICENSE). [Third-party components](https://github.com/1994qrq/donghuang-host/blob/e2870a33c6977d9967a8dceec6a175721627f255/THIRD_PARTY_NOTICES)
