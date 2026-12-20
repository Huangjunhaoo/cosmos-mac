# COSMOS for Mac · Standalone 0.16.7 / AU 0.1.25

[下载 Mac 分享包](https://github.com/Huangjunhaoo/cosmos-mac/releases/download/v0.16.7-au0.1.25/COSMOS-Standalone-0.16.7-AU-0.1.25-Mac.zip) · [SHA-256 校验文件](https://github.com/Huangjunhaoo/cosmos-mac/releases/download/v0.16.7-au0.1.25/COSMOS-Standalone-0.16.7-AU-0.1.25-Mac.zip.sha256) · [发布说明](https://github.com/Huangjunhaoo/cosmos-mac/releases/tag/v0.16.7-au0.1.25) · [旧版 0.16.4 / 0.1.15](https://github.com/Huangjunhaoo/cosmos-mac/releases/tag/v0.16.4-au0.1.15)

COSMOS 是一款非官方的立体声循环效果器。适用于 macOS 13 及以上。独立版（Build 323）支持 Apple Silicon 和 Intel，AU（Build 328）仅支持 Apple Silicon。两个程序采用本机签名，未经 Apple 公证。

## 演奏与控制

- 从固件菜单选择「双固件 · DUAL」，在 M、Q、PM、R、PR 中任选两套，也可以两路使用同一套。A、B 共用输入，各自录音、选档和调整参数。
- 两端都调整了预设面板。AU 保留 39 个公开参数 ID，改进了指示灯刷新和双固件 B 路反向控制。旧 M+Q 预设仍可用。
- 在 Live 中用 MIDI Map 映射 CC。将 MIDI 轨输出指向音频轨上的 Cosmos AU，匹配接收通道后用 PC 000–127 选预设。空槽保留当前音色。Live 的「数值缩放」接管模式可能忽略第一次映射的 CC 踩踏。启用「跟随 Live 小节」时，请先启动播放再按 REC。

## 安装与回退

**请先把要保留的循环录成音频。重开 AU 不会恢复录音池。** 备份预设库后退出宿主和独立版。完整解压分享包，运行 `Install.command` 安装两端。安装器会备份旧程序并保留预设和设置。仅安装 AU 或回退时，请按包内中文说明操作。旧版本无法读取新版 v6 组合预设。

本版源码与构建说明在分享包的 `Source` 目录。完整解压后可在 Apple Silicon Mac 上进入该目录运行 `zsh build.sh`。构建依赖同一分享包中的程序资源。GitHub 自动生成的源码归档对应历史仓库代码。

## 验证范围

AU 通过 auval。独立测试宿主覆盖 128 个 PC 槽位，Live 12.4.17 隔离静音工程使用虚拟 MIDI 抽测了部分预设和双固件切换。实体踏板、原机湿声及完整演出时长尚未验收。

ZIP SHA-256  
`551c6aafc6bcc9892077a71b2be2d34808a78657c69bd1a1918a90546546b494`

<details>
<summary>历史项目说明（其中的版本及下载链接可能已过期）</summary>

# Cosmos for macOS

Cosmos is an unofficial macOS implementation of the SOMA COSMOS drifting-memory looper. Record a phrase, then let it drift through stereo delays, granular textures or rhythmic repeats. Use the standalone app with an audio interface, or insert the Audio Unit on a track in Ableton Live or Logic Pro.

**[Download Cosmos for Mac](https://github.com/Huangjunhaoo/cosmos-mac/releases/latest/download/COSMOS-Standalone-0.16.4-AU-0.1.14-Mac.zip)** · **[Installation guide in 15 languages](https://github.com/Huangjunhaoo/cosmos-mac/releases/latest/download/Cosmos-Installation-15-languages.pdf)**

**中文**　下载完整 ZIP，解压后打开 `00 - Install Cosmos.pdf`，点选语言即可查看安装步骤。完整包还包含独立版、AU 插件和 MIDI 踏板说明书。项目目录中的源码可供构建和修改。

| Edition | Version | Mac requirements |
| --- | --- | --- |
| Standalone | 0.16.4 | macOS 13+ on Apple silicon or Intel |
| Audio Unit (AUv2) | 0.1.14 | macOS 13+ on Apple silicon or Intel |

Both editions share 128 named preset slots. In the preset sidebar, select a slot and use **Load Selected Slot** to recall its sound or **Save to Selected Slot** to write the current sound there. Right-click an occupied slot to rename or delete it. Both editions show their version on the main panel. Use MIDI Program Change 0–127 to recall a saved sound with the sidebar closed. PC 0 is the default. In Live, route the MIDI track to the Cosmos AU and match its preset input channel. Find the AU under **Chicken Chukka → Cosmos**. In Live, enable monitoring on the MIDI track and choose both the audio track and its Cosmos AU as the destination. Empty preset slots keep the current sound.

AU 0.1.14 fixes scheduled MIDI Program Change reception and updates the host parameter display after a preset recall. Traditional PC, scheduled MIDI bytes, MIDI 1/2 UMP, channel filtering, native AU preset selection and empty-slot behavior passed processor tests; Live 12 recall and parameter refresh were verified with a local virtual MIDI source. Physical-controller and listening acceptance were not part of this check. Standalone remains 0.16.4.

### Play

- Select a firmware family and one of twelve programs. The front/rear mode has separate controls and recording for each engine, with stereo mixdown or separate outputs.
- For a single microphone or guitar, choose MISO in the standalone app for stereo output.
- Learn a pedal in the standalone app, use MIDI Map in Ableton Live, or use Controller Assignments in Logic Pro. The installer ZIP includes the corresponding guides.

### Build from source

Install the Xcode Command Line Tools (Clang and the macOS SDK) and Python 3 on a Mac. From the repository root run:

```sh
python3 build_app.py         # dist/COSMOS.app
python3 build_au_local.py    # dist/Cosmos.component
```

Both builds target Apple silicon and Intel. The scripts use local signatures. Apple has not notarized the downloadable release. The bundled MIDI PDFs are already in the source tree, so building the app or plug-in does not require regenerating them, a firmware download, or connecting hardware.

### License and provenance

The project's original software is offered under **GNU GPL version 3 only** (`GPL-3.0-only`). See [LICENSE](LICENSE) for the terms and [THIRD-PARTY.md](THIRD-PARTY.md) for the firmware-derived work and graphic assets.

[Development notes](docs/DEVELOPMENT-HISTORY.md) · [Release manifest](release-manifest.json)


</details>
