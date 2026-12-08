---
name: douyin-video-download
description: 从能正常播放的抖音网页版下载最高可用画质的 MP4，核对分辨率、时长和声音。适用于 yt-dlp 返回 403 或提示 Fresh cookies are needed 的情况。
---

# 下载抖音原画质视频

1. 用 Edge 浏览器扩展接口打开视频详情页。短链以跳转后的 `/video/<作品ID>` 为准。确认作者、标题和播放器显示的总时长。
2. 等视频开始播放，展开清晰度菜单，选择最高的明确档位。切换后等新画质加载，读取当前播放器的 `video.currentSrc`、`videoWidth`、`videoHeight`、`duration`。如果页面有多个 `<video>`，应以正在播放目标作品的播放器为准。浏览器显示的「智能」是自动选档。
3. `currentSrc` 是 CDN 的 HTTP(S) 地址时，保留完整查询参数，直接用 `curl.exe` 带抖音 Referer 下载。若返回 403，重新从仍能正常播放的页面获取当前地址。若 `currentSrc` 是 `blob:`，通过浏览器扩展的资源或网络检查查找目标播放器实际请求的媒体地址。优先保留可直接取得的无平台水印版本。
4. 下载到临时路径，验收后移入用户指定目录并命名。用 `ffprobe` 检查视频分辨率、文件时长和音轨。播放器可能按整秒显示，应优先比较 `video.duration`。需要确认实际有声时，用 `ffmpeg` 的 `volumedetect` 检查音量。

```powershell
curl.exe --fail --silent --show-error --location --referer 'https://www.douyin.com/' --output $tempVideo $mediaUrl
ffprobe -v error -show_entries 'format=duration:stream=codec_type,codec_name,width,height,channels' -of json $tempVideo
ffmpeg -nostdin -hide_banner -i $tempVideo -vn -af volumedetect -f null NUL
```

实测抖音网页上的 1080P 档可直接下载为 H.264 + AAC 的 MP4，文件无需转码。交付时注明实际取得的画质、时长和声音检验结果。若只抽查了水印，按抽查结果表述。
