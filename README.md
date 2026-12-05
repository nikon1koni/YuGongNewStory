# 愚公新传：移山志

> 新兴神话故事，由你来见证。

![Unity](https://img.shields.io/badge/Unity-2022.3.62f1-000000?logo=unity&logoColor=white)
![C Sharp](https://img.shields.io/badge/C%23-9.0-239120?logo=csharp&logoColor=white)
[![Release](https://img.shields.io/github/v/release/nikon1koni/YuGongNewStory?label=release&color=orange)](https://github.com/nikon1koni/YuGongNewStory/releases)
[![Downloads](https://img.shields.io/github/downloads/nikon1koni/YuGongNewStory/total?color=brightgreen)](https://github.com/nikon1koni/YuGongNewStory/releases)

> **▶ [点此下载 Windows 可执行版本](https://github.com/nikon1koni/YuGongNewStory/releases)**
> 解压到纯英文路径 → 双击可执行文件即玩，无需安装。

---

## ⚡ 快速信息

| | |
|---|---|
| **游戏类型** | 放置点击 / 资源管理 / 国风叙事 |
| **开发引擎** | Unity 2022.3.62f1c1（2D，Built-in 渲染） |
| **单局时长** | 10–15 分钟 |
| **团队规模** | 6 人（程序 4 / 美术 2） |
| **开发周期** | 2025.09 – 2026.01（约 4 个月，课余时间） |
| **运行平台** | Windows x64 |

---

## 🎮 游戏介绍

《愚公新传：移山志》是一款 12+ 休闲放置类游戏，主打轻松养成、资源管理与国风剧情体验。改编自传统神话《愚公移山》，讲述愚公带领村民开山辟路、子子孙孙无穷匮也的故事。

- **核心主题**：以现代视角诠释"愚公移山"的坚持与传承精神
- **目标玩家**：喜欢轻松养成、策略规划、国风题材的休闲玩家

---

## 🎬 游戏演示

下面五段是实机录屏，按一次完整流程的顺序排列。

**① 开始界面 → 进入游戏**

<p align="center">
  <img src="images/01-start.gif" width="640" alt="开始界面到进入游戏">
</p>

**② 点击村落，生产力滚动增长**

<p align="center">
  <img src="images/02-collect.gif" width="640" alt="点击采集资源">
</p>

**③ 攒够生产力，第一次挺进关卡**

<p align="center">
  <img src="images/03-level.gif" width="640" alt="进入关卡">
</p>

**④ 开凿第一座山：工具换耐久，血条掉一格**

<p align="center">
  <img src="images/04-chop.gif" width="640" alt="开凿第一座山">
</p>

**⑤ 第五座山塌陷，走向结局**

<p align="center">
  <img src="images/05-ending.gif" width="640" alt="最后一座山与结局">
</p>

---

## ✨ 游戏特色

- **三个资源，一条循环**：生产力 → 工具 → 破解山体，人口再把生产力滚起来，形成"点击—生产—升级—破山"的闭环
- **放置收益**：伊甸园人口按固定间隔自动产出生产力，不说话也能攒资源
- **五座山体推进**：五段山体依次破解，配合关卡场景切换与剧情穿插
- **国风叙事**：CSV 配置的对话脚本，随移山进度触发
- **大数值系统**：自研 `StringBigInt` 十进制大数类型，点击类数值可以无限膨胀而不用担心溢出
- **进度持久化**：跨场景单例 + `PlayerPrefs` 落盘，关掉游戏再进来接着砍

## 🎯 核心玩法

| 操作 | 消耗 | 产出 |
|---|---|---|
| 点击村落 | — | 生产力 +1 |
| 建生产间 | 生产力 −10 | 工具 +1 |
| 建伊甸园 | 生产力 −15 | 人口 +1 |
| 人口自动产出 | 每 5 秒 | 生产力 += 当前人口数 |
| 点山破山 | 工具 −1 | 山体耐久 −1 |

1. **点击采集**：点村落攒生产力，一切经济从这里开始。
2. **资源转换**：生产力换工具（破山效率）、换人口（自动产出），三种资源互相牵制。
3. **移山推进**：每座山有独立耐久与血条，凿空即触发山体塌陷与剧情，随后切到下一关场景。
4. **剧情穿插**：关键节点弹出对话面板，逐句点击推进。

## 🖼️ 宣传海报

<p align="center">
  <img src="file/promotional-poster.jpg" width="320" alt="愚公新传：移山志 宣传海报">
</p>

---

## 🛠️ 技术实现

> 下面每一条都能在仓库里点到对应代码，不是功能清单式宣传。

### 1. 自研大数类型 `StringBigInt`

放置类数值会无限膨胀，`long` 在 9.2e18 溢出，`BigInteger` 虽不溢出但二进制存储在显示和存档序列化时都要反复除模。做法是在 `Assets/script/click.cs`（617–770 行）内实现一个十进制字符串大数：

- 内部按十进制位存储，重载 `+`、`-`、`*` 与 `>`、`<`、`>=`、`<=`
- 乘法用竖式累加，复杂度 O(n·m)：`int[] len(a)+len(b)` 分配结果数组后逐位进位
- 减法下溢直接夹到 `"0"`，避免负数分支
- 天然可读：`ToFormattedString()` 加千分位逗号后直接贴到 UI

**取舍**：为控制复杂度没有实现除法（因此也算不了百分比/进度条），减法不做负数。在当前"只增不减"的经济模型里够用，属于有意识的裁剪。

### 2. 数据层：跨场景单例 + PlayerPrefs

`GameDataManager.cs` 用 `Instance` + `DontDestroyOnLoad` 持有全局状态，切场景不丢；落盘用 `PlayerPrefs`，共 8 个键：

```
Productivity / Tool_Count / EdenPeople_Count
MountainCurrentHealth / MountainMaxHealth / CurrentMountainLevel / IsMountainDestroyed
LastSaveTime
```

**存档时机是设计过的**：不是每帧存，而是三条触发线——① 每 60 秒定时（`click.cs` 里 `Time.time % 60f < Time.deltaTime`）；② `OnApplicationQuit` / `OnApplicationPause`（手机切后台不丢档）；③ 关键事件（每次造成伤害、切关、关闭设置面板）。既避免频繁写盘，又保证"异常退出最多丢 60 秒"。

### 3. 对话系统：CSV 脚本 + 预制体

`Assets/Text/对话1–5.csv`，每行 8 列：`标志 / ID / 人物 / 位置 / 内容 / 跳转 / 效果 / 目标`。

- 标志位 `#` 切章节、`@` 表示选项、`END` 表示对话结束
- `DialogManager.cs` 解析 CSV 后按行推进；`dialogIndex` 就是当前事件 ID
- `GenerateOption()` 会向后扫描连续的 `@` 行，动态生成选项按钮（接口已实现，当前 5 份剧本里选项行为 0，实际走的是线性流程）
- 对话面板是 `Assets/Fold/预制体/对话1–5.prefab`，播完 `Destroy(transform.parent)` 回收

把剧情从代码里剥出来之后，改台词只需要动 CSV。

### 4. 独立模块

- `MountainHealthController.cs`：只在 `Level2` 生效，点山扣血扣工具、驱动世界空间血条（`Slider` + TMP 文本），耐久归零后播塌陷动画、切场景
- `DisplayController.cs`：运行时创建 Canvas + `CanvasScaler`（1920×1080 参考分辨率），左上角三行实时数值，0.1 秒节流刷新
- `BGMManager.cs`：单例 `AudioSource` 循环播放，同样 `DontDestroyOnLoad` 跨场景不断
- `AutoBindCameraToCanvas.cs`：延迟一帧把 Canvas 改成 `ScreenSpaceCamera` 并绑主相机，解决 2D 项目里 Canvas 与世界物体的层级问题

---

## 📂 项目结构

```
YuGongNewStory/
├── README.md
├── LICENSE                        # GPL-3.0
├── .gitignore / .gitattributes
├── images/                        # 演示动图（README 引用）
├── docs/                          # 文档（Markdown，GitHub 内直接阅读）
│   ├── game-design.md             # 游戏设计文档
│   ├── teamwork.md                # 团队协作文档
│   └── project-summary.md         # 项目总结报告
├── file/                          # 宣传海报
│   └── promotional-poster.jpg
└── 愚公新传：移山志/               # Unity 工程根目录
    ├── Assets/
    │   ├── script/                # 全部 C# 脚本（13 个文件，见表）
    │   ├── Scenes/                # start / Level1 / Level2 / Ending
    │   ├── Text/                  # 对话脚本 CSV（对话1–5.csv）
    │   ├── art resource/          # 美术资源（山体、人物、UI 图）
    │   ├── bgm/                   # 背景音乐
    │   ├── Fold/                  # 中文字体、常用字表、对话预制体
    │   └── TextMesh Pro/          # TMP 字体与资源
    ├── Packages/                  # 包依赖（manifest.json 已提交）
    └── ProjectSettings/           # 工程设置（2022.3.62f1c1）
```

### 脚本导航

| 文件 | 行数 | 职责 |
|---|---|---|
| `script/click.cs` | 770 | 主控：点击经济循环、对话调度、场景跳转、存档触发；内含 `StringBigInt` |
| `script/DialogManager.cs` | 483 | CSV 解析与对话推进、选项按钮生成 |
| `script/DisplayController.cs` | 293 | 运行时构建 UI，实时数值展示 |
| `script/MountainHealthController.cs` | 265 | 山体耐久与血条、塌陷结算 |
| `script/SettingsUIController.cs` | 189 | 存档 / 读档 / 重置 / 导出四项设置操作 |
| `script/GameDataManager.cs` | 163 | 全局数据仓（单例 + PlayerPrefs 存取） |
| `script/BGMManager.cs` | 76 | 跨场景循环 BGM |
| `script/Scale.cs` | 61 | 点击反馈压缩动画（Animator Trigger） |
| `script/liangdu.cs` | 59 | 亮度滑条 → 相机背景色 |
| `script/SettingsManager.cs` | 53 | 设置面板开关（暂停 `Time.timeScale`） |
| `script/VillageClickHandler.cs` | 43 | 村落点击 → 切换关卡 |
| `script/AutoBindCameraToCanvas.cs` | 28 | Canvas 绑定主相机 |
| `script/tiaozhuan.cs` | 28 | 开始界面跳转 / 退出 |

### 场景流程

```
start  →  Level1（点击生产、攒资源）
       →  Level2（破山：山体耐久 + 血条）
       →  Level1（循环，下一座山）
       →  …第五座山塌陷 →  Ending
```

---

## 📂 项目文档

三份文档都是 Markdown，在 GitHub 里点开直接阅读，不需要下载。

| 文档 | 内容 |
| --- | --- |
| [📄 游戏设计文档](docs/game-design.md) | 玩法循环、资源经济、建筑、破山、关卡、剧情与 UI 设计（11 章） |
| [📄 团队协作文档](docs/teamwork.md) | 30 项任务拆分、5 个里程碑、分工表、风险对策 |
| [📄 项目总结报告](docs/project-summary.md) | 完成度盘点、技术实现总结、数据统计、团队复盘 |

## 👥 开发团队与分工

- **方炜杰**（组长 / 策划 / 程序）
  项目统筹与排期、玩法与数值设计、数据层与系统功能：`GameDataManager` 单例、`StringBigInt` 大数、CSV 对话系统、`PlayerPrefs` 存档
- **何俊豪**（主程序）
  工程架构、核心模块开发与系统功能实现、场景流程与关卡串联
- **李晓波、张尧钦**（程序）
  UI 交互开发、场景逻辑实现
- **姚俨逵、陈骏**（美术）
  游戏场景、角色、UI 及宣传海报绘制

> 开发流程：构思 → 原型 → 功能制作 → 测试 → 打包，任务拆分与排期见 [团队协作文档](docs/teamwork.md)。

## 🚀 环境与运行

| 项 | 说明 |
|---|---|
| Unity 版本 | **2022.3.62f1c1**（见 `ProjectSettings/ProjectVersion.txt`） |
| 依赖 | UGUI、TextMeshPro、2D Feature Set（`Packages/manifest.json` 已提交） |
| 平台 | Windows x64 |

### 从源码运行

1. 用 Unity Hub 添加 `愚公新传：移山志/` 目录，编辑器版本选 **2022.3.62f1c1**（其他 2022.3.x 也可，会提示升级）
2. 打开 `Assets/Scenes/start.unity`
3. 点 Play

### 下载与游玩

1. 前往 [Releases](https://github.com/nikon1koni/YuGongNewStory/releases) 下载最新版压缩包
2. 解压到**纯英文路径**（不要有中文、空格、特殊符号）
3. 双击可执行文件运行

> ⚠️ 仅支持 Windows 64 位；`exe`、`xxx_Data` 文件夹、`UnityPlayer.dll` 必须保持同级，不可拆分。

---

<p align="center">
  <sub>Made by 方炜杰 · 广州软件学院 · 数字媒体技术 2027 届</sub>
</p>
