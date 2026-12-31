# <img src="assets/logo.webp" width="44" alt=""> 山河漫游使用指南

[返回产品主页](README.md) · [观看实机演示](https://shanhe.gruglara.love/assets/demo.mp4)

## 在 Windows 上安装

1. 在「设置 → 系统 → 关于」中查看系统类型。确认电脑运行 64 位 Windows，使用 Intel 或 AMD 的 x64 处理器。不支持 32 位 Windows。
2. [下载山河漫游 v1.3.1 · EXE · 820.2 MB](https://github.com/agrug/shanhe-explorer/releases/download/v1.3.1/shanhe-explorer-1.3.1-win-x64-setup.exe)。在下载文件夹打开 PowerShell，运行下方命令，核对输出的 Hash 和[校验文件](https://github.com/agrug/shanhe-explorer/releases/download/v1.3.1/shanhe-explorer-1.3.1-win-x64-SHA256SUMS.txt)。字母大小写不影响结果。
3. Windows 安装包未签名，系统可能提示发布者未知。请确认下载来源和校验值，若有疑问请停止安装。核对通过后双击 EXE，按提示安装，从桌面或开始菜单打开「山河漫游」。

```powershell
Get-FileHash -Algorithm SHA256 .\shanhe-explorer-1.3.1-win-x64-setup.exe
```

**EXE 的 SHA-256**

```text
732cbca3b94b61d23b3a288416d58b7a06594eee1b1771cc880bd12e232763c0
```

按 Alt 可显示菜单。升级前请退出应用。可通过「设置 → 应用」卸载，已下载的地形会保留。

Windows 版已在 Windows 11 ARM 虚拟机中通过 x64 仿真测试，尚未在 Intel 或 AMD 实机上验证显卡表现。

## 在 Mac 上安装

点苹果菜单 →「关于本机」，确认「芯片」一栏是 Apple 芯片。v1.3.1 适用于 Apple 芯片的 Mac，暂不支持 Intel Mac、iPhone 或 iPad。

系统要求为 macOS 13 或更高版本。安装后约占 1 GB，额外下载地形还需预留空间。

1. [下载山河漫游 v1.3.1 · DMG · 784.7 MB](https://github.com/agrug/shanhe-explorer/releases/download/v1.3.1/shanhe-explorer-1.3.1-arm64.dmg)。也可在[发行说明](https://github.com/agrug/shanhe-explorer/releases/tag/v1.3.1)的 **Assets** 中选择 `shanhe-explorer-1.3.1-arm64.dmg`。
2. 打开「终端」，输入 `shasum -a 256` 和一个空格，将 DMG 文件拖入终端后按回车。核对输出是否与下方的 SHA-256 一致。
3. 校验通过后打开 DMG，将「山河漫游」拖入「应用程序」，再从「应用程序」中打开。

```text
aa87aef41f2428a070d1b8430da5cccecb9b0d8df8a62c838a09c9ff02de6eb1
```

此版本使用本地临时签名，未经 Apple 公证，首次打开可能被 macOS 拦截。请先核实来源和校验值，参阅 [Apple 安全说明](https://support.apple.com/zh-cn/102445)。如提示应用已损坏或会损坏电脑，请停止安装。

## 和孩子一起上第一堂课

1. **找秦岭。** 在全景地图点「秦岭」，听完讲解，用手指从西往东沿着山脊走。想再听一次就点「再听一遍」。
2. **找洞口。** 打开「探索手册 → 探索路线 → 秦岭对照」。红线是西成高铁，橙线是 G5 京昆高速。点「纸坊 1 号隧道」，再找「佛坪站」和「汉江特大桥」。点「全部路网」退出对照。
3. **找家乡。** 打开「行政区划」，点省名右边的箭头逐级查找。同名的地方可以连着城市一起搜，例如「西安 长安区」。在「图层」里分别打开地名、省界、市界或区县界。
4. **换个方向看。** 飞过秦岭再切回俯视，试试从上方能不能看见刚才被山峰挡住的河谷。点小房子随时回全国全景。

## 地图和飞行怎么控制？

| 操作 | 用途 |
| --- | --- |
| 鼠标左键拖动 | 转动地图、改变俯角，飞行时转向 |
| 鼠标右键拖动，或按住 Shift 拖动 | 平移地图 |
| 滚轮、右侧加减号 | 放大或缩小 |
| 右侧姿态仪 | 在地图和飞行视角之间切换，可选 5° 低飞 |
| W / S、A / D | 前进 / 后退、向左 / 向右移动 |
| Q / E | 降低 / 提高目标离地高度 |
| 按住 Shift | 飞行加速，松开恢复巡航 |
| Esc | 优先收起面板，再退出飞行、讲解或游戏 |

键盘飞行需要至少 15 倍缩放。若只有全国全景，先在飞行视角点「放大到可飞行」。镜头自动跟随地形，仪表读数用于观察。

## 旅途中没有网络怎么办？

基础地图、12 个高清区域、交通图层、配音和游戏都已内置。如需更细的地形，出发前在「离线地图」里选择地标、行政区或框选范围，选择 90 米或 30 米级，查看预估流量后手动下载。下载会复用已有地块，完成后可离线使用。

「已下载」中可以清理额外地块或调整空间上限。默认上限为 5 GB，调低上限不会自动删除已有地块。地形精度提高后，河流和边界线的精度保持不变。

[更多常见问题](https://shanhe.gruglara.love/#faq) · [反馈问题](https://github.com/agrug/shanhe-explorer/issues/new/choose)
