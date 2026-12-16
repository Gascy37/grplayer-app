# GRPlayer

<div align="center">
<img src="./images/icon.png" alt="logo" width="80" />
<h1>GRPlayer</h1>

一款使用 Java 构建的 Android 原生 B 站第三方音频播放器。  
更轻量、更沉浸，聚焦 B 站音频的搜索、播放、收藏、缓存导出与歌词体验。

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Java-orange?style=flat-square&logo=openjdk&logoColor=white)
![UI](https://img.shields.io/badge/UI-Material%203-6750A4?style=flat-square)
![Player](https://img.shields.io/badge/Player-Media3-1DB954?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
</div>

---

> [!NOTE]
> 说明：源代码和安装包在 [Releases](https://github.com/Gascy37/grplayer-app/releases)，并不在仓库目录。

---

## 重大变更（V4.0.0）

从 V4.0.0 开始，GRPlayer 正式从「网易云 + B 站混合播放器」调整为**纯粹的 B 站音频播放器**。

> 如果你此前收藏过网易云音乐歌曲，这些歌曲在 V4.0.0 及之后版本中将无法播放。建议使用收藏夹详情页三点菜单中的「清除失效内容」整理收藏夹。

---

## 屏幕截图

 首页 | 播放器 | 歌词页 | 设置页 |
 :--: | :--: | :--: | :--: |
 ![首页](./images/home.png) | ![播放器](./images/player.png) | ![歌词页](./images/lyrics.png) | ![设置页](./images/settings.png) |

---

## 功能特性

### SkyhueEngine 向天借色引擎（视觉取色）

SkyhueEngine 是 GRPlayer 的封面取色与流光配色引擎，统一服务播放页、歌词页、底部播放条、悬浮播放条、频谱与发光歌词等视觉场景。

- **统一流程**：B 站封面缩略图 `34w_20h` → 居中裁剪 `16x16` → 全局色彩采样 → 色相融合 / 肉色隔离 / 无彩色保护 → 颜色规范化。
- **颜色策略**：规范化阶段只提升纯度、减少浑浊；明度采用莫兰迪低对比策略。
- **流光一致性**：流光背景使用进程级全局时间基准，跨页面、跨实例方向一致。
- **缓存与竞态**：内存 LRU + 磁盘 JSON 缓存；取色请求带 target tag 与当前歌曲 id 双校验，降低快速切歌时的回调覆盖问题。

### 搜索、链接识别与历史

- 支持 B 站关键词搜索，展示标题、UP 主、封面与时长。
- 支持粘贴 B 站视频链接、BV 号、AV 号、`b23.tv` 短链，自动识别并跳转结果页；失败时回退关键词搜索。
- 支持识别 `space.bilibili.com/<mid>/lists/<id>` 合集链接与 `?type=series` 系列链接，直接进入合集 / 系列远程列表页。
- 支持从其他应用分享文本到 GRPlayer，自动识别视频 / 合集 / 系列链接。
- 搜索结果页长按顶栏进入搜索模式；搜索历史最多保存 300 条，支持单条删除、清空与结果缓存同步清理。
- 「设置 → 平台管理」可切换 B 站分区限制：仅音乐区（默认）/ 不限制。

### 播放、队列与音质

- 基于 Media3 `MediaSessionService` 后台播放，支持通知栏控制。
- 支持播放/暂停、上一首、下一首、进度拖拽、顺序播放、随机播放、循环模式、单曲循环。
- 播放页可打开队列面板，支持快速切歌与临时移出本次队列。
- 搜索结果单曲点击按单曲播放；合集 / 远程列表点击条目以当前列表作为播放队列。
- 支持定时关闭、软件音量、`0.40x ~ 1.60x` 磁带式变速变调。
- B 站音质支持 `64K / 132K / 192K`，播放、缓存、导出统一遵循；支持固定音质、从高到低、从低到高兜底策略。
- 播放页支持大封面、锁定模式、背景模式、封面形状与旋转、标题自适应字号（长按标题切换）、歌曲详情、悬浮重试消息。

### 合集、系列与分 P

- 从播放页可进入当前视频所在合集；若不在合集内但为多 P 视频，则展示独立分 P 列表。
- 合集支持分页加载，可分页拉取全部并收藏为本地收藏夹。
- 独立多 P 视频支持展开 / 收起分 P；分 P 元数据磁盘缓存默认 30 天 TTL，启动时异步清理过期缓存。
- 列表仅对可见项懒加载预取分 P 元数据，降低首次进入大列表时的请求量。
- 从播放页进入合集 / 分 P 页时可自动定位并高亮当前播放分 P。
- 搜索或分享的合集 / 系列链接进入远程列表页，支持分页加载、滚动加载更多、收藏整个合集 / 系列、跳转 B 站网页查看。

### 收藏与歌单

- 本地收藏夹支持新建、收藏到多个文件夹、拖拽排序、收藏夹内歌曲排序。
- 支持一键拉取视频合集 / 系列全部视频并保存为本地收藏夹。
- 支持 JSON 歌单导入导出；导入时可还原收藏夹类型与来源 ID。
- 收藏夹详情页支持清除旧版网易云失效内容，可仅清除或清除并复制失效歌名。

### 缓存与导出

- 支持缓存 B 站音频并离线播放，缓存音质遵循 B 站音质与兜底策略。
- 缓存管理显示进度，支持取消缓存、删除缓存。
- 支持导出到 `/Music/GRPlayer/`，自动识别 `.mp3`、`.flac`、`.m4a`、`.mp4` 等扩展名。
- 缓存 / 导出均带进度与取消操作。
- 每日最多导出 20 个文件；成功导出后进入 60 秒冷却。
- 适配 Android 11+ 所有文件访问权限与旧版存储权限。
- 封面缓存分层管理：列表小图设有定期清理周期，大图按数量上限淘汰，减少长期占用同时保留常用封面。

### 歌词与桌面歌词

- 支持 LRC `[mm:ss.xxx]` / `[mm:ss:xxx]` / `[mm:ss]` 时间戳解析。
- 同时解析 YRC 逐字歌词，并与 LRC 择优使用。
- 自动合并翻译歌词，支持「原文 + 翻译」「仅翻译」「仅原文」。
- 播放进度实时高亮当前行，平滑滚动，点击歌词行可跳转；跳转位置已计入当前偏移量。
- 支持歌词字号、对齐方式、翻译显示模式配置。
- **支持单曲时间轴偏移**：在歌词页三点菜单中可为当前歌曲单独设置偏移，范围 `±120000ms`（±2 分钟），用于纠正歌词文件本身的整体错位，例如片头旁白、现场版与录音室版的时长差异。菜单项会直接显示当前偏移值，如 `时间轴偏移(+120ms)`。偏移按歌曲独立存储，多 P 视频的不同分 P 互不影响。
- 歌词页内可搜索网易云歌曲并替换当前歌词；自动匹配也可从视频标题提取歌名并搜索候选。网易云接口仅用于歌词匹配 / 搜索，不作为播放源。
- 支持导出 LRC 歌词文件。
- 桌面歌词支持浅色、深色、根据封面渐变、优雅的发光四种样式。
- 「优雅的发光」支持描边色 / 歌词色、发光与光照范围、描边粗细、抖动、逐字颤抖、逐字歌词、淡入淡出，以及根据封面渐变。
- 「未找到歌词」标记保留 7 天，过期后自动失效并重新匹配；手动搜索并应用歌词后立即清除该标记。

### 频谱与均衡器

- 通过 Media3 音频处理器采集 PCM 数据，使用 FFT 计算实时频谱。
- 支持柱式、环式、块式三种频谱样式。
- 频谱颜色支持 MD3 默认色与根据封面渐变取色。
- 频段按时对数刻度在频域 bin 轴上均分，低频到高频的分布与听感一致；对因 FFT 分辨率不足而无法区分的相邻频段采用线性插值补全，避免出现多根柱子高度完全相同的「花瓣」现象。
- 频谱仅在播放页、且封面大图为圆形时显示。
- 15 段图形均衡器基于 `DynamicsProcessing`，需 Android 9 及以上。
- 支持平坦、开发者自用、自定义预设，并支持每段滑块与 +/- 精调。
- 进入均衡器页时暂停并锁定播放控件，退出后恢复。

### 界面、悬浮窗与交互

- 基于 Material 3，支持跟随系统、浅色、深色模式。
- 提供多种主题配色。其中「棍母白」采用 MD3 中性色板实现：明亮模式为浅色背景配深色控件，深色模式为深色背景配浅色控件，容器层级由中性灰阶递进，保证层次分明且不偏色。
- 播放页背景支持 MD3 背景、封面渐变、流光；底部播放条背景独立设置。
- 更多界面使用随机风景图除播放页、歌词页、分享接收页外，其余页面使用随机风景图背景，并按主题应用遮罩。
- 底部播放条自动注入各页面底部，支持默认 / 全播放条样式；点击始终返回已有的播放页，不会重复叠加新页面。
- 悬浮播放条支持系统上层显示与拖拽，需悬浮窗权限；悬浮播放条与桌面歌词会随 App 前后台自动显示 / 隐藏。
- 封面形状支持 MD3 圆角与圆形；圆形时可开启缓慢旋转。
- 支持系统栏适配、电池优化引导、全局点击防抖、悬浮窗权限校验。
- 设置页展示累计听歌时长，仅统计完整播放，播放结束时实时刷新。
- 启动后从 GitHub Releases 检查更新，更新日志支持 Markdown 渲染；可跳转下载或忽略此版本。
- 主页顶栏消息按钮进入公告页，未读时显示红点，点击后标记已读。
- 设置页提供捐赠入口，捐赠页直接展示二维码。

---

## 技术栈

- **语言**：Java
- **UI**：AndroidX、Material Components for Android、Material 3、RecyclerView、ConstraintLayout、TabLayout
- **播放**：AndroidX Media3 ExoPlayer、MediaSessionService、Media3 OkHttp DataSource、SimpleCache、DefaultLoadControl
- **音频处理**：Media3 BaseAudioProcessor、SonicAudioProcessor、FFT、DynamicsProcessing（Android 9+）、AudioTrack PlaybackParams
- **网络**：OkHttp、B 站 API Client、WBI 签名与密钥缓存、B 站合集 / 系列 API、网易云官方歌词 / 搜索直连接口、GitHub Releases
- **图片**：自定义 ImageLoader + LruCache + 磁盘缓存，适配 B 站封面 `@w_h` 缩略语法与防盗链 Referer；随机风景图加载器
- **存储**：SharedPreferences、内部缓存目录、SAF 文件选择器
- **异步**：ExecutorService、Handler、HandlerThread、Choreographer
- **歌词**：自定义 LrcParser，支持 LRC / YRC / 翻译合并；单曲时间轴偏移持久化
- **Markdown**：Markwon（更新日志）
- **构建**：Gradle、Android Gradle Plugin 8.0.0

---

## 项目结构

```text
app/src/main/java/com/gascy/grplayer/
├── MainActivity.java
├── SearchActivity.java
├── SearchDetailActivity.java
├── SeasonListActivity.java
├── BiliRemoteListActivity.java
├── FolderDetailActivity.java
├── PlayerActivity.java
├── LyricActivity.java
├── SettingsActivity.java
├── SettingsAppearanceActivity.java
├── SettingsPlaybackActivity.java
├── SettingsFloatingActivity.java
├── SettingsLyricActivity.java
├── SettingsNetworkActivity.java
├── SettingsPlatformActivity.java
├── SettingsSpectrumActivity.java
├── HistoryActivity.java
├── EqualizerActivity.java
├── DonationActivity.java
├── AnnouncementActivity.java
├── ShareReceiverActivity.java
├── BaseActivity.java
├── adapter/
├── data/
├── model/
├── net/
├── playback/
├── ui/
└── util/
```

资源目录：

```text
app/src/main/res/
├── layout/
├── drawable/
├── anim/
└── values/
```

核心模块说明：

- `net/`：B 站 API Client、WBI 签名、IP 伪装拦截器、B 站链接识别与解析（视频 / BV / AV / b23 / 合集 / 系列）、网易云官方歌词 / 搜索直连、GitHub 更新检查。
- `playback/`：PlayerManager、PlaybackService、频谱音频处理器。
- `ui/`：MiniPlayer、悬浮播放条、桌面歌词、悬浮重试消息、流光背景、频谱 View、发光文字 View。
- `data/`：收藏库、缓存、导出、歌词缓存、单曲时间轴偏移、搜索历史、均衡器、设置、分 P 元数据缓存。
- `util/`：歌词解析、封面渐变 / 向天借色、流光取色、歌词匹配、JSON 歌单、导出弹窗、分 P 展开辅助、随机风景图加载等。

---

## 构建与运行

1. 使用 Android Studio 打开项目。
2. 等待 Gradle 同步完成。
3. 连接 Android 设备或启动模拟器。
4. 运行应用。
5. 首次启动时按需授予通知、存储 / 所有文件访问、悬浮窗等权限。
6. 均衡器功能需要 Android 9 及以上系统。
7. 频谱功能需要在播放页将封面大图形状切换为圆形后开启。
8. 悬浮重试消息需要在设置中开启，并授予悬浮窗权限。

---

## 配置说明

- B 站 API 基地址位于 `BiliApiClient.BASE`；如需调整请修改该常量。
- 网易云官方歌词 / 搜索直连接口位于 `NeteaseDirectLyricClient`，仅用于 B 站歌词匹配与歌词搜索。
- 「伪装请求 IP」默认关闭，可随机生成请求 IP，降低按 IP 限流影响；请根据实际使用场景与相关服务条款谨慎开启。
- B 站分区限制、B 站音质选择与音质兜底策略位于「设置 → 平台管理」。
- 软件音量独立于系统音量，可在「设置 → 播放设置 → 音量」中单独调节。
- 悬浮重试消息可在「设置 → 播放设置 → 重试」中开启，并需授予悬浮窗权限。
- 频谱仅圆形封面生效；频谱样式与颜色可在「设置 → 频谱设置」中调整。
- 底部播放条背景可在「设置 → 界面设置」中独立配置，与播放页背景互不影响。
- 更多界面使用随机风景图可在「设置 → 界面设置」中开启。
- 播放速度可在播放页右上角菜单的「倍速」中设置，支持 `0.10x ~ 3.00x`。
- 单曲歌词时间轴偏移在歌词页三点菜单中调整，仅对当前歌曲生效；歌词字号、对齐方式、翻译显示模式位于「设置 → 歌词设置」。
- 分 P 元数据磁盘缓存默认 30 天 TTL，App 启动时会异步清理过期缓存；列表按可见项懒加载预取。
- 自动检查更新使用 GitHub Releases，可在弹窗中选择跳转下载或忽略该版本。
- 旧版网易云收藏可通过收藏夹详情页三点菜单中的「清除失效内容」清理。

---

## 隐私与数据

- 收藏夹、设置、缓存、搜索历史、歌词缓存、封面缓存、单曲时间轴偏移等数据默认保存在本地。
- 本项目自身不包含用户画像、广告或主动上传个人数据的逻辑。
- 网络请求会发送至 B 站公开 API、网易云官方歌词 / 搜索接口（仅歌词能力）、GitHub Releases 更新接口；启用更多界面使用随机风景图时还会请求 imgapi.cn 风景图接口。请自行确认是否使用。
- 伪装 IP 仅用于降低按 IP 维度限流影响，默认关闭，请遵守相关服务条款与法律法规。
- 自动检查更新仅请求 GitHub Releases 接口，不会上传本地数据。
- 更新日志与捐赠页的 Markdown / 图片渲染均在本地完成。

---

## 版本历史

- 版本更新记录请查看 [Releases](https://github.com/Gascy37/grplayer-app/releases)。

---

## 致谢

感谢以下开源项目与生态：

- AndroidX
- Material Components for Android
- OkHttp
- AndroidX Media3
- Markwon
- AndroidIDE
- 以及所有为 Android 开源社区做出贡献的开发者

同时也感谢 [BBPlayer](https://github.com/bbplayer-app/BBPlayer) 同类音乐播放器项目带来的设计灵感、B 站接口调用方式。

---

## 捐赠

谢谢捐赠我可以喝可乐啦😋

<div align="center">
  <img src="./images/donation.png" alt="Donation" width="240" height="240" />
</div>

---

## 开源许可

本项目采用 MIT 许可。详见 [LICENSE](./LICENSE)。
