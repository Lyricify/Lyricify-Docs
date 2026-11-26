---
title: Foobar 2000
---

## 调整播放进度后歌词不同步
在 Foobar 2000 中手动调整播放进度后，Lyricify Fusion 的歌词没有跟随跳转。

### 导致原因
Foobar 2000 默认不会通过 SMTC 提供实时播放位置。

### 解决方案
可以安装以下任一插件。两个插件都能将 Foobar 2000 接入 Windows 系统媒体控制，在系统媒体面板中显示曲目信息和控制播放。

- [foo_smtc](https://github.com/titakk/foo_smtc)（推荐）为 Foobar 2000 v2.x 提供 x64 安装包，可通过 SMTC 实时同步播放位置，让 Lyricify Fusion 的歌词跟随进度变化。它也支持从系统媒体面板拖动播放进度。
- [foo_mediacontrol](https://github.com/ungive/foo_mediacontrol) 可通过 SMTC 提供播放位置和曲目时长，提供 x86 和 x64 安装包。

在 Windows 11 上使用 Foobar 2000 ARM 版时，可选 x64 插件。Foobar 2000 的 ARM 版采用 ARM64EC，可加载 x64 插件。参见 [Foobar 2000 官方更新日志](https://www.foobar2000.org/changelog)。

#### 安装 foo_smtc

1. 从 [foo_smtc 发布页](https://github.com/titakk/foo_smtc/releases)下载 `foo_smtc-x64.fb2k-component`。
2. 在 Foobar 2000 中打开 `File → Preferences → Components`，点击 `Install...` 并选择下载的文件。
3. 点击 `Apply`，然后重启 Foobar 2000。

:::caution[注意]
如果已安装 `foo_mediacontrol`，请在安装 `foo_smtc` 前先禁用或移除它，以免发生 SMTC 会话冲突。
:::

#### 安装 foo_mediacontrol

1. 从 [foo_mediacontrol 发布页](https://github.com/ungive/foo_mediacontrol/releases)下载 `.fb2k-component` 安装包。Foobar 2000 的 x86（32 位）版选择 `foo_mediacontrol-x86.fb2k-component`，x64 版和 ARM 版选择 `foo_mediacontrol-x64.fb2k-component`。
2. 在 Foobar 2000 中打开 `File → Preferences → Components`，点击 `Install...` 并选择下载的文件。
3. 点击 `Apply`，然后重启 Foobar 2000。
