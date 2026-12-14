# CLI 手册

CLI 与桌面端共用同一套下载内核，适合脚本化、批量、服务器环境。

## 安装

- Release 页下载对应平台压缩包，解压后把 `blitzdl` 加入 `PATH`（平台对照见 [安装](安装)）。
- 或从源码构建：`cargo build --release -p blitzdl-cli`。

## 基本语法

```bash
blitzdl [选项] <URL>
```

## 示例

```bash
# 基本下载（默认 8 线程，保存到当前目录）
blitzdl https://example.com/file.zip

# HLS 视频：m3u8 → mp4（有 ffmpeg 自动转封装；没有则保留可播放的 .ts）
blitzdl -o video.mp4 https://example.com/stream/master.m3u8

# 直接粘视频页链接：嗅探页面内媒体，嗅探不到时兜底调用托管的 yt-dlp
blitzdl https://www.some-video-site.com/watch/12345

# 指定输出文件或目录
blitzdl -o output.zip https://example.com/file.zip

# 16 个并发连接
blitzdl -t 16 https://example.com/big.iso

# 分段视图（分段条 + 每线程一行）
blitzdl -S -t 16 https://example.com/big.iso

# 整个运行限速 2 MB/s
blitzdl -L 2MB https://example.com/big.iso

# 下载后校验
blitzdl -c sha256:0f5e1a... https://example.com/file.zip

# 从列表文件批量下载（每行一个 URL，'#' 开头为注释）
blitzdl -b links.txt -o downloads/

# 恢复中断的任务（也可以直接重跑同一条命令，会自动续传）
blitzdl -r file.zip.blitzdl.json

# 换一个镜像地址续传
blitzdl -r file.zip.blitzdl.json --relink-url https://mirror.example.com/file.zip

# 走代理
blitzdl -x http://127.0.0.1:7897 https://example.com/file.zip

# 附加请求头
blitzdl -H "Authorization: Bearer xxx" https://example.com/file.zip

# 保留服务器返回的修改时间
blitzdl --keep-mtime https://example.com/file.zip

# 只要结果行，不要进度条（适合写进脚本/日志）
blitzdl -q https://example.com/file.zip
```

## 参数表

| 参数 | 说明 |
| --- | --- |
| `-o, --output <PATH>` | 输出文件（单 URL）或目录 |
| `-t, --threads <NUM>` | 并发连接数，默认 8 |
| `-L, --limit <SPEED>` | 整个运行的限速，如 `2MB` / `1.5MiB` / `512KB` |
| `-c, --checksum <SPEC>` | 校验：`sha256:<hex>` / `md5:<hex>` / `sha1:<hex>` |
| `-x, --proxy <URL>` | `http://` / `https://` / `socks5://` 代理 |
| `-H, --header <H>` | 附加请求头 `Name: value`，可重复 |
| `-b, --batch <FILE>` | 从文件读取 URL 列表 |
| `-r, --resume <META>` | 从 `.blitzdl.json` 边车恢复任务 |
| `--relink-url <URL>` | 配合 `--resume`：换一个镜像地址继续 |
| `--keep-mtime` | 完成后把文件修改时间设为服务器 `Last-Modified` |
| `-S, --segments` | 分段视图（分段条 + 每线程明细） |
| `--no-resume` | 强制全新下载，忽略已有进度 |
| `--no-ytdlp` | 禁用视频页的 yt-dlp 兜底解析 |
| `--ipv6` | 优先 IPv6（默认优先 IPv4） |
| `--any-ip` | 使用系统解析顺序（happy-eyeballs） |
| `-q, --quiet` | 不显示进度条，只输出结果行 |
| `-A, --user-agent <UA>` | 自定义 User-Agent |
| `--timeout <SECS>` | 请求超时，默认 60 秒 |
| `-V, --version` | 输出版本 |
| `-h, --help` | 输出帮助 |

## 中断与续传

- 任意时刻按一次 **Ctrl+C**：保存进度后退出，可恢复；再按一次强制退出。
- 进度写在下载文件旁边的 `.blitzdl.json` 边车里。恢复有两种方式：
  - 直接重跑**同一条命令**（自动识别并续传）；
  - 或 `-r <边车路径>` 显式恢复。
- 远端文件若已变更（`If-Range` 校验失败），会整体重下而不是拼接旧数据。

## 批量下载

`-b` 指定的文件每行一个 URL，`#` 开头为注释行：

```text
# 示例列表
https://example.com/a.zip
https://example.com/b.zip
```

配合 `-o <目录>` 指定保存位置；线程数、限速、代理等参数对所有条目生效。

## 退出后的产物

- 成功：目标文件（可选校验通过）、边车文件被清理。
- 中断：目标文件 + 边车文件，可续传。
- 失败：明确错误信息；边车保留，便于重试或换源。

## 与桌面端的关系

- 两者共用 `blitzdl-core`，下载行为、边车格式、校验算法一致。
- 桌面端任务快照（`tasks.json`）由桌面端维护，CLI 不读写它；CLI 只依赖边车。
- 需要图形界面、浏览器接管、自动更新时用桌面端；需要脚本化时用 CLI。
