# cosmos-mac — 0.16.4-au0.1.15

当前分享版：**0.16.4-au0.1.15**（2026-12-02）。[下载 Mac 分享包](https://github.com/Huangjunhaoo/cosmos-mac/releases/download/v0.16.4-au0.1.15/COSMOS-Standalone-0.16.4-AU-0.1.15-Mac.zip) · [发布页与 SHA-256 校验](https://github.com/Huangjunhaoo/cosmos-mac/releases/tag/v0.16.4-au0.1.15)

修复 AU 参数回写队列覆盖紧接着恢复的工程/预设状态的问题。AU 升至 0.1.15；Standalone 保持 0.16.4。

先退出音频宿主，再运行 ZIP 内的 `Install.command`。安装器备份旧程序，只替换软件，不复制或覆盖现有用户预设、槽位或设置。包内工厂预设仅供手动参考。

本次完整项目源码、构建说明和第三方授权在分享 ZIP 的 **Source** 目录；GitHub 标签自动生成的 Source code 压缩包不是本次修复源码。AU 已在本机安装并通过 auval、签名及二进制核验；51 个已有预设/设置文件核对无变化。未完成所有 DAW、多小时真实演奏验收。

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
