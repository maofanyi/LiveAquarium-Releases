[简体中文](README.md) | [English](README.en-US.md)

<div align="center">
  <img src="assets/app-icon.png" width="96" alt="直播水族馆图标">
  <h1>直播水族馆</h1>
  <p><strong>在一个窗口里看六个平台的直播</strong></p>
  <p>Windows 10 / 11 · 竖屏拼组最多同看 20 路 · 最多同时录制 4 路</p>
  <p>
    <a href="https://github.com/maofanyi/LiveAquarium-Releases/releases/latest"><strong>下载最新版</strong></a>
    · <a href="https://maofanyi.github.io/LiveAquarium-Releases/">图解使用说明</a>
    · <a href="#交流与支持">交流与反馈</a>
  </p>
</div>

直播水族馆支持**斗鱼、哔哩哔哩、抖音、虎牙、Twitch 和 YouTube**。看比赛时，可以放大主直播间，把选手视角、解说和其他场次排在旁边。观看公开直播间无需登录。

| 暗夜 | 海湾蓝 |
| :---: | :---: |
| [![暗夜主题下的多路同屏与竖屏拼组](assets/product-midnight.png)](assets/product-midnight.png) | [![海湾蓝主题下的多路同屏与竖屏拼组](assets/product-bay-blue.png)](assets/product-bay-blue.png) |

点击图片可查看大图。在「设置 → 应用与帮助 → 界面主题」中切换配色。

## 核心功能

| 功能 | 使用方式 |
| --- | --- |
| 多路同屏 | 普通布局最多 16 路。每个竖屏拼组可放入最多 3 路直播，拼组后同屏最多 20 路。拖动画面换位，按住 Ctrl 滚动鼠标滚轮调整大小，常用布局可保存为监控方案。 |
| 自动画质 | 多路观看时，小窗优先选 720p，放大的主画面优先选 1080p，单路或全屏优先选最高画质。实际档位取决于平台，手动选择优先。 |
| 播放线路 | 斗鱼、哔哩哔哩、抖音和虎牙在同一画质有多条线路时，可从清晰度菜单手动换线。选定后会锁定线路，切回「自动」即可解除。自动模式下，这四个平台在反复卡顿时可尝试同画质换线。斗鱼和虎牙也支持在断流或持续严重掉帧时尝试换线。 |
| 多路声音 | 点击画面切换声音，按住 Shift 可同时听多路。每路音量都能单独调节，智能音量均衡可减小直播间之间持续的音量差异，并保留手动设置的音量比例。 |
| 关注与弹幕 | 登录斗鱼、哔哩哔哩或虎牙后，可勾选导入关注的主播、发送弹幕。弹幕可全局或按房间开关。斗鱼还支持弹幕等级过滤、活动分区和礼物统计。 |
| 高能留言与粉丝灯牌 | 斗鱼、哔哩哔哩、虎牙和抖音可在评论区显示高能留言，也可开启画面气泡。点击气泡查看详情，两处展示时长可分别设置。可按平台设置普通发言的最低灯牌等级。 |
| 最近观看 | 在「在线」旁切换排序，找回最近看过的主播。切回「自定义排序」即可恢复原顺序。 |
| 回溯与录制 | 从最近最多 2 分钟的画面中截取 GIF 或 MP4。最多同时独立录制 4 路原始直播流，可在录制结束后自动合并分片。 |
| 外观与配置 | 暗夜、海湾蓝两种主题即时切换。小窗工具栏按宽度显示按钮，可在「播放设置」中关闭「自动精简工具栏」。关注、分组、软件设置、监控方案和布局支持导入导出。 |

这里是直播水族馆的官方发行仓库，提供安装程序、使用说明和校验信息，应用源码未公开。各版本的改动见[更新日志](https://github.com/maofanyi/LiveAquarium-Releases/releases)。

## 下载与安装

当前版本：**1.18.0**

| 渠道 | 安装包 | 说明 |
| --- | --- | --- |
| [GitHub Releases](https://github.com/maofanyi/LiveAquarium-Releases/releases/latest) | `LiveAquarium-Setup-1.18.0.exe` | 完整版，推荐 |
| [Gitee Releases](https://gitee.com/ntrmao/DouyuMonitor-Releases/releases) | `LiveAquarium-Setup-1.18.0-Lite.exe` | 轻量版；首次使用 YouTube 或 Twitch 时下载并校验 `yt-dlp` |

系统要求：Windows 10 或 Windows 11，64 位。推荐使用支持 D3D11VA 的显卡和最新稳定驱动；同时播放多路直播会消耗 GPU、CPU、内存和网络带宽。

<details>
<summary><strong>安装包校验与 Windows 安全提示</strong></summary>

软件目前没有 Authenticode 代码签名，Windows 首次运行时可能显示“未知发布者”。请只从上述官方发行页下载安装包，并在需要时核对 SHA-256：

```powershell
Get-FileHash -Algorithm SHA256 '.\LiveAquarium-Setup-1.18.0.exe'
```

GitHub 完整版：

```text
2c0fe4ac9e52fee1c46ed2efd23f8eccb4f583229b3a23ec9b454fbf7cad258f
```

Gitee 轻量版：

```text
176ccad6a164f375008fbefa85711154082ca92566a3f0ca18623677a8d8ca6a
```

</details>

## 三步开始

1. 点击“添加主播”，粘贴受支持平台的直播间链接。
2. 选择或调整布局，把主播拖入需要的位置。
3. 点击画面切换音频焦点；按住 Shift 可同时选择多路音频。

已有关注列表？打开「设置 → 个人账号」，选择斗鱼、哔哩哔哩或虎牙，在平台官方页面登录后，勾选要导入的主播即可。

按 `Ctrl+Alt+B` 可静音并隐藏窗口，再按一次或点击托盘图标恢复。

- [在线图解使用说明](https://maofanyi.github.io/LiveAquarium-Releases/)
- [文字使用说明](docs/使用说明.md)
- [离线图解使用说明](docs/user-guide.html)（下载仓库后使用浏览器打开）

应用内可从“设置 → 使用帮助”重新查看新手引导和多路收听提示。按 / 可查看快捷键和鼠标操作。

## 交流与支持

<table>
  <tr>
    <td align="center" width="240">
      <strong>官方交流与反馈</strong><br><br>
      <img src="assets/official-community-qq.png" width="180" alt="直播水族馆交流群二维码"><br><br>
      QQ 群：<code>796651138</code><br>
      交流经验、反馈问题或提出建议
    </td>
    <td align="center" width="240">
      <strong>支持作者</strong><br><br>
      <img src="assets/alipay-support-qr.png" width="180" alt="支付宝支持作者二维码"><br><br>
      自愿支持，不影响软件功能<br>
      也不代表购买商业授权
    </td>
  </tr>
</table>

反馈问题时，请提供软件版本、复现步骤和已人工检查的诊断摘要。不要公开账号、密码、Cookie、验证码、完整日志或其他个人信息。

## 数据与隐私

<details>
<summary><strong>查看本地数据、匿名统计与回溯缓存说明</strong></summary>

- 设置保存在 `%LocalAppData%\LiveAquarium\settings.json`。
- 日志保存在 `%LocalAppData%\LiveAquarium\logs\monitor-YYYYMMDD.log`。
- 各平台登录资料分开保存在本机。导出软件配置时不包含账号登录凭据、录像和回溯缓存。
- 斗鱼礼物金额按标价估算，不代表实际支付或收入。礼物记录仅在本机保留今天及前两天，过期清理，不上传礼物明细、金额或用户身份。
- 匿名统计使用随机生成的安装标识，每天汇总一次使用时长、平台和布局功能以及 Windows 区域设置对应的国家/地区代码；未发送数据最多在本地保留 14 天。
- 最近观看顺序只保存在本机。匿名汇总包含高能留言与灯牌的接收和展示次数、排序方式切换、快捷操作提示与使用情况、视频色彩处理类别，不含观看顺序、昵称、留言正文或金额。
- 普通错误仅在本地聚合；明确致命错误每个安装每天最多自动发送一条，也可从诊断窗口主动发送脱敏报告。Sentry 可能依据连接来源 IP 提供国家/地区信息，但应用不会把 IP 写入遥测字段。
- 匿名统计不发送房间号、主播名称、直播标题、直播地址、弹幕、Windows 用户名、硬件标识、完整本地路径、完整设置或完整日志。
- 开启回溯后，每个播放中的房间会在内存中保留最长 120 秒的压缩音视频。缓存不上传，退出应用即释放。
- 回溯预览或导出产生的临时媒体文件会在结束后清理。GIF/MP4 默认保存在软件目录的 `Highlights` 文件夹，也可在设置中修改。
- 卸载不会自动删除设置、日志或已导出的成品。

</details>

未经允许，请勿重新打包、修改后冒充官方版本，或使用本项目名称和图标分发非官方安装程序。
