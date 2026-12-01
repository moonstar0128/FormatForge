格式工坊 FormatForge
> **Windows 全能格式转换器**:网易云音乐 **NCM 转 MP3 / FLAC**、QQ音乐 **QMC / MFLAC / MGG 解锁**、酷我 KWM、虾米 XM、千千 TM、百度 BKC 一键转 MP3;**MP4 转 MP3** 提取音频、**视频转 GIF**、图片格式互转。
> 单文件 exe、免安装、**完全离线、不联网、不上传任何文件**。
<p>
  <img alt="platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4">
  <img alt="release" src="https://img.shields.io/badge/version-1.7.4-4F7DFF">
  <img alt="size" src="https://img.shields.io/badge/size-28%20MB-37D39B">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="price" src="https://img.shields.io/badge/price-免费-blueviolet">
</p>
---
目录
这是什么
界面预览
功能一:音乐平台加密格式解锁
功能二:音视频格式互转
功能三:视频转 GIF
功能四:图片格式转换
下载与使用
常见问题 FAQ
支持格式总表
技术实现
从源码构建
免责声明
许可证
---
这是什么
格式工坊(FormatForge) 是一个用 C# 写的 Windows 桌面小工具,把「格式转换」这件事一次做完:
🎵 音乐解锁:网易云 `.ncm`、QQ音乐 `.qmc/.mflac/.mgg`、酷我 `.kwm`、虾米 `.xm`、千千 `.tm`、百度 `.bkc*` → 直接出 MP3 / FLAC,网易云的歌名、歌手、专辑、封面自动写进标签
🎬 音视频互转:MP3/WAV/FLAC/AAC/M4A/OGG/OPUS/WMA/AMR/AC3/MP2/AIFF ⇄ MP4/MKV/MOV/WEBM/AVI/FLV/WMV/TS/M4V/MPG
🎞 MP4 转 MP3:只保留声音,视频自动丢弃
🖼 视频转 GIF:调色板优化,画质明显好于普通截帧
📦 批量:整个文件夹拖进去递归处理,4 线程并发,单个失败不影响其他
🔒 完全离线:不联网、不上传、不收集,断网也能用
和在线转换网站的区别:不用上传文件、没有大小限制、不用排队、不会留副本。
---
界面预览
媒体转换	音乐解锁
![媒体转换](docs/screenshots/page-convert.png)	![音乐解锁](docs/screenshots/page-ncm.png)

外观配色	关于 / 条款
![外观配色](docs/screenshots/page-theme.png)	![关于](docs/screenshots/page-about.png)
---
功能一:音乐平台加密格式解锁
把各平台下载的加密缓存文件,还原成通用音频格式。
平台	支持的扩展名	解锁后	说明
网易云音乐	`.ncm`	MP3 / FLAC	AES-128-ECB + keybox 流解密,自动写入歌名/歌手/专辑 + 嵌入封面
QQ音乐(旧版)	`.qmc0` `.qmc2` `.qmc3` `.qmcflac` `.qmcogg` `.tkm`	MP3 / OGG / FLAC / M4A	QMC 静态密码盒
QQ音乐(新版)	`.mflac` `.mflac0` `.mgg` `.mgg0` `.mgg1` `.mggl`	MP3 / OGG / FLAC	内嵌密钥:腾讯 TEA + Map/RC4 流密码
百度音乐	`.bkcmp3` `.bkcflac` `.bkcwav` `.bkcogg` `.bkcwma`	MP3 / FLAC / WAV	与 QMC 同源
酷我音乐	`.kwm`	MP3	头部密钥 + 32 字节掩码
虾米音乐	`.xm`	MP3 / FLAC / WAV / M4A	逐字节还原
千千音乐	`.tm0` `.tm2` `.tm3` `.tm6`	M4A	头部修复还原
> **不支持**:酷狗 `.kgm/.kgma/.kgg`(需要官方动态密钥表)、2023 年后部分新版 QQ 音乐密钥(依赖服务端数据)。
> 这两类程序会明确提示并说明原因,**不会假装成功**。
用法:切到「音乐解锁」页 → 拖入文件或文件夹 → 选输出格式(默认「自动」保留原格式)→ 开始。
---
功能二:音视频格式互转
方向	例子	说明
视频 → 音频	MP4 转 MP3、MKV 转 FLAC、MOV 转 WAV	只抽音轨,画面丢弃
音频 → 音频	MP3 转 WAV、FLAC 转 MP3、M4A 转 OGG	可调码率 / 采样率
视频 → 视频	MP4 转 MKV、AVI 转 MP4、MOV 转 WEBM	可调画质、分辨率、帧率
音频 → 视频容器	MP3 装进 MP4	生成带封面的音频视频
参数:码率(64~320 kbps)、视频画质(CRF 18/23/28)、分辨率(1080p/720p/480p/360p)、帧率(60/30/24/15)。
---
功能三:视频转 GIF
使用 `palettegen` + `paletteuse` 调色板优化,颜色过渡明显好于直接截帧
可设高度(720/480/360)与帧率(24/15/12/10)
自动循环播放(`-loop 0`)
---
功能四:图片格式转换
JPG / PNG / WEBP / BMP / TIFF / ICO 互转,支持限制长边尺寸、调整压缩质量。
---
下载与使用
到 Releases 下载最新的 `格式工坊.exe`(约 28 MB)
双击运行,无需安装(不需要 Python / .NET SDK / FFmpeg)
把文件或文件夹拖进窗口 → 选输出格式 → 点「开始转换」
首次运行会解压内置的转换引擎到 `%APPDATA%\FormatForge`,约 2~5 秒,之后秒开。
输出位置:默认输出到源文件旁边;也可指定目录。同名文件默认自动改名(`歌名 (2).mp3`),不会覆盖。
---
常见问题 FAQ
<details>
<summary><b>为什么转换全部失败?</b></summary>
程序内建诊断:打开「关于 / 条款 → 检查转换引擎」,会逐项检查运行环境并给出结论,点「复制报告」可发给作者。
最常见三种原因:杀软拦截了解压出来的 `ffmpeg.exe`、输出目录不可写、源文件本身没有音轨。
</details>
<details>
<summary><b>转出来的文件没有声音 / 提示"没有音轨"?</b></summary>
源视频本身就没有音频(录屏、无声素材很常见)。转音频需要音轨,换成有声音的文件,或改转 MP4/GIF。
</details>
<details>
<summary><b>提示"输出目录不可写"?</b></summary>
输出位置是只读目录。程序会自动提示改用可写目录,点「是」即可;也可手动点「浏览」换位置。
</details>
<details>
<summary><b>杀毒软件报毒 / 引擎被杀掉?</b></summary>
单文件 exe 内嵌了 79 MB 的 FFmpeg,运行时解压,部分杀软会误判。
把软件目录加入白名单后重启,程序会自动重新解压;也可以手动放一个 `ffmpeg.exe` 到软件同目录。
</details>
<details>
<summary><b>支持酷狗 KGM 吗?</b></summary>
不支持。KGM 需要官方动态密钥表,无法离线处理。程序会明确报错说明,不会假装成功。
</details>
<details>
<summary><b>会不会上传我的文件?</b></summary>
不会。软件不联网,没有网络请求代码,断网可用。可以在防火墙里直接禁止它联网验证。
</details>
<details>
<summary><b>支持哪些系统?</b></summary>
Windows 10 / 11(x64)。基于 .NET Framework 4.x,系统自带,无需额外安装。
</details>
---
支持格式总表
类型	输出格式
音频(12)	MP3 · WAV · FLAC · AAC · M4A · OGG · OPUS · WMA · AMR · AC3 · MP2 · AIFF
视频(11)	MP4 · MKV · MOV · WEBM · AVI · FLV · WMV · TS · M4V · MPG · GIF
图片(6)	JPG · PNG · WEBP · BMP · TIFF · ICO
加密音频(26 种扩展名)	NCM · QMC · MFLAC · MGG · BKC · KWM · XM · TM 系列
输入侧还能直接读 APE、RMVB、M2TS、3GP、ASF、HEIC、AVIF 等(取决于内嵌 FFmpeg 解码能力)。
---
技术实现
界面:C# 5 + WinForms,全自绘暗色主题(8 套配色),无第三方 UI 库
转码:FFmpeg 6.1(gzip 压缩后内嵌进 exe,首次运行解压复用)
解密:纯 C# 实现 —— AES-128-ECB、腾讯 TEA-CBC、QMC Map/RC4 流密码、KWM/XM/TM 逐字节还原
打包:`csc.exe` 直接编译成单文件 exe,不落地 DLL,不依赖运行时安装
自检:内置 84 项自动化断言(格式矩阵 47 项 + 五轮 QA 37 项),覆盖转换、解密、批量、UI 状态机
> 详细原理、目录结构、构建脚本见 [docs/开发说明.md](docs/开发说明.md)。
---
从源码构建
只需要 Windows 自带的 .NET Framework 4.x,不需要装 SDK:
```powershell
git clone https://github.com/<your-name>/FormatForge.git
cd FormatForge
powershell -ExecutionPolicy Bypass -File build\build.ps1
```
产物:`dist\格式工坊.exe`。
> 仓库不含 `res\ffmpeg.gz`(29 MB)与编译产物,请自行放置 FFmpeg 静态包后构建。
自检:
```powershell
dist\格式工坊.exe --selftest <临时目录> --log <日志路径>
dist\格式工坊.exe --qa 1        # 五轮 QA,1~5
```
---
免责声明
> 本软件**免费提供**,无试用期、无需激活、无功能限制。软件内的收款码为**自愿打赏**通道,打赏属于赠与,不构成购买。
>
> 本软件仅提供**格式转换技术功能**,不提供、不分发任何音频、视频、图片或其他作品,也不内置任何受版权保护的内容。所有文件只在本机读写,不上传、不收集。
>
> 使用者应确保对转换的文件**拥有合法权利**(自有、已获授权或法律允许),并自行承担因使用本软件产生的一切后果。因使用本软件导致的任何侵权、违法、纠纷、损失或第三方索赔,**均由使用者本人承担,与作者无关**。
>
> 解锁后的文件请仅用于**个人设备播放**,不得传播、售卖或二次分发。软件按「现状」提供,不附带任何明示或默示担保。
>
> 完整条款见程序内「关于 / 条款」页或 [dist/免责声明.txt](dist/免责声明.txt)。
---
许可证
本仓库源代码:MIT
内嵌 FFmpeg:LGPL / GPL(版权归 FFmpeg 项目及其贡献者,本程序以独立进程调用,未修改其源码)
---
<sub>相关关键词:格式转换器 · ncm转mp3 · ncm解密 · 网易云音乐ncm · QQ音乐mflac解密 · qmc转mp3 · 酷我kwm · 虾米xm · 千千tm · 百度bkc · mp4转mp3 · 视频转音频 · 视频转gif · 音频转换 · 批量转换 · ffmpeg gui · windows格式转换 · 免费格式转换软件 · ncm to mp3 · music unlocker · audio converter</sub>
