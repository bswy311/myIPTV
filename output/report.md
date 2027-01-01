# IPTV 直播源检测报告

- 运行时间：2027-01-01T07:06:37+00:00 → 2027-01-01T07:13:21+00:00（404.3 秒）
- 解析到流：**12885** 条
- 筛选后：4825 条，去重后：3256 条
- 实际探测：3227 条（拉黑跳过 696 条）
- 可用：**796** 条（24.7%），失效：1735 条
- 频道数：130，发布：130 个频道 / 266 条线路

## 流类型分布

- `hls`：777
- `mp4`：15
- `flv`：3
- `ts`：1

## 带宽实测概览

- 平均下载速度：**16.7 Mbps**（最低 3.0，最高 88.9）
- 平均视频码率：**2.0 Mbps**
- 带宽余量 ≥2x（基本不会卡）：**250/257** 条（占 97%）

> 余量 = 实测速度 ÷ 视频码率。余量 <1 必定卡；1~2 勉强；>2 流畅。

## 分组统计

| 分组 | 可用线路 | 频道数 |
|---|---|---|
| 央视 | 313 | 40 |
| 卫视 | 389 | 36 |
| 吉林 | 2 | 2 |
| 长春 | 1 | 1 |
| 港澳台 | 65 | 31 |
| 国际新闻 | 21 | 15 |
| 其他 | 5 | 5 |

## 采集源

| 源 | 条数 | 状态 |
|---|---|---|
| local-extra | 1 | 正常 |
| bestfan-cctv | 0 | 失败：HTTPStatusError: Client error '429 TOO MANY REQUESTS' for url 'https://ghproxy.net/https://raw.githubusercontent.com/best-fan/iptv-sources/main/cn_cctv.m3u8'
For more information check: https://develo |
| bestfan-province | 254 | 正常 |
| bestfan-all | 405 | 正常 |
| bestfan-all-direct | 405 | 正常 |
| vbskycn-ipv4 | 296 | 正常 |
| vbskycn-ipv4-gh | 296 | 正常 |
| chinaiptv-cntv | 405 | 正常 |
| iptv-org-sports | 462 | 正常 |
| iptv-org-cn | 167 | 正常 |
| iptv-org-hk | 26 | 正常 |
| iptv-org-tw | 37 | 正常 |
| iptv-org-zho | 253 | 正常 |
| iptv-org-news | 1074 | 正常 |
| suxuang-iptv | 1226 | 正常 |
| suxuang-iptv-gh | 0 | 失败：HTTPStatusError: Client error '429 TOO MANY REQUESTS' for url 'https://ghproxy.net/https://raw.githubusercontent.com/suxuang/myIPTV/main/ipv4.m3u'
For more information check: https://developer.mozilla |
| gh:iptv-web-player | 184 | 正常 |
| gh:iptv-curated | 45 | 正常 |
| gh:Xixi-iptv | 249 | 正常 |
| gh:Xixi-iptv | 249 | 正常 |
| gh:iptv-bridge | 680 | 正常 |
| gh:iptv-api | 319 | 正常 |
| gh:iptv-api | 264 | 正常 |
| gh:iptv | 342 | 正常 |
| gh:iptv | 221 | 正常 |
| gh:Xixi-iptv | 20 | 正常 |
| gh:iptv | 286 | 正常 |
| gh:iptv | 286 | 正常 |
| gh:m3u-autoupdate | 2748 | 正常 |
| gh:m3u-autoupdate | 5 | 正常 |
| gh:iptv | 1395 | 正常 |
| gh:IPTV-M3U-TOOL | 78 | 正常 |
| gh:iptv | 72 | 正常 |
| gh:iptv-m3u-bot | 135 | 正常 |

## 带宽实测（决定会不会卡）

| 频道 | 分辨率 | 音轨 | 码率 | 实测速度 | 余量 | 稳定性 | 评分 |
|---|---|---|---|---|---|---|---|
| 翡翠台 | 1920x1080 | mp2 144k | 8.0M | 60.2M | 7.5x | 100% | 2378 |
| NHK World Japan | 1920x1080 | - | 7.0M | 60.5M | 8.6x | 100% | 2336 |
| 无线新闻 | 1920x1080 | aac 258k | 5.0M | 55.8M | 11.2x | 100% | 2319 |
| 凤凰香港 | 1920x1080 | aac 54k | 5.0M | 54.2M | 10.8x | 100% | 2319 |
| 华丽翡翠台 | 1920x1080 | aac | 5.0M | 42.1M | 8.4x | 100% | 2319 |
| 凤凰香港 | 1920x1080 | aac 54k | 5.0M | 52.4M | 10.5x | 100% | 2319 |
| 凤凰资讯 | 1920x1080 | aac | 5.0M | 58.6M | 11.7x | 100% | 2318 |
| 无线新闻台 | 1920x1080 | aac 258k | 5.0M | 49.9M | 10.0x | 100% | 2318 |
| 凤凰香港台 | 1920x1080 | aac 54k | 5.0M | 53.3M | 10.7x | 100% | 2318 |
| 翡翠台北美版 | 1920x1080 | aac 108k | 5.0M | 40.7M | 8.1x | 100% | 2318 |
| 凤凰卫视台 | 1920x1080 | aac | 5.0M | 55.2M | 11.0x | 100% | 2317 |
| 凤凰资讯台 | 1920x1080 | aac | 5.0M | 57.2M | 11.4x | 100% | 2317 |
| 凤凰中文 | 1920x1080 | aac | 5.0M | 52.5M | 10.5x | 100% | 2317 |
| 明珠台 | 1920x1080 | - | 5.0M | 50.4M | 10.1x | 100% | 2317 |
| 翡翠台 | 1920x1080 | - | 5.0M | 62.1M | 12.4x | 100% | 2317 |
| 明珠台 | 1920x1080 | - | 5.0M | 50.6M | 10.1x | 100% | 2317 |
| 翡翠台 | 1920x1080 | - | 5.0M | 53.8M | 10.8x | 100% | 2317 |
| TVB翡翠台 | 1920x1080 | - | 5.0M | 53.6M | 10.7x | 100% | 2316 |
| NBC News NOW | 1920x1080 | aac | 5.3M | 57.7M | 11.0x | 100% | 2314 |
| ViuTV | 1920x1080 | - | 4.6M | 53.2M | 11.6x | 100% | 2310 |
| ViuTV | 1920x1080 | - | 4.6M | 54.9M | 11.9x | 100% | 2310 |
| ViuTV | 1920x1080 | - | 4.6M | 52.9M | 11.5x | 100% | 2309 |
| CNN International | 1920x1080 | aac | 8.9M | 46.6M | 5.2x | 100% | 2307 |
| Reuters TV | 1920x1080 | aac | 4.7M | 31.0M | 6.6x | 100% | 2305 |
| TVB Plus | 1920x1080 | aac 43k | 4.3M | 53.4M | 12.5x | 100% | 2304 |
| 明珠台 | 1920x1080 | aac 720k | 4.3M | 53.1M | 12.5x | 100% | 2304 |
| 翡翠台 | 1920x1080 | aac 128k | 4.3M | 56.7M | 13.3x | 100% | 2304 |
| 明珠台 | 1920x1080 | aac 440k | 4.3M | 56.0M | 13.2x | 100% | 2303 |
| 明珠台 | 1920x1080 | aac 440k | 4.3M | 57.8M | 13.6x | 100% | 2302 |
| TVB Plus | 1920x1080 | aac 43k | 4.3M | 55.5M | 13.0x | 100% | 2301 |

> 音轨码率低于音轨阈值会标 ⚠ 并被降权：这种源视频很好但声音是噪音。

> 由 iptv-pipeline 自动生成 2027-01-01T07:13:21+00:00
