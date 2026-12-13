# Muse 接管手机/电脑工具精选库

> ⭐ **Support This Project**
>
> [![GitHub stars](https://img.shields.io/github/stars/oeaf/muse-device-control?style=social)](https://github.com/oeaf/muse-device-control)
> [![GitHub forks](https://img.shields.io/github/forks/oeaf/muse-device-control?style=social)](https://github.com/oeaf/muse-device-control)
>
> 如果这个项目对你有用，欢迎点个 ⭐ Star！

社区大佬给 Muse 做的「接管手机 + 接管电脑」自部署工具归类库：对比总表 + 选型建议。名单来自 X 用户 @half_of_snow 2026-12-13 的帖子（https://x.com/half_of_snow/status/2132073867560796268），星数/许可证为 2026-12-13 经 GitHub API 实查。

**先说清性质**：这类工具让 AI Agent 能看你的屏幕、点按钮、改文件，权限极大。只索引未实测，安装前务必审代码、先在小号/备用机试，付钱、验证码、删除类操作必须保留人工确认。

## 📱 接管手机

| # | 项目 | 星数 | 许可证 | 一句话 |
|---|------|------|--------|--------|
| 1 | [muse-android-shell](https://github.com/catbreast/muse-android-shell) | 0 | MIT | 免 root 也能跑，看屏幕、按字点按钮，危险操作弹卡问你，带悬浮球急停 |
| 2 | [muse-phone-control](https://github.com/geisusu/muse-phone-control) | 6 | MIT | 一键装，付钱和验证码必须停下来问人；反向 SSH + adb 代码级直控，视觉识别只作兜底 |
| 3 | [muse-local-agent](https://github.com/haoyu8717-ship-it/muse-local-agent) | 9 | MIT | 电脑 + 云服务器 + 手机串成一套，全家桶 |
| 12（追加） | [droidpod](https://github.com/HyunSeob/droidpod) | 89 | MIT | 一个 APK 把闲置安卓机变成远程 MCP 服务器：内嵌 Tailscale Funnel + OAuth 2.0、无障碍树读屏点按、通知内联回复，免 root 免电脑；敏感 App 守卫默认拦银行/密码管理器，Pause/Revoke 一键断开。早期版，仅一台 POCO X3 Pro 实测 |

## 💻 接管电脑

| # | 项目 | 星数 | 许可证 | 一句话 |
|---|------|------|--------|--------|
| 4 | [MuseLink](https://github.com/Aenvo/MuseLink) | 705 | MIT | 三平台通吃的首选，按文件夹给权限，手机上输 PIN 才放行（awesome-skills 已单条收录） |
| 5 | [muse-operant](https://github.com/Hhhhhh-io/muse-operant) | 3 | MIT | Mac 和 Win 桌面都能点，还能开一个专用 Chrome |
| 6 | [muse-computeruse](https://github.com/trrrrrryg/muse-computeruse) | 53 | MIT | Win 深度操控，双屏、微信这种怪界面都点得动，输入法不吞字 |
| 7 | [muse-pc-app](https://github.com/darek225/muse-pc-app) | 0 | MIT | 独立客户端，不用开公网端口，闲着的时候 CPU 几乎为 0 |
| 8 | [muse-desktop](https://github.com/mobiusbagel/muse-desktop) | 0 | MIT | 每跑一条命令都弹窗确认，全程留日志，胆小党专用 |
| 9 | [zendrhax-link](https://github.com/rody8708/zendrhax-link) | 0 | Apache-2.0 | 每种权限都能选「关 / 每次问 / 自动」，改文件前自动备份，写崩了能撤 |
| 10 | [Meta-Muse-MCP-Bridge](https://github.com/filmpain/Meta-Muse-MCP-Bridge) | 0 | MIT | 让 Muse 去开达芬奇、AE 帮你剪片子，剪辑党向 |

## 彩蛋

| 项目 | 星数 | 许可证 | 一句话 |
|------|------|--------|--------|
| [nanoMuse](https://github.com/nano-muse/nanoMuse) | 4,490 | GPL-3.0 | 不是插件，是整个 Agent 都能自己托管的开源平替，连手机 APK 都有 |

## 选型建议

- **只想稳**：MuseLink（705 星、MIT、PIN 放行、按文件夹授权），同类里生态最成熟。
- **安卓手机**：muse-phone-control 的「付钱/验证码停下来问人」是关键护栏；muse-android-shell 的悬浮球急停适合怕失控的。
- **Windows 深度操控**：muse-computeruse（53 星）对微信等怪界面有专门处理。
- **胆小党**：muse-desktop 每命令弹窗确认 + 全程日志；zendrhax-link 权限分级 + 改前备份。
- **想自己托管整个 Agent**：nanoMuse（4,490 星、GPL-3.0），注意 GPL 传染性。
- 多数项目星数个位数、新生仓，未经实测；装之前审代码、备用机先试、绝不绑主力账号与主力机。

## License

本库整理文字为 MIT；各项目自身许可证见上表，以原仓为准。
