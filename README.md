# SVPlayer

SVPlayer 是一款面向 iPhone、iPad、Mac 和 Apple TV 的私人影院播放器：连接你自己的媒体服务器、NAS、网盘和 IPTV，用一个自研播放内核把它们整理成海报墙，在四台设备上无缝续播。

SVPlayer is a private cinema player for iPhone, iPad, Mac and Apple TV. Connect your own media servers, NAS, cloud drives and IPTV, browse everything as a poster wall, and pick up where you left off on any device.

## 下载 / Download

- [App Store 下载 SVPlayer](https://apps.apple.com/app/id6834414490)（iPhone / iPad / Apple TV / Mac）
- TestFlight 公测 / Public beta：<https://testflight.apple.com/join/49dRUA4r>
- 公测交流群 / Community：QQ 群 138221712 · Telegram（App 内「设置 → 关于」可直接加入）
- 安卓版下载 / Android download： [官网地址](https://svplayer.gaotao.vip/android/SVPlayer-Android-2.1.61.apk) · [NAS 地址](https://gaotao.cc:8100/svplayer/SVPlayer-Android-2.1.61.apk)（2.1.61）

## 第三方服务 / Third-party services

- Trakt：可在「设置 → 同步与备份 → Trakt 观看记录同步」用设备码一键连接你自己的 Trakt 账号，同步观看记录；记录由你的设备直接发送到 Trakt，开发者不会收到你的令牌或观看记录。SVPlayer 使用 Trakt，但未获得 Trakt 的认可或认证。
- Trakt: connect your own Trakt account in Settings → Sync & Backup → Trakt (device-code sign-in) to sync your watch history; data goes directly from your device to Trakt. **SVPlayer uses Trakt but is not endorsed or certified by Trakt.**

## 正式版与公测版 / App Store vs. TestFlight

| | App Store 正式版 | TestFlight 公测版 |
|---|---|---|
| 获取方式 | App Store 下载，自动更新 | 用上面的公测链接加入 TestFlight |
| 更新节奏 | 经过完整测试与苹果审核后发布，稳定优先 | 新功能和修复先在这里发布，更新更快，偶有小问题 |
| 版本 | 1.1.12（121），iPhone、iPad、Mac、Apple TV | 1.1.13（125）已提交外部审核，实际可用版本以 TestFlight 显示为准 |
| Pro 功能 | 免费体验 30 次，之后可选月付 / 年付 / 终身买断 | 从 120 起，两版共用 30 次体验。测试版关闭购买，原沙盒购买不再解锁 |
| 网盘 | 不含 Google Drive | 含 Google Drive |
| 交流群入口 | 无 | 「设置 → 关于」可加入 QQ 群 / Telegram |
| 能否同时安装 | 不能：两者是同一个 App，安装其中一个会替换另一个，来源、收藏、播放进度等数据保留 | 同左 |

- 从 118 起，每个公测构建在对应平台开放公测 7 天后过期，内测和公测同时结束。期限从该平台开放公测时起算，晚安装不会顺延。请及时更新或切换到 App Store 正式版。
- Starting with build 118, each build expires for both internal and public testers 7 days after public testing starts on that platform. Installing later does not extend the deadline.
- 内测版（Internal）只给开发者自己装机验证，不对外发放。

| | App Store | TestFlight beta |
|---|---|---|
| Updates | Released after full testing and App Review; stability first | New features and fixes land here first; faster, may have rough edges |
| Pro | 30 free uses, then monthly / yearly / lifetime | From build 120, both versions share 30 free uses. Purchases are disabled in the beta. Past sandbox purchases no longer unlock Pro. |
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

### 1.1.13（TestFlight 125 / App Store 审核中）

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

### 1.1.12（TestFlight 124）

- 新增「合光」开屏动画，按窗口比例切换横竖构图。静音播放约 2.7 秒，轻点屏幕、点击窗口或按 Apple TV 遥控器确认键即可跳过。
- 从后台返回时不重播。通过外部链接进入、启用“减弱动态效果”或旁白时跳过动画。更新后的“本版新功能”会在开屏结束后出现。

A silent 2.7-second animation now plays on cold launch. Tap, click or press Select on the Apple TV remote to skip. Returning to the app, following external links, or using Reduce Motion or VoiceOver skips the animation. What's New appears after it finishes.

### 1.1.12（TestFlight 123）

- iPhone 和 iPad 恢复底部玻璃滑块，点按和拖动都能看到选中的标签。Apple TV 增加遥控器焦点高光。
- 播放、暂停、调节倍速和切换音轨、字幕时，选中状态更直观。进度条标出有效片头片尾区间。
- 优化首页海报、详情页、收藏与下载状态、文件夹布局及音乐封面的切换动效。识别到终身 Pro 权益后，设置横幅会有一次金色扫光。
- 沿用 30 次共享体验和各平台开放公测后 7 天到期的规则。测试版不提供购买或沙盒解锁。

The glass tab indicator returns on iPhone and iPad. This build refines playback controls, timeline markers, browsing transitions and Apple TV focus feedback. Recognized lifetime Pro members get a brief gold shimmer in Settings. The shared 30-use trial and seven-day beta window remain unchanged.

### 1.1.11（TestFlight 120）
- 测试版与正式版共用 30 次体验。已购买正式版的用户如在测试版中未识别到会员，请回 App Store 正式版恢复购买，无需再次付费。
- Both versions share 30 free uses. If the beta does not recognize your membership, restore purchases in the App Store version. You do not need to pay again.
- 统一 iPhone、iPad、Apple TV 和 Mac 的播放控件及面板玻璃质感。
- 在播放页按整剧或单集设置片头、片尾，支持微调一秒、分别清除和撤销。
- 显示控制栏时字幕保持原位。改善横屏时下一集提示、统计浮窗与播放控件的布局。iPad 更容易切换时长显示，Apple TV 回退确认后焦点留在进度条。
- 分集标题更易辨认。点击随机按钮关闭随机播放时恢复原播放模式，幻灯片音效按钮直达设置。
- Matched the glass finish of player controls and panels across iPhone, iPad, Apple TV and Mac.
- Set intro and credits markers per series or episode, adjust them by one second, clear either one or undo.
- Subtitles stay in place when controls appear. Improved the next episode card and stats overlay in landscape, time toggling on iPad and timeline focus on Apple TV.
- Clearer episode titles, shuffle mode restoration and direct access to audio effects from slideshows.

### 1.1.11（App Store 119 / TestFlight 118） · iPhone / iPad / Apple TV / Mac

- 改进离线下载列表的备份恢复。撤销清空历史时保留新播放进度，修复移出私密空间后文件未回到原目录的问题。
- 修复部分 Emby 和 Plex 资料库翻页漏项，改善百度网盘拖动进度后的播放恢复。
- 同一播放队列切集时保留音量和静音设置。优化画中画、后台播放、逐帧定位、照片预加载、音乐封面和 Apple TV 来源选择焦点。
- Improved backup recovery for offline downloads. Undoing a history clear keeps newer playback progress. Fixed files not returning to their original folder after removal from private storage.
- Fixed missing titles on some Emby and Plex library pages and improved playback recovery after seeking on Baidu Netdisk.
- Volume and mute settings carry over between episodes in the same queue. Improved Picture in Picture, background playback, frame stepping, photo preloading, music artwork and remote focus in the Apple TV source picker.

### 1.1.10（App Store 117） · iPhone / iPad / Apple TV / Mac

- 在文件夹中浏览照片、播放幻灯片和音乐。文件夹默认显示列表，已选布局会保留。
- 改进 Emby 和 Jellyfin 首页的平台统计，修复资料库按平台筛选时跨页漏片的问题。
- PGS 等图片字幕支持缩放、调色、移动、加粗和倾斜。字幕默认位置为 100%，显示控制栏时保持原位。音量上限调整为 100%。
- 优化夸克网盘播放。部分未识别影片可在更换海报时手动匹配。
- Browse photos, start a slideshow or play music from a folder. Folders default to list view and remember your layout.
- Improved platform counts on Home and fixed missing results across pages when filtering Emby and Jellyfin libraries by platform.
- Resize, tint, move, bold or italicize PGS image subtitles. Subtitles default to 100% position and stay in place when controls appear. Volume is capped at 100%.
- Improved Quark playback. You can match some unidentified titles manually from the poster picker.

### 1.1.10（TestFlight 116）
- PGS 等图片字幕支持加粗、倾斜、缩放、调色和上下移动，无法直接替换字体。压制在视频画面中的字幕无法单独调整。
- 字幕默认位置为 100%，点按显隐控制栏时不再上移。已保存的位置会保留。音量上限调整为 100%。
- 优化夸克视频在原画访问受限时的播放处理。部分未识别影片可从更换海报进入手动匹配。修复 iPhone 详情页滚动时的顶部暗线。修复 Mac 在内存紧张时可能发生的崩溃。
- Adjust the weight, slant, size, tint and position of PGS image subtitles. Their typeface is fixed. Burned-in captions cannot be changed separately.
- Subtitles default to 100% position and stay in place when controls appear. Saved positions are preserved. Volume is capped at 100%.
- Improved Quark playback when original-file access is restricted. Some unmatched titles can be identified from the poster picker. Fixed a dark line when scrolling on the iPhone detail page. Fixed a possible crash on Mac under memory pressure.

### 1.1.10（TestFlight 115）
- 新增照片浏览、幻灯片和音乐播放。iPhone 和 iPad 支持滑动翻页、双击缩放、长按菜单和下拉退出。
- 文件夹默认列表显示，可切换为网格。改进 Emby 和 Jellyfin 首页平台统计，修复资料库跨页筛选漏片。平台识别依赖服务器提供的元数据。
- Added photo browsing, slideshows and music playback. On iPhone and iPad, swipe between photos, double-tap to zoom, press and hold for controls, or swipe down to close.
- Folders now default to list view. Improved Home platform counts and fixed missing results across pages in Emby and Jellyfin libraries. Platform matching depends on server metadata.

### 1.1.9（App Store 114）

- 新增智能填充，可自动减少影片黑边。播放设置支持调整网络点播的预加载时长。
- Apple TV 可同步同一 iCloud 账号下支持的来源登录信息。共用电视也会收到，私密来源除外。可在电视「同步与备份」中关闭「接收来源授权」。
- iPhone、iPad 和 Mac 支持导入 M3U 文件、导出本地备份、预览和撤销恢复。恢复会替换所选的本机数据，请先预览。
- 优化 iPhone 文件夹滚动、AirPlay 视频投屏、播放手势和字幕布局。修复长时间通过 SMB 播放可能崩溃、离线续传可能误报失败的问题。
- 改进 Apple TV 遥控器焦点、无线局域网上传和部分网盘播放，优化 SMB 与 WebDAV 连接。
- Smart Fill reduces black bars. You can adjust the streaming buffer duration. Apple TV can receive supported sign-ins through iCloud, including on shared TVs. See the controls and exclusions above.
- On iPhone, iPad and Mac, import M3U files, export backups and preview or undo a restore. Preview first, as restoring replaces the selected local data.
- Improved iPhone folder scrolling, AirPlay, gestures, subtitle layout, Apple TV focus, Wi-Fi uploads, cloud playback and network connections. Fixed a possible crash during extended SMB playback and a false error when resuming downloads.

### 1.1.9（TestFlight 113）
- 在「关于与反馈 → 本版新功能」可重看新增功能介绍。Apple TV 显示无线传输更新，iPhone、iPad 和 Mac 显示本地备份与 M3U 导入。
- 优化 iPhone 网盘与 SMB 文件夹滚动、AirPlay 投屏、播放手势、字幕排版和 Apple TV 遥控器焦点。修复暂停后继续下载可能误报失败的问题。
- 暂停 DLNA 投屏和媒体源浏览。已有 DLNA 来源暂时隐藏，配置保留。仍可使用 AirPlay。
- Reopen What’s New in About & Feedback. This update improves folder scrolling on iPhone, AirPlay, gestures, subtitle layout and Apple TV focus. It also fixes a false error when resuming downloads.
- DLNA casting and browsing are paused. Existing source settings are retained but hidden. AirPlay remains available.

### 1.1.9（TestFlight 112）
- 修复长时间通过 SMB 读取视频时可能发生的崩溃。删除私密来源时只移除本机连接。新增智能填充和网络点播预加载目标时长。
- iPhone、iPad 和 Mac 支持从文件导入 M3U 列表、本地备份、恢复预览和撤销。备份不含私密来源、本地目录、IPTV、直链、密码和令牌。恢复会替换范围内的本机数据，请先预览。如需撤销，请在其他同步操作或退出应用前立即执行。
- 改进 Apple TV 无线局域网上传、夸克和天翼云盘播放，以及 SMB 和 WebDAV 连接。百度网盘按原画播放。
- Fixes a crash during long SMB playback and keeps private source deletions local. Adds Smart Fill and adjustable network preloading. On iPhone, iPad and Mac, import M3U files and preview or undo local restores. Improves Wi-Fi uploads on Apple TV, NAS connections, and Quark and Tianyi playback.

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
