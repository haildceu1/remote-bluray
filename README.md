# 远程 Blu-ray ISO / STRM 提取工具

工具流程：

```text
.strm 或 HTTP(S) ISO URL -> HTTP Range -> UDF 2.50 -> BDMV -> ffprobe/ffmpeg
```

不会先下载完整 ISO；目录、播放列表和实际提取都按需读取远程 Range。当前测试原盘约 25.25 GiB。

工具同时支持标准的 `/BDMV` 根目录和常见的发布文件夹嵌套布局，例如
`/Release Name/BDMV`。检测到后一种布局时，命令行仍使用虚拟的
`/BDMV/STREAM`、`/BDMV/PLAYLIST` 路径，不需要额外参数。

## 环境

使用 Python 自带的 `venv`，不依赖 Conda：

```powershell
C:\Python314\python.exe -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
```

## 安装

本目录已经是可构建的 Python 项目，安装后会提供 `remote-bluray` 命令。

在当前目录本地安装：

```powershell
python -m pip install .
remote-bluray --version
```

从 GitHub 直接安装（无需先克隆仓库，推荐 HTTPS）：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade "git+https://github.com/haildceu1/remote-bluray.git"
remote-bluray --help
```

如果目标电脑没有 Git，也可以直接安装 GitHub 的源码压缩包：

```powershell
python -m pip install --upgrade "https://github.com/haildceu1/remote-bluray/archive/refs/heads/main.zip"
remote-bluray --version
```

升级已安装版本时，使用同一条 `--upgrade` 命令即可；它会从 `main` 分支获取最新提交，
无需手动删除旧版本。GitHub 仓库公开时不需要 SSH 密钥或 GitHub 登录。

构建可分发文件：

```powershell
python -m pip install build
python -m build
```

构建结果会放在 `dist/`，另一台设备可以安装其中的 `.whl` 文件：

```powershell
python -m pip install remote_bluray-0.11.6-py3-none-any.whl
```

依赖和工具：

- Python 包：`requests`、`pycryptodome`
- `C:\ffmpeg\bin\ffprobe.exe`
- `C:\ffmpeg\bin\ffmpeg.exe`
- `C:\Software\VLC\vlc.exe` 可用于普通本地媒体播放，但远程原始 ISO 仍由本工具提供 UDF Range 层。

FFmpeg/ffprobe 不随 Python 包发布，需要在目标设备单独安装并加入 `PATH`。也可以用环境变量指定完整路径：

```powershell
$env:REMOTE_BLURAY_FFMPEG = "C:\tools\ffmpeg\bin\ffmpeg.exe"
$env:REMOTE_BLURAY_FFPROBE = "C:\tools\ffmpeg\bin\ffprobe.exe"
```

## 输入形式

所有命令的位置参数都同时支持：

1. `.strm` 文件路径；工具会读取文件中的第一行 HTTP(S) 地址。
2. `.strm` 中的 HTTP(S) ISO 地址本身。

例如：

```powershell
$isoUrl = (Get-Content -LiteralPath "D:\Cinema\strm\...\movie.strm" -Raw).Trim()
python -X utf8 remote_bluray.py list $isoUrl
```

## 远程读取速度与并发

远程 ISO 默认使用受控并发 Range 读取：`workers=2`、`prefetch=2`、`range-size=8M`。这会在保持请求量相对温和的同时，提前读取后续数据块。首次 Range 请求会自动重试，以应对 Emby/Alist 重定向到 CDN 时偶发的 TLS 握手超时。

对于 `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、回环地址等私有源地址，程序默认绕过 `HTTP_PROXY`、`HTTPS_PROXY` 和 `ALL_PROXY`。这是为了避免本地 Alist/115 网关及其重定向后的 CDN 被再次送入桌面代理；运行 `--verbose` 时会显示 `http-proxy=disabled`。公网域名仍按系统代理设置运行。需要强制使用代理时加 `--use-proxy`；需要明确直连时加 `--no-proxy`。

可以根据远程服务器的限速情况调整：

```powershell
python -X utf8 remote_bluray.py --no-proxy --workers 2 --prefetch 2 --range-size 8M list "D:\Cinema\strm\...\movie.strm"

python -X utf8 remote_bluray.py extract-video "D:\Cinema\strm\...\movie.strm" --playlist 00001.mpls -o "D:\output\movie.mkv" --no-proxy --workers 4 --prefetch 4 --range-size 16M
```

建议先使用 `2/2/8M`；确认服务端没有返回 `429`、`403` 或频繁断开后，再尝试 `4/4/16M`。程序对 `429` 和 `5xx` 响应使用指数退避；并发过高仍可能触发远程服务的限速。若日志中的 `speed` 低于预期，先用 `--verbose` 确认代理状态，再用 `--no-proxy` 做一次 A/B 测试；`0.406x` 这类速度通常表示 ffmpeg 在等待远程 Range 数据，不是编码器速度。

`--mode feat` 会排除主播放列表。对于少数带有“重复尾部”的异常 MPLS，程序会忽略被重复时长放大的列表，改用时长接近且文件更大的正常播放列表作为主片排除对象，避免把真正的主片误当成额外 feature。

## 查看播放列表

```powershell
python -X utf8 remote_bluray.py list "D:\Cinema\strm\...\movie.strm"
```

输出会列出：

- 有效 `.mpls` 播放列表数量；`.mpls.backup` 不计入数量。
- 每个列表的名称、时长、对应文件总大小和总码率。
- 每个列表引用的 M2TS 文件；重复引用的文件会显示引用次数。
- Video、Audio、Subtitles 紧凑分组，以及每条流的 codec 和语言；重复轨道会合并显示数量，纯音频列表或无字幕列表显示为 `-`。

格式示例：

```text
Playlists: 13 (excluding .mpls.backup)

[00002.MPLS]
  Length: 1:33:16.674  |  Size: 70,207,316,544 bytes  |  Bitrate: 100.36 Mbps
  M2TS: 00006.m2ts x100
  Video: MPEG-H HEVC Video
  Audio: DTS-HD Master Audio (English) x2, Dolby Digital Audio (French)
  Subtitles: Presentation Graphics (English), Presentation Graphics (Chinese) x2
```

例如测试原盘识别到 12 个有效播放列表，主片是 `00001.mpls`，而不是简单按文件名猜测。

## 提取主片编码信息

`info` 使用已有的 `main` 播放列表选择逻辑，生成标准 BDInfo 风格的报告，包含碟片信息、播放列表、视频、音频、字幕和 M2TS 文件明细。流信息标题后使用独立的 `---` 分隔行，适合直接放入 BBCode 的 `[code]` 区块：

`info` 默认使用 4M HTTP Range 分块，适合部分远程 CDN；可用 `--range-size`、`--workers` 和 `--prefetch` 按服务器情况调整。

```powershell
python -X utf8 remote_bluray.py info "D:\Cinema\strm\...\movie.strm"
```

默认 `--scan full` 会扫描主播放列表的完整时间线；远程原盘较大时可以使用 `--scan partial`。partial 默认读取前 100 秒，也可以用 `--scan-duration` 指定秒数或 `H:M:S`：

```powershell
python -X utf8 remote_bluray.py info "D:\Cinema\strm\...\movie.strm" --scan partial
```

例如只扫描前 5 分钟：

```powershell
python -X utf8 remote_bluray.py info "D:\Cinema\strm\...\movie.strm" --scan partial --scan-duration 00:05:00
```

也可以随机保存主片截图；下面的命令会在前 5 分钟内随机保存 5 张 JPG 到指定目录。`--seed` 是可选的，用于复现同一组随机时间点：

```powershell
python -X utf8 remote_bluray.py info "D:\Cinema\strm\...\movie.strm" --scan partial --scan-duration 00:05:00 --screenshots 5 --screenshot-dir "D:\output\screenshots" --screenshot-skip-start 00:02:00 --seed 1948
```

截图默认会自动烧录主播放列表中的第一条中文字幕（包括 PGS 位图字幕）；使用 `--screenshot-subtitle none` 可以关闭字幕烧录。报告会标记实际使用的字幕流。

截图默认跳过开头 60 秒，避免片头文字；可以用 `--screenshot-skip-start` 自定义跳过时长。指定的跳过时长必须小于截图扫描范围。

报告表格是按空格对齐的等宽纯文本，复制到非等宽字体或会折叠连续空格的编辑器后，短横线可能看起来错位；需要保留视觉对齐时，请粘贴到代码块或使用等宽字体查看。

不指定 `--scan partial` 时，截图时间范围覆盖完整主播放列表；不指定 `--screenshots` 时不会生成截图。

码率由扫描区间内各流的实际 packet 字节数计算。部分扫描适合先快速确认编码、语言和轨道布局，但码率只代表指定区间样本；如果某条字幕在指定区间没有出现 packet，其码率会显示为 `-`。报告中的主播放列表总大小、时长和总码率仍按完整播放列表计算。

### Emby 媒体信息 JSON

使用 `--format emby-json` 可将同一主播放列表输出为 Emby 风格的媒体信息 JSON，包含 `MediaSourceInfo`、`MediaStreams` 和 `.mpls` 章节标记。视频流会包含分辨率、帧率、色彩信息、HDR / Dolby Vision 信息（如果 ffprobe 能识别）；音频和字幕流会包含语言、标题、默认/强制/听障标记和扫描得到的码率。

```powershell
remote-bluray info "D:\Cinema\strm\...\movie.strm" --scan partial --format emby-json > "D:\output\movie-mediainfo.json"
```

JSON 本身只写入标准输出，扫描进度和截图路径写入标准错误，因此可安全地重定向为 `.json` 文件。此输出是 Emby 兼容的技术媒体信息，而非 Emby 服务端的完整数据库记录：播放能力、认证头等依赖服务端配置的字段不会伪造。

## 生成 BDShare 发布文稿

`bdshare` 会把 TMDB 资料、海报地址、`info` 碟片编码报告和随机截图组合成一份完整 BBCode 文稿。TMDB 数据通过本机的 `D:\Academic\tmdb_info.py` 获取；该脚本需要提供 `fetch_tmdb_data()`、`generate_bbcode()`，并返回 `poster_url`。可以使用 `--tmdb-api-key`，也可以设置 `TMDB_API_KEY` 环境变量。

运行前需要先把 `picx-images-hosting` 克隆到本机，并确保工作区干净；程序会把截图同步到该仓库的 `master` 和 `gh-pages` 两个分支，再使用 GitHub Pages 地址写入文稿：

```powershell
python -X utf8 remote_bluray.py bdshare "https://example.com/movie.iso" `
  --tmdb-id 8016 `
  --scan partial --scan-duration 00:05:00 `
  --screenshots 3 --screenshot-skip-start 00:01:00 `
  --picx-repo "D:\Repositories\picx-images-hosting" `
  --ed2k-link "ed2k://|file|movie.iso|123456789|ED2K_HASH|/" `
  --output "D:\output\bdshare-post.txt"
```

`bdshare` 默认只扫描前 300 秒、生成 3 张截图、跳过片头 60 秒，并自动烧录第一条中文字幕。`--scan full` 可改为完整扫描；`--screenshot-subtitle none` 可关闭字幕烧录。若只提供 `--ed2k-hash`，程序会根据远程 ISO 的文件名和大小生成 ED2K 链接；没有提供 ED2K 参数时会在文稿中保留 `[待补充 ED2K 链接]` 占位符。

ED2K 哈希不能由 URL、文件名或文件大小直接推导，必须读取完整文件内容。`--ed2k-auto` 会以 ED2K 标准分块并行读取整个远程 ISO，在内存中计算真实哈希，不会额外保存 ISO；程序会优先使用 PyCryptodome 的高速 MD4 实现，避免纯 Python 哈希成为瓶颈。默认使用 2 个小 Range 并发请求，`--ed2k-workers` 可调整并发数；若远端返回 403，应降低并发数。网络流量仍约等于完整 ISO 大小，建议在网络稳定且确实需要真实 ED2K 时使用：

```powershell
remote-bluray bdshare "https://example.com/movie.iso" --tmdb-id 241848 --ed2k-auto
```

## 按播放列表探测和提取

播放列表可以写完整文件名，也可以写数字编号：`00001.mpls` 和 `1` 等价。

探测指定播放列表：

```powershell
python -X utf8 remote_bluray.py probe "D:\Cinema\strm\...\movie.strm" --playlist 00001.mpls
```

完整复制播放列表时间线到 Matroska（视频、音频和字幕等关联流都保留）：

```powershell
python -X utf8 remote_bluray.py extract-video "D:\Cinema\strm\...\movie.strm" --playlist 00001.mpls -o "D:\output\movie.mkv"
```

按播放列表选择音轨并无损复制到 MKA：

```powershell
python -X utf8 remote_bluray.py extract-audio "D:\Cinema\strm\...\movie.strm" --playlist 00001.mpls --map 0:a:0 -o "D:\output\movie-audio.mka"
```

`--map 0:a:0` 是第一条音频，`0:a:1` 是第二条，以此类推。多片段播放列表会按 MPLS 顺序拼接，并使用每个播放项的入点/出点；多角度播放项当前取主角度。

一次提取多个播放列表：

```powershell
python -X utf8 remote_bluray.py extract-video "D:\Cinema\strm\...\movie.strm" --playlist 00001.mpls 00004.mpls 00011.mpls -o "D:\output\movie.mkv"

python -X utf8 remote_bluray.py extract-audio "D:\Cinema\strm\...\movie.strm" --playlist 00001.mpls 00004.mpls 00011.mpls --map 0:a:0 -o "D:\output\audio.mka"
```

多列表时 `-o` 会作为输出前缀或目录使用，例如上面的命令会生成 `movie-00001.mkv`、`movie-00004.mkv`、`movie-00011.mkv`。没有音频轨的列表会在 `extract-audio` 中跳过并提示，不会影响其它列表。

### 从远程 MKV 提取音轨

`extract-audio` 也接受 HTTP(S) `.mkv` 链接，以及内容为这种链接的 `.strm`。下面的命令把标记为 `fre` 的音轨原样封装成 MKA：

```powershell
remote-bluray extract-audio "https://example.com/episode.mkv" --map "0:a:m:language:fre" -o "episode.French.mka"
```

FFmpeg 会读取远程 MKV 里的交错数据，本地只保存提取的音频。播放列表选项和 ISO 的 Range 并发设置不适用于这种输入。

## 自动提取模式

`main` 模式按每个播放列表引用的 `.m2ts` 文件总大小选择最大的列表：

```powershell
python -X utf8 remote_bluray.py extract-video "D:\Cinema\strm\...\movie.strm" --mode main -o "D:\output\main.mkv"
```

`feat` 模式先排除上述 main 列表，再提取时长达到阈值的其它列表。阈值支持秒数或 `H:M:S(.ms)`：

```powershell
python -X utf8 remote_bluray.py extract-video "D:\Cinema\strm\...\movie.strm" --mode feat --min-duration 60 -o "D:\output\features"

python -X utf8 remote_bluray.py extract-audio "D:\Cinema\strm\...\movie.strm" --mode feat --min-duration 0:02:00 --map 0:a:0 -o "D:\output\feature-audio"
```

`feat` 可能产生多个文件，`-o` 建议指定目录；每个结果会以播放列表编号命名。视频模式会提取所有关联流，音频模式只提取指定音轨。

此外，`feat` 会自动排除时长超过 main 本身时长的播放列表。main 判定会对重复引用的同一个 `.m2ts` 只计一次，避免把原盘中的循环/混淆播放列表误判成主片。

`feat` 还会跳过周期性重复的菜单/引导播放列表：播放项序列至少重复 3 个周期且重复度达到 95% 时，会被识别为循环列表，不会因为循环后的总时长很长而误提取。

如果原盘为同一主片生成了多个内容完全相同的 MPLS（例如 `00000.MPLS` 与
`00555.MPLS`），`feat` 会按播放项及其 in/out 时间线识别并排除整组重复主片，
不会因为只排除其中一个编号而再次提取同一主片。时长与 main 一致的其它播放列表也会排除，避免把同片长列表归入 feature。

正式提取前可加 `--duration 1` 做 1 秒冒烟测试：

```powershell
python -X utf8 remote_bluray.py extract-video "D:\Cinema\strm\...\movie.strm" --playlist 00000.mpls --duration 1 -o "D:\output\smoke.mkv"
```

## 直接选择单个 M2TS

不使用播放列表时，仍可直接指定 `.m2ts`：

```powershell
python -X utf8 remote_bluray.py extract-audio "D:\Cinema\strm\...\movie.strm" --stream 00000.m2ts --map 0:a:0 -o "D:\output\audio.mka"
```

不指定 `--stream` 时默认选择最大的 M2TS。需要完整主片时建议优先使用 `--playlist`，因为播放列表才包含正确的入点、出点和片段顺序。

## 已验证

- 远程 HTTP `206 Partial Content`、115 CDN 重定向和 UDF 分区识别正常。
- 目标原盘列出 12 个有效 `.mpls` 播放列表，并解析出单片段及多片段列表。
- 播放列表模式的 `ffprobe`、音频无损复制和完整视频容器复制均已通过 1 秒冒烟测试。
- 多列表提取、main/feat 选择逻辑和无音频列表跳过逻辑已加入工具。
- `.strm` 路径和直接 ISO URL 两种输入均已通过提取测试。

## 文件

- `remote_bluray.py`：主工具。
- `udf_probe.py`：底层 UDF 诊断脚本。
- `remote_iso_test.py`：早期 `pycdlib` 兼容性测试，不是主流程。
