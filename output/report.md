# IPTV 直播源检测报告

- 运行时间：2026-12-31T06:38:47+00:00 → 2026-12-31T06:48:14+00:00（567.7 秒）
- 解析到流：**14435** 条
- 筛选后：5779 条，去重后：3915 条
- 实际探测：3886 条（拉黑跳过 1902 条）
- 可用：**871** 条（22.4%），失效：1113 条
- 频道数：130，发布：130 个频道 / 265 条线路

## 流类型分布

- `hls`：853
- `mp4`：15
- `flv`：2
- `ts`：1

## 带宽实测概览

- 平均下载速度：**21.0 Mbps**（最低 3.0，最高 606.8）
- 平均视频码率：**2.0 Mbps**
- 带宽余量 ≥2x（基本不会卡）：**241/245** 条（占 98%）

> 余量 = 实测速度 ÷ 视频码率。余量 <1 必定卡；1~2 勉强；>2 流畅。

## 分组统计

| 分组 | 可用线路 | 频道数 |
|---|---|---|
| 央视 | 329 | 38 |
| 卫视 | 448 | 36 |
| 长春 | 1 | 1 |
| 港澳台 | 64 | 33 |
| 国际新闻 | 21 | 14 |
| 其他 | 8 | 8 |

## 采集源

| 源 | 条数 | 状态 |
|---|---|---|
| local-extra | 1 | 正常 |
| bestfan-cctv | 142 | 正常 |
| bestfan-province | 254 | 正常 |
| bestfan-all | 0 | 失败：HTTPStatusError: Client error '429 TOO MANY REQUESTS' for url 'https://ghproxy.net/https://raw.githubusercontent.com/best-fan/iptv-sources/main/cn_all.m3u8'
For more information check: https://develop |
| bestfan-all-direct | 405 | 正常 |
| vbskycn-ipv4 | 310 | 正常 |
| vbskycn-ipv4-gh | 310 | 正常 |
| chinaiptv-cntv | 0 | 失败：HTTPStatusError: Client error '429 TOO MANY REQUESTS' for url 'https://ghproxy.net/https://raw.githubusercontent.com/hujingguang/ChinaIPTV/main/cnTV1_ALL.m3u8'
For more information check: https://deve |
| iptv-org-sports | 467 | 正常 |
| iptv-org-cn | 167 | 正常 |
| iptv-org-hk | 26 | 正常 |
| iptv-org-tw | 37 | 正常 |
| iptv-org-zho | 253 | 正常 |
| iptv-org-news | 1073 | 正常 |
| suxuang-iptv | 1226 | 正常 |
| suxuang-iptv-gh | 1226 | 正常 |
| gh:iptv-web-player | 184 | 正常 |
| gh:iptv-curated | 45 | 正常 |
| gh:Xixi-iptv | 261 | 正常 |
| gh:Xixi-iptv | 261 | 正常 |
| gh:iptv-bridge | 679 | 正常 |
| gh:iptv-api | 320 | 正常 |
| gh:iptv-api | 262 | 正常 |
| gh:iptv | 342 | 正常 |
| gh:iptv | 221 | 正常 |
| gh:Xixi-iptv | 20 | 正常 |
| gh:iptv | 341 | 正常 |
| gh:iptv | 341 | 正常 |
| gh:m3u-autoupdate | 2748 | 正常 |
| gh:m3u-autoupdate | 5 | 正常 |
| gh:iptv | 2248 | 正常 |
| gh:IPTV-M3U-TOOL | 67 | 正常 |
| gh:iptv | 72 | 正常 |
| gh:iptv-m3u-bot | 121 | 正常 |

## 带宽实测（决定会不会卡）

| 频道 | 分辨率 | 音轨 | 码率 | 实测速度 | 余量 | 稳定性 | 评分 |
|---|---|---|---|---|---|---|---|
| 翡翠台 | 3840x2160 | aac 88k | 15.3M | 203.7M | 13.3x | 100% | 2419 |
| 翡翠台 | 1920x1080 | mp2 287k | 8.0M | 249.5M | 31.2x | 100% | 2380 |
| 翡翠台 | 1920x1080 | mp2 287k | 8.0M | 141.9M | 17.7x | 100% | 2379 |
| CNA | 1920x1080 | aac | 8.0M | 392.1M | 49.0x | 100% | 2375 |
| NHK World Japan | 1920x1080 | - | 7.0M | 606.8M | 86.7x | 100% | 2358 |
| CNN International | 1920x1080 | aac | 8.9M | 459.1M | 51.5x | 100% | 2354 |
| CGTN 英语 | 1920x1080 | aac | 5.9M | 249.8M | 42.6x | 100% | 2333 |
| NBC News Now | 1920x1080 | aac | 5.3M | 326.2M | 62.1x | 100% | 2323 |
| 无线新闻 | 1920x1080 | aac | 5.0M | 46.5M | 9.3x | 100% | 2319 |
| 明珠台 | 1920x1080 | - | 5.0M | 93.7M | 18.7x | 100% | 2319 |
| 凤凰中文 | 1920x1080 | aac | 5.0M | 34.1M | 6.8x | 100% | 2319 |
| 凤凰香港 | 1920x1080 | aac 54k | 5.0M | 94.1M | 18.8x | 100% | 2319 |
| 华丽翡翠台 | 1920x1080 | aac | 5.0M | 180.2M | 36.0x | 100% | 2319 |
| 凤凰香港台 | 1920x1080 | aac 54k | 5.0M | 105.9M | 21.2x | 100% | 2319 |
| 无线新闻台 | 1920x1080 | aac | 5.0M | 90.1M | 18.0x | 100% | 2319 |
| 凤凰香港 | 1920x1080 | aac 54k | 5.0M | 67.1M | 13.4x | 100% | 2318 |
| 凤凰资讯 | 1920x1080 | aac | 5.0M | 132.2M | 26.4x | 100% | 2318 |
| TVB翡翠台 | 1920x1080 | - | 5.0M | 75.4M | 15.1x | 100% | 2318 |
| 翡翠台北美版 | 1920x1080 | aac 219k | 5.0M | 137.6M | 27.5x | 100% | 2318 |
| 凤凰卫视台 | 1920x1080 | aac | 5.0M | 282.3M | 56.5x | 100% | 2318 |
| 凤凰资讯台 | 1920x1080 | aac | 5.0M | 121.6M | 24.3x | 100% | 2318 |
| 翡翠台 | 1920x1080 | - | 5.0M | 36.0M | 7.2x | 100% | 2317 |
| NBC News Now | 1920x1080 | aac | 5.3M | 69.4M | 13.2x | 100% | 2316 |
| 翡翠台 | 1920x1080 | - | 5.0M | 30.5M | 6.1x | 100% | 2316 |
| ViuTV | 1920x1080 | - | 4.6M | 60.0M | 13.1x | 100% | 2312 |
| Reuters TV | 1920x1080 | aac | 4.7M | 164.5M | 34.9x | 100% | 2311 |
| ViuTV | 1920x1080 | - | 4.6M | 28.1M | 6.1x | 100% | 2311 |
| ViuTV | 1920x1080 | - | 4.6M | 65.4M | 14.2x | 100% | 2310 |
| 明珠台 | 1920x1080 | aac 208k | 4.3M | 129.6M | 30.4x | 100% | 2304 |
| 翡翠台 | 1920x1080 | aac 293k | 4.3M | 119.7M | 28.1x | 100% | 2304 |

> 音轨码率低于音轨阈值会标 ⚠ 并被降权：这种源视频很好但声音是噪音。

> 由 iptv-pipeline 自动生成 2026-12-31T06:48:14+00:00
