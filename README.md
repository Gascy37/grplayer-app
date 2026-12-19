<div align="center">

<img src="./images/icon.png" alt="GRPlayer" width="96" />

# GRPlayer

**一款 Java 原生构建的 B 站第三方音频播放器**
更轻量、更沉浸，专注 B 站音频的搜索、播放、收藏、缓存导出与歌词体验
<p><sub>参考 <a href="https://github.com/bbplayer-app/BBPlayer">BBPlayer</a> 自行实现，功能与体验向其看齐</sub></p>

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logo=white)](https://github.com/Gascy37/grplayer-app/releases)
[![Min Android](https://img.shields.io/badge/Min%20Android-7.0%2B%20(API%2024)-E8A33D?style=flat-square&logo=android&logo=white)](https://github.com/Gascy37/grplayer-app)
[![Language](https://img.shields.io/badge/Language-Java-orange?style=flat-square&logo=openjdk&logo=white)](https://github.com/Gascy37/grplayer-app)
[![UI](https://img.shields.io/badge/UI-Material%203-6750A4?style=flat-square)](https://m3.material.io)
[![Player](https://img.shields.io/badge/Player-Media3-1DB954?style=flat-square)](https://developer.android.com/media/media3)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)

</div>

> [!NOTE]
> 源代码与安装包在 [Releases](https://github.com/Gascy37/grplayer-app/releases)，不在仓库目录中。

> [!IMPORTANT]
> 自 **V4.0.0** 起，GRPlayer 调整为**纯粹的 B 站音频播放器**。旧版本收藏的网易云歌曲将无法播放，可在收藏夹详情页右上角菜单使用「清除失效内容」进行整理。

## 截图

<p align="center">
  <img src="./images/home.png" alt="首页" width="19%" />
  <img src="./images/player.png" alt="播放器" width="19%" />
  <img src="./images/lyrics.png" alt="歌词页" width="19%" />
  <img src="./images/settings.png" alt="设置页" width="19%" />
</p>

<p align="center"><sub>首页 · 播放器 · 歌词页 · 设置页</sub></p>

## 功能特性

### 搜索与导入

**更自由、更直接的入口**，关键词、视频链接、BV / AV 号、b23.tv 短链与合集系列链接都能一贴即达

- B 站关键词搜索，附带封面、UP 主与时长
- 支持从其他应用分享文本到 GRPlayer 自动解析，搜索历史可管理

### 播放

**更稳、更可控的后台播放**，队列、音质、变速与均衡器都由你决定

- 基于 Media3 的通知栏控制，支持队列、随机、循环与定时关闭
- 64K / 132K / 192K 三档音质，可设定兜底策略
- 软件音量、变速变调、15 段图形均衡器

### 合集与分 P

**更完整的收听链路**，视频、合集与分 P 都能当歌单来听

- 多 P 视频与合集以列表呈现，分页加载，可一键拉取全部
- 分 P 元数据本地缓存，进入列表时自动定位当前播放分 P

### 收藏、缓存与导出

**更自主的音乐库**，收藏、离线与导出都不离开本地

- 本地收藏夹支持多文件夹、拖拽排序，JSON 歌单可导入导出
- 音频离线缓存，可导出到 /Music/GRPlayer/（每日 20 个，间隔 60 秒）

### 歌词

**更细腻的歌词体验**，逐字高亮、翻译合并与单曲时间轴校准一个不少

- 解析 LRC 与 YRC 逐字歌词，自动合并翻译，实时高亮与点击跳转
- 可为单曲单独校准时间轴偏移，支持导出 LRC
- 桌面歌词提供多种配色，含基于封面的渐变与「优雅的发光」效果

### 视觉

**更统一的视觉语言**，封面取色贯穿播放页、歌词页、播放条与悬浮窗

- Material 3，支持跟随系统 / 浅色 / 深色及多套主题配色
- SkyhueEngine 从封面取色，实时 FFT 频谱（柱式 / 环式 / 块式）
- 悬浮播放条可拖拽，其余页面使用随机风景图背景并按主题应用遮罩

## 技术栈

| 类别 | 方案 |
| --- | --- |
| 语言 | Java |
| UI | AndroidX、Material Components、Material 3、RecyclerView、ConstraintLayout、TabLayout |
| 播放 | AndroidX Media3（ExoPlayer / MediaSessionService / OkHttp DataSource / SimpleCache） |
| 音频处理 | BaseAudioProcessor、SonicAudioProcessor、FFT、DynamicsProcessing、AudioTrack PlaybackParams |
| 网络 | OkHttp、B 站 API Client、WBI 签名与密钥缓存、网易云歌词接口、GitHub Releases |
| 图片 | 自定义 ImageLoader + LruCache + 磁盘缓存、随机风景图加载器 |
| 存储 | SharedPreferences、内部缓存目录、SAF 文件选择器 |
| 异步 | ExecutorService、Handler、HandlerThread、Choreographer |
| 歌词 | 自定义 LrcParser（LRC / YRC / 翻译合并 / 单曲偏移持久化） |
| Markdown | Markwon |
| 构建 | Gradle、AGP 8.0.0 |

## 项目结构

    app/src/main/java/com/gascy/grplayer/
    ├── MainActivity.java
    ├── SearchActivity.java / SearchDetailActivity.java
    ├── SeasonListActivity.java / BiliRemoteListActivity.java
    ├── FolderDetailActivity.java
    ├── PlayerActivity.java / LyricActivity.java
    ├── Settings*Activity.java（外观 / 播放 / 悬浮 / 歌词 / 网络 / 平台 / 频谱）
    ├── HistoryActivity / EqualizerActivity / DonationActivity
    ├── AnnouncementActivity / ShareReceiverActivity
    ├── adapter/   列表适配器
    ├── data/      收藏库、缓存、导出、歌词缓存、偏移、历史、均衡器、设置
    ├── model/     数据模型
    ├── net/       B 站 API、WBI、链接识别解析、网易云歌词直连、GitHub 更新
    ├── playback/  PlayerManager、PlaybackService、频谱音频处理器
    ├── ui/        MiniPlayer、悬浮播放条、桌面歌词、流光背景、频谱 / 发光 View
    └── util/      歌词解析、取色、歌词匹配、JSON 歌单、导出弹窗等

## 构建与运行

1. 使用 Android Studio 打开项目，等待 Gradle 同步完成
2. 连接设备或启动模拟器，运行应用
3. 首次启动按需授予通知、存储 / 所有文件访问、悬浮窗等权限
4. 均衡器功能需要 Android 9 及以上
5. 频谱需在播放页将封面大图形状切换为圆形后开启

## 配置说明

- B 站 API 基地址位于 BiliApiClient.BASE；网易云歌词 / 搜索直连位于 NeteaseDirectLyricClient
- 「伪装请求 IP」默认关闭，可降低按 IP 限流影响，请遵守相关服务条款谨慎开启
- B 站分区限制、音质选择与兜底策略位于「设置 → 平台管理」
- 软件音量独立于系统音量，位于「设置 → 播放设置 → 音量」
- 播放速度 0.40x ~ 1.60x，位于播放页右上角菜单「倍速」
- 频谱样式与颜色位于「设置 → 频谱设置」；底部播放条背景与随机风景图位于「设置 → 界面设置」
- 歌词字号、对齐、翻译模式位于「设置 → 歌词设置」
- 分 P 元数据缓存 30 天 TTL，App 启动时异步清理过期缓存

## 隐私与数据

- 收藏夹、设置、缓存、搜索历史、歌词缓存、封面缓存、单曲偏移等数据默认保存在本地
- 本项目不含用户画像、广告或主动上传个人数据的逻辑
- 网络请求仅发送至：B 站公开 API、网易云歌词 / 搜索接口、GitHub Releases；开启随机风景图时请求 imgapi.cn
- 自动检查更新仅请求 GitHub Releases，不上传本地数据；Markdown / 图片渲染均在本地完成

## 版本历史

详见 [Releases](https://github.com/Gascy37/grplayer-app/releases)。

## 致谢

感谢以下开源项目与生态：

- AndroidX
- Material Components for Android
- OkHttp
- AndroidX Media3
- Markwon
- AndroidIDE

以及所有为 Android 开源社区做出贡献的开发者。

同时也感谢 [BBPlayer](https://github.com/bbplayer-app/BBPlayer) 带来的设计灵感与 B 站接口调用方式参考。

## Star History

<a href="https://www.star-history.com/?repos=Gascy37%2Fgrplayer-app&type=date&legend=bottom-right">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=Gascy37/grplayer-app&type=date&theme=dark&legend=bottom-right" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=Gascy37/grplayer-app&type=date&legend=bottom-right" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=Gascy37/grplayer-app&type=date&legend=bottom-right" />
 </picture>
</a>

## 捐赠

谢谢捐赠，我可以喝可乐啦 😋

<p align="center">
  <img src="./images/donation.png" alt="捐赠二维码" width="240" />
</p>

## 免责声明

GRPlayer 是第三方开源项目，与哔哩哔哩（Bilibili）、网易云音乐及文中提到的其他平台没有任何关联，亦未获其授权或认可。

本项目本身不提供、不托管任何音视频内容，所有音频均来自 Bilibili，相关版权归原作者所有。网易云接口仅用于歌词匹配与搜索，不作为播放源。

「伪装请求 IP」等网络相关能力默认关闭，开启后请自行遵守相关服务条款与法律法规，因不当使用产生的后果由使用者自行承担。

## 开源许可

本项目采用 [MIT 许可](./LICENSE)。
