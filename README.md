# ddcmaker (Archived)

> [!WARNING]
> This repository is a historical archive. The original robot product was discontinued and the
> development team was dissolved. The software is unmaintained and must not be installed or used
> on production systems, Internet-connected devices, or current Raspberry Pi installations.

`ddcmaker` was the shared Python library for the zsylmaker Raspberry Pi robot series. It included
device control, serial communication, computer-vision demonstrations, web services, and system
startup configuration.

## Archive provenance

This repository was reconstructed from the final source distribution published to PyPI:

- Project: [`ddcmaker`](https://pypi.org/project/ddcmaker/)
- Version: `0.0.30`
- Published: September 30, 2020
- Source SHA256: `7e848cd3df68bcb5456b9733a3cd3ffda2088130557abc5244ead062c045a7eb`

No feature development, compatibility work, releases, or user support are planned.

## Safety changes

The historical package performed privileged system modifications during installation, including
changes to Nginx and pip configuration, and contained a hard-coded SSH password. Before this
archive was published:

- `setup.py` was deliberately blocked from running;
- the automatic post-install command was disabled;
- the hard-coded SSH password was replaced with an empty environment-variable lookup.

All other source is retained as historical material. It may contain obsolete dependencies,
insecure design patterns, unavailable domains, and assumptions specific to the original hardware.

## 中文说明

这是 zsylmaker 树莓派机器人系列使用过的历史代码。对应机器人已经停产，原开发团队也已
解散。本仓库仅用于纪念和保存项目历史，不再维护、更新、发布版本或提供技术支持。

旧版安装程序会修改系统 Nginx、pip 配置并启动后台脚本，部分服务代码也不符合当前安全
实践。因此请勿在生产环境、联网设备或当前树莓派系统中安装运行。公开归档前仅进行了上面
列出的必要安全处理，没有对历史代码进行现代化改造。

## Historical contributors

- herunlei
- 奔跑的大猪
- fastbiubiu
- 快乐风男

## License

The historical package metadata declared the project under the MIT License. See [LICENSE](LICENSE).
