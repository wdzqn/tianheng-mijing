# 天衡秘境 · 修真单机大逃杀原型

Windows 独立试玩版（内容同步自 2026-12-13 工作区，Godot 4.7.2 导出）。

> 程序未签名，首次运行若出现“Windows 已保护你的电脑”，点 **更多信息** → **仍要运行**。

## 下载

- [Release 附件 zip](https://github.com/wdzqn/tianheng-mijing/releases/latest)（约 201 MB，浏览器可直接下载；解压后双击 `天衡秘境.exe`）
- [天衡秘境.exe](天衡秘境.exe)（Git LFS，约 273 MB）
- [游戏内容总览](游戏内容总览.md)
- [试玩说明](试玩说明.txt)

## 用 Git LFS 下载

浏览器直接下载遇到问题时，可先安装 Git 和 Git LFS，再克隆仓库：

```bash
git lfs install
git clone https://github.com/wdzqn/tianheng-mijing.git
cd tianheng-mijing
```

克隆完成后双击 `天衡秘境.exe` 即可运行。

> 仓库使用 Git LFS 管理 exe 大文件。克隆前请先执行 `git lfs install`，
> 否则只会拿到 LFS 指针文件，不是真正的可执行程序。

## 运行要求

- Windows 10 / 11 64 位
- 支持 Vulkan 或 Direct3D 12 的显卡
- 建议使用独立显卡

## 游戏内容

- 正式推演：玩家 + 20 名 AI 的 21 人单人对 AI 对局，30:00 道心结算或唯一存活获胜。
- 自由训练场：自由探索、试招、换槽、灵草炼丹与 F2–F4 调试；F5 选六套遗迹。
- AI 混战 · 本地试演：2–30 席的混战/团队战、策略包、房间存取、回放与 3D 观看。
- 七大宗门、75 条法术、三种法宝、120 座遗迹、40 处灵兽巢与五座浮岛残页。
- 国风写实 / 动画清透两套画面风格，七宗男女 3D 模型与 2.5D 立绘可切换。

完整说明见 [游戏内容总览](游戏内容总览.md) 与 [试玩说明](试玩说明.txt)。

## 存档与设置

设置与本地存档写入 `%APPDATA%\Godot\app_userdata\天衡秘境\`。
