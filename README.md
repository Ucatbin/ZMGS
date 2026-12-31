# ZMGS

在同一个窗口看图片、播放视频、查看和测量 3D 模型。支持拖入文件或文件夹，按 **Ctrl + O** 打开文件，按 **F11** 切换全屏。

## 下载 Windows 版

适用于 Windows 10 / 11 x64，需要 .NET Framework 4.8。首次使用建议选择安装版。

| 版本 | 使用方式 |
| --- | --- |
| [标准安装版](https://github.com/Ucatbin/ZMGS/releases/latest/download/ZMGS-Setup-win-x64.exe) | 双击安装到当前账户，创建开始菜单快捷方式，可选桌面快捷方式。 |
| [标准便携版](https://github.com/Ucatbin/ZMGS/releases/latest/download/ZMGS-win-x64.zip) | 完整解压到独立文件夹，运行 ZMGS.exe。内置组件与安装版相同。 |
| [轻量便携版](https://github.com/Ucatbin/ZMGS/releases/latest/download/ZMGS-win-x64-lite.zip) | 解压后运行。在「偏好设置 → 组件管理」按需下载 WebP、JPEG 2000、FFmpeg 和 CAD 组件。 |

## 更新与卸载

- **更新**　默认每天检查一次。设置齿轮出现紫点时，进入「偏好设置 → 关于与更新」查看并确认更新。也可以随时手动检查。便携版升级后仍是便携版。
- **卸载**　从 0.7.1.6 起，三个版本都可从「偏好设置 → 关于与更新 → 卸载 ZMGS」移除。安装版也支持从 Windows 的「已安装的应用」卸载。个人设置、播放记录及翻译密钥默认保留，可自行选择清除。
- **文件关联**　如已将 ZMGS 设为默认应用，卸载前建议先在 Windows 设置中为相关格式选择其他应用。

## 许可与组件

ZMGS 自有部分采用 [MITNC-1.0（MIT + No Claude）](LICENSE)。第三方组件沿用各自许可。对应版本的 FFmpeg 和 Open CASCADE 源码及构建材料见 [Releases](https://github.com/Ucatbin/ZMGS/releases) 附件。此仓库用于 Windows 版本分发。
