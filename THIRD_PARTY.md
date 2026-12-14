# 第三方组件

Majoon Rating 是独立的复盘工具，与雀魂、Mortal 及下列项目没有官方合作或背书关系。[个人使用许可](LICENSE.md)的限制仅适用于项目方有权许可的内容。

## 随应用提供的资源

| 资源 | 来源与说明 |
| --- | --- |
| 牌桌检测器 | 来源记录为 fengs2021/mahjong-assistant，提交 65fce6d36a75b407506e176135fc44182db97fd3，原文件 best_float16.tflite。用于定位牌和初步分类。SHA-256 为 bf766a82fee00fbcbd258946177b9811daebd4c17680caca398da104961a5721。原项目的独立权重许可未核实，项目方不授予独立提取或再分发该文件的权利。 |
| 汉字字体 | [Noto Sans SC](https://github.com/google/fonts/tree/main/ofl/notosanssc) 和 [Noto Serif SC](https://github.com/google/fonts/tree/main/ofl/notoserifsc) 的改名子集。SIL Open Font License 1.1。 |
| 图标字体 | [Microsoft Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons) 的改名子集。MIT License。 |

字体声明、许可证和版本信息随应用放在应用目录的 assets/review/fonts 下。

## 首次运行时另行获取的组件

用户确认安装后，安装器直接从相应上游下载锁定版本并校验 SHA-256。发布附件不包含 Mortal 评分权重，首次安装和修复也不会下载这种权重。

- [Python Build Standalone](https://github.com/astral-sh/python-build-standalone/releases/tag/20261211) 提供独立的 CPython 3.12 Windows 运行环境。对应发行包包含 Python 及其附带组件的许可信息。
- [Akagi-MjaiBot-Mortal](https://github.com/shinkuan/Akagi-MjaiBot-Mortal/tree/9b3936b3f32cab4c4f74330d1891fc4b069bee11) 提供四麻 MJAI 子进程，使用该提交中的原始脚本、Windows x64 的 libriichi 组件及 [AGPL-3.0 许可](https://github.com/shinkuan/Akagi-MjaiBot-Mortal/blob/9b3936b3f32cab4c4f74330d1891fc4b069bee11/LICENSE)。相关上游项目为 [Mortal](https://github.com/Equim-chan/Mortal)。外部程序的许可及相应源码权利不受本项目个人使用许可的限制。
- [PyPI](https://pypi.org/) 提供 PyTorch、NumPy、LiteRT、OpenCV、RapidOCR、ONNX Runtime、Pillow、pywin32 等运行库和依赖。RapidOCR 包含用于读字的模型。各包的许可证见安装后 Python 目录的 Lib/site-packages 下对应的元数据及许可文件。

安装清单位于应用目录的 public.json。该文件列出第三方组件的文件名、摘要、字节数和上游地址。组件目录位于当前 Windows 账户的 MajoonRating 数据目录内。
