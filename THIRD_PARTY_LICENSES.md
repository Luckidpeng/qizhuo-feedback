# 栖桌（Qizhuo）第三方开源软件与资源许可声明

本产品（栖桌 / Qizhuo）在运行或分发过程中使用了以下第三方开源库与资源。各第三方组件的版权与许可均归其原作者及对应开源项目所有。

---

## 1. 动态链接 LGPL-3.0 组件声明（Qt / PySide6）

本程序使用 **Qt for Python (PySide6 / Shiboken6)**，其遵循 **GNU Lesser General Public License v3.0 (LGPL-3.0)** 许可协议：

- **动态链接与可替换性**：本程序以独立目录（`onedir`）方式动态链接 Qt / PySide6 运行库（位于安装目录 `_internal/PySide6` 与 `_internal/shiboken6`），用户可按照 LGPL-3.0 条款替换兼容版本的 Qt / PySide6 动态库。
- **Qt 源码获取地址**：<https://download.qt.io/official_releases/qt/> 及 <https://code.qt.io/cgit/pyside/pyside-setup.git/>
- **多媒体后端（FFmpeg）说明**：PySide6 官方预编译包内随附的 QtMultimedia FFmpeg 后端（`avcodec-*.dll`、`avformat-*.dll`、`avutil-*.dll`、`swresample-*.dll`、`swscale-*.dll`）为 Qt 官方以 LGPL 配置编译的分发版本（未启用 GPL-only 编码器）。FFmpeg 源码可从 <https://ffmpeg.org/download.html> 获取。
- **完整协议文本**：随本程序一同分发的 `assets/licenses/LGPL-3.0.txt` 与 `assets/licenses/GPL-3.0.txt`。

---

## 2. 核心运行时开源库清单

| 组件名称 | 开源协议 | 说明 / 协议文件 |
| :--- | :--- | :--- |
| **Python Runtime** | PSF-2.0 | Python Software Foundation License v2 |
| **PySide6 / PySide6-Essentials / PySide6-Addons / PySide6-Pdf / shiboken6** | LGPL-3.0 | 见第 1 节及 `assets/licenses/LGPL-3.0.txt` |
| **PyInstaller Bootloader** | GPL-2.0 + Bootloader Exception | 仅用于冻结打包，Bootloader Exception 允许商业闭源分发 |
| **Pillow** | MIT-CMU | 图像处理库 |
| **psutil** | BSD-3-Clause | 进程与系统状态监测 |
| **PyYAML** | MIT | 主题与配置文件解析 |
| **Send2Trash** | BSD-3-Clause | 安全移入系统回收站 |
| **pefile** | MIT | Windows PE 图标与元信息读取 |
| **comtypes** | MIT | Windows COM / UI Automation 互操作 |
| **windows-capture** | MIT | 见 `assets/licenses/windows-capture-MIT.txt` |
| **winrt-Windows.\*** | MIT | Windows Runtime 媒体控制绑定 |
| **Everything SDK** | MIT | 见 `assets/licenses/everything-sdk/LICENSE.txt` |
| **lunar-python** | MIT | 见 `assets/licenses/lunar-python/LICENSE.txt` |
| **pyzmq / libzmq / libsodium / tornado** | BSD / MPL-2.0 / ISC / Apache-2.0 | 见 `assets/licenses/pyzmq/` |
| **requests / urllib3 / idna / charset-normalizer / certifi** | Apache-2.0 / MIT / BSD-3-Clause / MPL-2.0 | HTTP 网络与证书链 |

---

## 3. 图标与字体资源

| 资源名称 | 开源协议 | 协议文件 |
| :--- | :--- | :--- |
| **Phosphor Icons** | MIT | `assets/icons/LICENSE-Phosphor-MIT.txt` |
| **LXGW WenKai（霞鹜文楷）** | SIL Open Font License 1.1 | `assets/fonts/OFL-LXGWWenKai.txt` |
| **Noto Serif SC / Noto Sans SC** | SIL Open Font License 1.1 | `assets/fonts/OFL-NotoSC.txt` |
| **ZCOOL / MaShanZheng / LiuJianMaoCao 字体系列** | SIL Open Font License 1.1 | `assets/fonts/OFL-*.txt` |

---

## 4. 可选扩展包 / DLC 组件（未内置于核心商业版）

若用户额外安装了可选扩展包或免费 Steam DLC，对应扩展包的第三方许可如下：

- **离线语音扩展包（`voice_asr`）**：`vosk` 及 `vosk-model-small-cn-0.22`（Apache-2.0，见 `assets/voice/LICENSE.txt`）、`sounddevice`（MIT）、`pypinyin`（MIT）。
- **独立 GPLv3 语音推理组件（`KokoroWorker`）**：若分发独立子进程语音组件，其源码与构建脚本按 GPL-3.0-or-later 随独立包单独提供，绝不链接入栖桌主程序进程（详见 `workers/README.md`）。
- **桌面扑克扩展包（`poker_pack`）**：素材包含 MIT 许可的 `TripoSR` 参考声明（见扩展包内 `LICENSE-TripoSR-MIT.txt`）。
- **夸克网盘内嵌浏览器扩展（`quark_web`）**：使用 `PySide6-WebEngine`（LGPL-3.0 + Chromium BSD/Apache 许可组件）。

---

## 5. 商业闭源合规排除项声明

本商业核心版明确**不包含**：
- `PyMuPDF`（AGPL-3.0）—— PDF 阅读完全由 `PySide6.QtPdf`（LGPL-3.0）实现；
- `sherpa-onnx` 默认预编译二进制（内含静态链接的 GPLv3 `espeak-ng`）；
- `edge-tts` 非官方在线接口（核心版语音播报默认使用 Windows 原生 SAPI / OneCore）。
