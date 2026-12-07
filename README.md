# SVPlayer

SVPlayer 是一款面向 iPhone、iPad、Mac 和 Apple TV 的私人影院播放器：连接你自己的媒体服务器、NAS、网盘和 IPTV，用一个自研播放内核把它们整理成海报墙，在四台设备上无缝续播。

SVPlayer is a private cinema player for iPhone, iPad, Mac and Apple TV. Connect your own media servers, NAS, cloud drives and IPTV, browse everything as a poster wall, and pick up where you left off on any device.

## 下载 / Download

- App Store：搜索 “SVPlayer”（iPhone / iPad / Apple TV / Mac）
- TestFlight 公测 / Public beta：<https://testflight.apple.com/join/49dRUA4r>
- 公测交流群 / Community：QQ 群 138221712 · Telegram（App 内「设置 → 关于」可直接加入）

## 第三方服务 / Third-party services

- Trakt：可在「设置 → 外部服务 → Trakt」用设备码一键连接你自己的 Trakt 账号，同步观看记录；记录由你的设备直接发送到 Trakt，开发者不会收到你的令牌或观看记录。SVPlayer 使用 Trakt，但未获得 Trakt 的认可或认证。
- Trakt: connect your own Trakt account in Settings → External Services → Trakt (device-code sign-in) to sync your watch history; data goes directly from your device to Trakt. **SVPlayer uses Trakt but is not endorsed or certified by Trakt.**

## 正式版与公测版 / App Store vs. TestFlight

| | App Store 正式版 | TestFlight 公测版 |
|---|---|---|
| 获取方式 | App Store 下载，自动更新 | 用上面的公测链接加入 TestFlight |
| 更新节奏 | 经过完整测试与苹果审核后发布，稳定优先 | 新功能和修复先在这里发布，更新更快，偶有小问题 |
| 当前版本 | 1.1.3 | 1.1.3 |
| Pro 功能 | 免费体验 30 次，之后可选月付 / 年付 / 终身买断 | 公测期间免费使用全部 Pro 功能 |
| 网盘 | 不含 Google Drive | 含 Google Drive |
| 交流群入口 | 无 | 「设置 → 关于」可加入 QQ 群 / Telegram |
| 能否同时安装 | 不能：两者是同一个 App，安装其中一个会替换另一个，来源、收藏、播放进度等数据保留 | 同左 |

- 公测版构建一般 90 天后过期，请保持 TestFlight 更新；想要稳定使用请选 App Store 正式版。
- 内测版（Internal）只给开发者自己装机验证，不对外发放。

| | App Store | TestFlight beta |
|---|---|---|
| Updates | Released after full testing and App Review; stability first | New features and fixes land here first; faster, may have rough edges |
| Pro | 30 free plays, then monthly / yearly / lifetime | All Pro features free during the beta |
| Google Drive | Not included | Included |

## 主要功能 / Features

**片源 / Sources**
- Emby、Jellyfin、Plex 媒体服务器（双向同步观看进度）
- NAS 与本地网络：SMB、WebDAV、NFS、FTP/SFTP、DLNA、AList、CloudDrive2，局域网自动发现
- 网盘：百度网盘、阿里云盘、夸克、天翼云盘、移动云盘、115、光鸭云盘、OneDrive、Dropbox 等
- IPTV 直播订阅（M3U / EPG），支持多线路、自动识别 APTV 专用源

**媒体库 / Library**
- 海报墙与自动刮削（TMDB，可填自己的 Key），大片库（上万部）快速浏览与排序
- 多源评分：IMDb、烂番茄、Metacritic、Trakt、Letterboxd 等（无需配置即可显示，也可填自己的 MDBList 密钥）
- 收藏、观看记录、继续观看，iCloud 同步（可按来源、按设备类型分别控制）
- 私密空间与无痕播放

**播放 / Playback**
- 自研 SV 播放内核：4K、HDR10、HDR10+、杜比视界、杜比全景声，硬件解码优先、自动兼容
- 画面与色彩：亮度、对比度、饱和度、伽马、色温与一键预设，低清画面放大
- 字幕：内嵌 / 外挂（SRT、ASS、PGS 等），按画面大小缩放，可导入自定义字体，画中画显示字幕，AI 字幕
- 弹幕（兼容弹弹play）、片头片尾跳过、倍速与长按快进/快退、画中画、AirPlay
- Apple TV：遥控器原生拖动进度、焦点预览

**直播 / Live TV**
- 列表 / 卡片两种模式，卡片模式自动显示频道预览图与可用状态
- 频道播放失败自动重试、切换线路、跳到下一个频道
- 可选“合并同名频道”

**连接服务 / Services**
- Trakt 一键登录（配对码 / 扫码），同步观看记录与追剧

## 版本记录 / Release Notes

### 1.1.3（TestFlight 公测）
- 直播卡片模式与频道预览；播放失败自动重试并切到下一个频道
- 画面与色彩调节（5 项参数 + 预设）
- 字幕字号按画面等比缩放（iPad 可调得更大），支持一次导入多个字体；画中画显示字幕
- Trakt 一键登录；弹幕支持弹弹play 自动匹配
- 多源评分默认可用，修复评分不显示；海报卡片去掉评分角标
- 直播订阅可关闭“合并同名频道”，自动识别 APTV 专用源

### 1.1.2（App Store）
- 大媒体库浏览与排序更快
- Apple TV 网盘视频可断点续播，遥控器拖动进度更顺手
- iPhone 搜索自动弹出键盘、海报显示年份与评分、点状态栏回到顶部
- 播放器手势、字幕样式、竖屏抽屉、画中画提示等多项改进；iPad 多项布局修复

### 1.1.1（App Store）
- 全新“同步与备份”，可按来源 / 设备分别控制同步，防误删保护
- 刮削识别与网盘扫描改进，长按左侧快退，设置内搜索，多源评分

## 反馈 / Feedback

- 在本仓库提交 Issue，或在 TestFlight 中截屏反馈
- Open an issue here, or send feedback with a TestFlight screenshot

## 开源许可 / Licenses

- [开源许可声明 / Open Source Licenses](LICENSES.md)
