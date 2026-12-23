# SVPlayer

SVPlayer 是一款面向 iPhone、iPad、Mac 和 Apple TV 的私人影院播放器：连接你自己的媒体服务器、NAS、网盘和 IPTV，用一个自研播放内核把它们整理成海报墙，在四台设备上无缝续播。

SVPlayer is a private cinema player for iPhone, iPad, Mac and Apple TV. Connect your own media servers, NAS, cloud drives and IPTV, browse everything as a poster wall, and pick up where you left off on any device.

## 下载 / Download

- [App Store 下载 SVPlayer](https://apps.apple.com/app/id6834414490)（iPhone / iPad / Apple TV / Mac）
- TestFlight 公测 / Public beta：<https://testflight.apple.com/join/49dRUA4r>
- 公测交流群 / Community：QQ 群 138221712 · Telegram（App 内「设置 → 关于」可直接加入）
- 安卓版下载 / Android download [NAS 地址](https://gaotao.cc:8100/svplayer/SVPlayer-Android-2.1.63.apk)（2.1.63）

## 第三方服务 / Third-party services

- Trakt：可在「设置 → 同步与备份 → Trakt 观看记录同步」用设备码一键连接你自己的 Trakt 账号，同步观看记录；记录由你的设备直接发送到 Trakt，开发者不会收到你的令牌或观看记录。SVPlayer 使用 Trakt，但未获得 Trakt 的认可或认证。
- Trakt: connect your own Trakt account in Settings → Sync & Backup → Trakt (device-code sign-in) to sync your watch history; data goes directly from your device to Trakt. **SVPlayer uses Trakt but is not endorsed or certified by Trakt.**

## 正式版与公测版 / App Store vs. TestFlight

| | App Store 正式版 | TestFlight 公测版 |
|---|---|---|
| 获取方式 | App Store 下载，自动更新 | 用上面的公测链接加入 TestFlight |
| 更新节奏 | 经过完整测试与苹果审核后发布，稳定优先 | 新功能和修复先在这里发布，更新更快，偶有小问题 |
| 版本 | iPhone、iPad、Apple TV 为 1.1.16（134）；Mac 为 1.1.14（126），1.1.16 审核中 | 1.1.16（133），以 TestFlight 显示为准 |
| Pro 功能 | 免费体验 30 次，之后可选月付 / 年付 / 终身买断 | 从 128 起，测试版可免费体验 50 次，正式版为 30 次，已用次数合并计算。测试版关闭购买，原沙盒购买不再解锁 |
| 网盘 | 不含 Google Drive | 含 Google Drive |
| 交流群入口 | 无 | 「设置 → 关于」可加入 QQ 群 / Telegram |
| 能否同时安装 | 不能：两者是同一个 App，安装其中一个会替换另一个，来源、收藏、播放进度等数据保留 | 同左 |

- 从 118 起，每个公测构建在对应平台开放公测 7 天后过期，内测和公测同时结束。期限从该平台开放公测时起算，晚安装不会顺延。请及时更新或切换到 App Store 正式版。
- Starting with build 118, each build expires for both internal and public testers 7 days after public testing starts on that platform. Installing later does not extend the deadline.
- 内测版（Internal）只给开发者自己装机验证，不对外发放。

| | App Store | TestFlight beta |
|---|---|---|
| Updates | Released after full testing and App Review; stability first | New features and fixes land here first; faster, may have rough edges |
| Pro | 30 free uses, then monthly / yearly / lifetime | From build 128, the beta includes 50 free uses and the App Store version 30; used ones count toward both. Purchases are disabled in the beta. Past sandbox purchases no longer unlock Pro. |
| Google Drive | Not included | Included |

## 主要功能 / Features

**片源 / Sources**
- Emby、Jellyfin、Plex 媒体服务器（双向同步观看进度）
- NAS 与本地网络：SMB、WebDAV、NFS、FTP/SFTP、AList、CloudDrive2，支持在局域网发现设备（受平台和网络权限限制）
- 网盘：百度网盘、阿里云盘、夸克、天翼云盘、移动云盘、115、光鸭云盘、OneDrive、Dropbox 等
- IPTV 直播订阅（M3U / EPG），支持多线路、自动识别 APTV 专用源

**媒体库 / Library**
- 海报墙与自动刮削（TMDB，可填自己的 Key），大片库（上万部）快速浏览与排序
- 多源评分：IMDb、烂番茄、Metacritic、Trakt、Letterboxd 等（无需配置即可显示，也可填自己的 MDBList 密钥）
- 收藏、观看记录、继续观看和 iCloud 同步，可在「同步与备份」管理同步内容
- 私密空间与无痕播放

**播放 / Playback**
- 自研 SV 播放内核：4K、HDR10、HDR10+、杜比视界、杜比全景声，硬件解码优先、自动兼容
- 画面与色彩：亮度、对比度、饱和度、伽马、色温与一键预设，低清画面放大
- 字幕：内嵌 / 外挂（SRT、ASS、PGS 等），按画面大小缩放，可导入自定义字体，画中画显示字幕，支持在设备上识别语音生成字幕
- 弹幕（兼容弹弹play）、片头片尾跳过、倍速与长按快进/快退、画中画、AirPlay
- Apple TV：遥控器原生拖动进度、焦点预览

**直播 / Live TV**
- 列表 / 卡片两种模式，卡片模式自动显示频道预览图与可用状态
- 频道播放失败自动重试、切换线路、跳到下一个频道
- 可选“合并同名频道”

**连接服务 / Services**
- Trakt 一键登录（配对码 / 扫码），同步观看记录与追剧

**1.1.10 照片与音乐 / Photos and music**
- 从文件夹浏览照片、播放幻灯片或听音乐，可用均衡器调整音色。首次浏览默认使用列表，已选布局会保留。
- Browse photos, run a slideshow or play music with an equalizer. Folders default to list view and remember saved layouts.

**1.1.9 备份与登录同步 / Backups and sign-in sync**
- iPhone、iPad 和 Mac 支持本地文件备份。在「同步与备份」管理 Apple TV 登录同步。首次同步时，请在手机和电视上同时打开 SVPlayer。
- 同一 iCloud 账号下的共用电视也能收到支持的来源登录信息，不包括私密来源、FTP、SFTP 和 Google Drive。要停止接收，请在电视上关闭「接收来源授权」。已有登录会保留。手机把来源设为私密后，电视收到同步标记才会隐藏该来源。删除前请看确认框，选择「从所有设备删除」会影响其他设备。
- Manage Apple TV sign-ins in Sync & Backup. Local file backups are available on iPhone, iPad and Mac. Open SVPlayer on both devices for the first sync. Shared TVs using the same iCloud account can also receive sign-ins. Private sources, FTP, SFTP and Google Drive are excluded. Turning off Receive Source Authorization on the TV keeps existing sign-ins. Marking a source private on your phone hides it on the TV once the change syncs. Check the confirmation before deleting a source. Deletion can sync across devices.

## 版本记录 / Release Notes

### 2.1.63（Android）

- 媒体库扫描时不再弹出进度提示，也不再显示目录和文件计数。
- 启动应用、恢复备份或修改库名时不会自动扫描。新增目录时只扫描新目录。
- 需要查找推荐目录时，在建库向导里点「智能扫描建库」。下拉可增量刷新，设置中仍可全量扫描或停止当前扫描。

Library scans no longer display progress banners or folder and file counts. Starting the app, restoring a backup or renaming a library no longer starts a scan. Adding folders indexes only the new ones. Tap “Scan for libraries” in the setup wizard for suggestions, pull down to refresh, or use Settings to run a full scan or stop the current scan.

### 2.1.62（Android）

- 修复阿里云盘播放失败问题，保持原画直链优先，避免低速误判后错误切换转码。
- 停止后台重复扫描，改为用户主动刷新或从设置中发起扫描。

Keeps Aliyun original links as the primary playback path and avoids switching valid but slow links to transcoding. Repeated background library scans are removed. Scanning now starts from an explicit user refresh or Settings action.

### 2.1.61（Android）

- 修复部分 Android 9 设备无法覆盖安装更新的问题。
- 全屏播放时隐藏底部进度条，减少观看干扰。
- 继续修复 Android TV 返回后的焦点恢复和遥控器方向键导航。
- 发布包增加原生播放库一致性校验，避免发布不完整的 APK。

Fixed update installation failures on some Android 9 devices where the new APK could not replace the installed version. The bottom progress bar is hidden during fullscreen playback. Android TV focus restoration and D-pad navigation after back navigation are improved. Release checks ensure that the APK contains the verified native playback libraries.

### 2.1.60（Android）

- 修复 Android 9 电视资料库返回后的遥控器失焦问题。详情返回、资料库直接返回、筛选层关闭以及 Live、History、Search 返回后都能恢复焦点。
- 修正发布构建路径，确保 APK 内置原生播放库与已验证源码一致。

Fixed Android TV focus loss after back navigation on Android 9. Focus is restored after returning from details, direct library browsing, closing the filter layer, and returning from Live, History and Search. The release build also verifies that bundled native playback libraries match the validated sources.

### 1.1.16（App Store 134 / TestFlight 133）

- 长按文件夹选“含子目录全部播放”不再只有一部，后面的会按顺序自动接上。
- 修复 WMV 等格式画面来回跳，以及部分 MKV 打不开或进度不动。
- 连点下一集或返回首页时，不会再被旧影片抢回去。起播失败不再丢掉续播位置。
- 网盘和局域网目录读取失败时会明确提示，不再显示成空文件夹，登录续期更稳。
- 从“继续观看”移除的影片不会自己冒回来，多设备进度同步更准。
- 字幕自动匹配、弹幕避让、直播备用线路和电台播放更可靠。
- 超大文件夹和上千集的剧集更流畅，补齐多种语言翻译，放大字号后按钮不再被切掉。

A reliability release after a full review on every platform. Playing a folder with its subfolders now continues through every video in order. Fixed WMV frames jumping back and forth and some MKV files that would not open. Folder errors on cloud drives and the local network are shown clearly. Items removed from Continue Watching stay removed. Subtitle matching, live backup lines and large folders are improved.

### 1.1.15（TestFlight 128）

- 媒体库识别大改：国产剧文件夹不再混进电影，“庆余年2”“第01回”“0725”等命名能归到正确的剧和季，剧集不易再分散。
- 未识别的视频单独放在“未识别”分栏，同一文件夹收成一张卡，点进去可逐个匹配。
- Apple TV 同步到新媒体库后自动首次扫描。115 文件夹失效时提示重新选择。
- 播放界面新增“音效”，共 8 种：原声、家庭影院、震撼大片、音乐现场、体育赛事、综艺剧集、人声清晰、夜间观影。切换时不再重新加载影片，手机扬声器和耳机音响分别调音。
- 中间按钮改为上一集、下一集，快进快退用长按、双击或拖动进度条。画面比例移到右上角。
- 修复部分影片起播时反复暂停，改进远程视频起播、拖动和音轨选择，修复 Mac 播放时进入睡眠。
- Emby 可自定义客户端名称和 UA，随来源同步。

Library matching is much improved: films no longer land in drama folders, and irregular names join the right show and season. Unmatched videos get their own section, one card per folder. Apple TV scans newly synced libraries on its own. A new Sound Mode button offers 8 options, tuned separately for speakers and headphones, and switching no longer reloads the video. Previous and next episode buttons replace the 30-second skips, and aspect ratio moved to the top right. Fixed repeated pauses at start and Mac sleep during playback. Emby client name and User-Agent can be customised and sync with sources.

### 1.1.14（App Store 126）

- iPhone、iPad 和 Apple TV 修复部分用户无法购买 SVPlayer Pro 或恢复购买的问题。已购买的用户无需重复付费。
- Mac 修复播放时进度条上下跳动的问题，优化启动和界面切换动效，为永久 Pro 用户增加金色会员标识。

On iPhone, iPad and Apple TV, this update fixes an issue that prevented some users from purchasing SVPlayer Pro or restoring purchases. Existing customers do not need to pay again.

On Mac, the playback bar stays in place during playback. This update also improves launch and transition animations and adds a gold badge for lifetime Pro members.

### 1.1.13（TestFlight 125 / App Store iPhone、iPad、Apple TV）

- 修复播放过程中进度条上下跳动的问题，播放时保持进度条固定。
- 保留四端统一的玻璃质感播放界面与开屏动画。
- 修复字幕更新时播放控件位置受到动态内容影响的问题。

Fixes the playback progress bar moving vertically during playback and keeps it anchored while subtitles update. The unified glass playback interface and launch animation remain enabled across iPhone, iPad, Apple TV and Mac.

### 1.1.12（App Store 121）

- 统一 iPhone、iPad、Apple TV 和 Mac 的播放控件及面板玻璃质感。
- 在播放页按整剧或单集设置片头、片尾，支持微调一秒、分别清除和撤销。
- 显示控制栏时字幕保持原位。改善横屏时下一集提示、统计浮窗与播放控件的布局。iPad 更容易切换时长显示，Apple TV 回退确认后焦点留在进度条。
- 分集标题更易辨认。点击随机按钮关闭随机播放时恢复原播放模式，幻灯片音效按钮直达设置。

Matched the glass finish of player controls and panels across iPhone, iPad, Apple TV and Mac. Set intro and credits markers per series or episode with one-second adjustment, separate clear and undo. Subtitles stay in place when controls appear. Improved the next episode card, stats overlay, iPad time toggling, Apple TV timeline focus, episode titles, shuffle restoration and slideshow audio-effects access.

## 反馈 / Feedback

- 在本仓库提交 Issue，或在 TestFlight 中截屏反馈
- Open an issue here, or send feedback with a TestFlight screenshot

## 开源许可 / Licenses

- [开源许可声明 / Open Source Licenses](LICENSES.md)
