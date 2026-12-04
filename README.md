# 小熊 Windows 鼠标指针皮肤（17 种状态）

适用于 Windows 10/11 的小熊主题光标套装，包含 17 种静态 `.cur` 指针及透明 PNG 母版。形象为棕色圆脸小熊、黄色腮红、深棕色描边。

![小熊指针总览](总览.png)

## 使用方法

1. 下载仓库 ZIP 并解压，或克隆仓库，保留完整目录结构。
2. 在项目根目录双击 `install.cmd` 安装。
3. 恢复 Windows 默认指针时，在项目根目录双击 `restore.cmd`。

安装和恢复脚本会从自身所在目录调用所需文件，因此可以移动整个项目文件夹后使用；不要单独移动脚本或 `.cur` 文件。安装只修改当前 Windows 用户的指针设置，无需管理员权限。

恢复功能与原项目一致：恢复 Windows Aero 默认指针，不恢复安装前的自定义方案。运行安装包不需要 Python。

## 文件说明

- 根目录 17 个 `.cur`：可安装的指针，各含 32、48、64、128、256 像素。
- `cursor_assets/masters/`：17 张 256×256 透明 PNG 母版。
- `manifest.json`：角色、文件名、尺寸和热点坐标。
- `状态映射表.csv`：17 种状态的对照及加载验证结果。
- `tools/build.py`：从 PNG 母版与 manifest 重建 CUR；需 Python 3 和 Pillow。
- `tools/verify.py`：在 Windows 验证所有尺寸的加载与热点；不改变系统设置。

编辑母版后运行 `python tools/build.py`，再运行 `python tools/verify.py` 验证。

## 项目来源

本项目基于 [65636/naiwa-cursor](https://github.com/65636/naiwa-cursor) 的目录结构、Windows 角色映射和安装恢复脚本修改。安装和恢复脚本仅将主题标识 `NaiwaCursors` 改为 `BearCursors`；指针图案、PNG 母版、总览与热点均已替换为小熊版本。

小熊图片由用户提供的参考形象，经内置图像生成工具制作并由用户确认；生成提示词保存在 `cursor_assets/生成提示词.txt`。本版本未额外声明开源许可证。

## 部署提示

- 创建桌面快捷方式时，快捷方式应直接指向仓库中的 `install.cmd` 或 `restore.cmd`，并将“起始位置”设为项目根目录。
- 不要自行生成或调用其他包装脚本，也不要重命名、复制或移动仓库入口文件。

部分应用会自行绘制指针，可能不受 Windows 主题设置影响。


