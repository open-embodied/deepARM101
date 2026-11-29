<h1 align="center">DeepARM101</h1>

<h2 align="center">DeepARM101 —— HuggingFace LeRobot 标准开源主从机械臂（SO-ARM100/SO-ARM101 一比一复刻更名版）</h2>

<p align="center">
 <em><b>DeepARM101</b> 是 <a href="https://github.com/TheRobotStudio/SO-ARM100">Standard Open SO-100 &amp; SO-101 Arms</a>（TheRobotStudio × HuggingFace）的一比一复刻与更名版本。SO-ARM101 是 HuggingFace LeRobot 具身智能生态的参考硬件：一套约 $110-230 的 3D 打印 6 自由度主从机械臂（Leader 主臂 + Follower 从臂），采用 Feetech STS3215 总线舵机，与 LeRobot 库无缝集成，支持遥操作、数据采集、ACT/Diffusion Policy 模仿学习训练，是当前全球具身智能爱好者与研究者入门 Physical AI 的标准平台。本仓库完整保留原项目全部源文件（STL、STEP、MuJoCo 仿真模型、可选配件、文档），依据 Apache-2.0 许可证继续开源。</em>
</p>

| 项目 | 内容 |
|---|---|
| 原项目 | Standard Open SO-100 & SO-101 Arms（TheRobotStudio × HuggingFace） |
| 原仓库 | https://github.com/TheRobotStudio/SO-ARM100 |
| 官方文档 | https://huggingface.co/docs/lerobot/so101 |
| 本仓库 | https://github.com/open-embodied/deepARM101 |
| 许可证 | Apache-2.0 |
| 硬件核心 | Feetech STS3215 总线舵机（7.4V，齿轮比 1/345、1/191、1/147 三档） |
| 参考成本 | 单臂约 $110；主从一套约 $230（STL 自打印口径，详见 BOM） |
| 配套软件 | HuggingFace LeRobot（https://github.com/huggingface/lerobot ） |
| 引用 | Knight, Kooijmans, Cadene, Alibert, Aractingi, Aubakirova, Zouitine 等（2024），见 CITATION.cff |

---

## 📖 项目介绍

### 背景

SO-ARM100 由 TheRobotStudio 的 Rob Knight 与 HuggingFace LeRobot 团队（Remi Cadene 等）联合设计，目标是**为具身智能研究提供人人买得起的标准化硬件**。在它出现之前，机械臂模仿学习研究依赖 $30k 级别的商用臂（如 ViperX）；SO-ARM100 把"主从遥操作 + 数据采集 + ACT 训练"的完整闭环压缩到几百美元。SO-101 是其第二代：改进走线（内嵌线槽防断连）、简化装配（无需拆齿轮换向）、主臂电机升级。

如今 SO-ARM100/101 已成为 LeRobot 生态事实上的标准入门臂：HuggingFace 官方教程、Seeed Studio 具身智能入门课程（22 章）、全球高校课程都以它为教具，社区衍生出 LeKiwi 移动底盘、双臂平台等大量扩展。

### 硬件设计详解

| 部件 | 规格 |
|---|---|
| 自由度 | 6 + 夹爪（shoulder_pan / shoulder_lift / elbow_flex / wrist_flex / wrist_roll / gripper） |
| 舵机 | Feetech STS3215 串行总线舵机 7.4V |
| 减速比 | 从臂 5×1/345（大关节）+ 1/191；主臂含 1/147 高响应档 |
| 臂展 | 约 300mm，负载约 300-500g |
| 控制 | 每臂 1 块舵机驱动板（USB-C 连接电脑）， bus 协议串联 |
| 结构 | 全 3D 打印件（PLA+，层高 0.2/0.4mm，填充 15%） |
| 相机（可选） | 腕部 USB 相机 + 高位相机（LeRobot 数据采集标配） |

**主从（Leader-Follower）范式**是本项目的精髓：主臂电机反驱（低齿轮比、可手推），操作者手推主臂，从臂 1:1 跟随。这构成了数据采集的物理接口——数据质量由硬件直接保证。

### 仓库结构（一比一保留自 SO-ARM100）

```
deepARM101/
├── STL/            # 全部 3D 打印文件（按 SO100/SO101、主/从臂分类，已按打印床尺寸分组）
├── STEP/           # STEP 中性格式模型（可导入任意 CAD）
├── Simulation/     # MuJoCo 仿真模型（SO100/SO101 URDF+XML+mesh，onshape-to-robot 生成）
├── Software/       # 配套小工具
├── Optional/       # 可选配件：腕部相机支架（UVC/RealSense D405/D435/网络摄像头）、
│                   #   高位相机支架、加高主臂底座、柔性夹爪、4040 铝型材固定座、弹簧扳机等
├── Mini/           # SO-100 Mini 版（迷你臂）
├── media/          # 官方图片素材
├── docs/           # 文档 + 原英文 README（README_original_SOARM100_EN.md）
├── 3DPRINT.md      # 3D 打印参数指南
├── SO100.md        # SO-100（一代）文档
├── CHANGELOG.md    # 版本变更记录
├── CITATION.cff    # 学术引用文件
└── LICENSE         # Apache-2.0
```

### 配套生态

| 项目 | 用途 |
|---|---|
| huggingface/lerobot | 官方配套库：遥操作、数据录制、ACT/DP/π0 训练、真机部署 |
| TheRobotStudio/SO-ARM100 | 本项目原型（上游） |
| lerobot/robot-urdfs | SO-101 主/从臂 URDF（仿真） |
| Seeed SO-ARM 课程 | 22 章免费具身智能入门课（组装→模仿学习→GR00T VLA） |
| LeKiwi | 基于 SO 臂的移动操作平台扩展 |

---

## 🔬 深度分析

### 1. 为什么 SO-ARM101 成了具身智能的"标准实验动物"

- **成本临界点**：约 $230/套的价格让"实验室人手一套"成为可能，数据采集可以大规模并行；
- **标准化红利**：硬件统一 → 数据格式统一（LeRobotDataset）→ 模型可比、可复现，这是 SO-100/101 对领域的最大贡献；
- **软件协同设计**：硬件由 LeRobot 团队参与设计，舵机选型（STS3215 总线舵机、可反驱、可读力矩）完全为遥操作与学习服务，硬件-软件不是两层皮。

### 2. STS3215 舵机选型的精妙

STS3215 是本案的灵魂部件：串行总线（无需每关节一个控制板）、位置/速度/力矩可读、大减速比版本（1/345）自带足够保持力矩而小齿轮比版本（1/147）用于主臂保证"手感"。主从臂用同型号不同减速比实现角色差异，BOM 高度简化——这是成本压到 $100 的关键。

### 3. SO-100 → SO-101 的工程迭代

| 问题（SO-100） | SO-101 改进 |
|---|---|
| 走线外露易断 | 内嵌线槽，装配即布线 |
| 换向需拆齿轮 | 结构改进，免拆装 |
| 主臂电机手感差 | 主臂电机升级（1/147 高响应档） |
| 部分件强度不足 | 关键件加强 |

这个迭代过程本身就是开源硬件"快速发布-社区反馈-快速修正"模式的教科书案例。

### 4. 仿真就绪

`Simulation/` 目录提供 onshape-to-robot 自动生成的 MuJoCo 模型（URDF/XML+STL mesh），电机参数适配 LeRobot，可直接用于 Sim2Real 研究、策略预训练与教学演示。HuggingFace 还维护官方 URDF 数据集与 OpenUSD 版本。

---

## 🛠️ 复现方法（完整过程）

### 阶段 0：备料（BOM）

一套主从臂需要：STS3215 舵机（从臂 6+1：5×1/345 + 2×1/191；主臂含 1/147 高响应档，共约 12 个）、舵机驱动板 ×2、USB-C 线 ×2、5V 电源 ×2、桌面夹具 ×4、螺丝刀（#1 十字）。采购渠道见原 README 的 BOM 链接（美国/欧盟/中国均有），国内可直接买 Seeed 套件。

### 阶段 1：3D 打印

- 按 `STL/` 目录（已按打印床尺寸分类）打印 SO101 主/从臂全部零件；
- 参数：PLA+、0.4mm 喷嘴、层高 0.2mm（或 0.6mm 喷嘴/0.4mm 层高）、填充 15%；
- 详见 `3DPRINT.md`；无打印机可向 Seeed 等购买打印件套件（约 $35）。

### 阶段 2：舵机配置与装配

1. 装配前先用 Feetch 工具配置每个舵机 ID 与零位（官方 LeRobot 文档有逐电机指引）；
2. 按装配指南（https://huggingface.co/docs/lerobot/so101 ）组装从臂与主臂（SO-101 无需拆齿轮）；
3. 校准：LeRobot 提供 `so101-calibration` 流程，按引导把各关节摆到标记位即可。

### 阶段 3：LeRobot 软件栈

```bash
pip install lerobot
# 遥操作
python -m lerobot.teleoperate \
  --robot.type=so101_follower --port=/dev/ttyUSB0 \
  --teleop.type=so101_leader --teleop.port=/dev/ttyUSB1
# 相机（可选）：在命令中加入 --robot.cameras={...}
```

### 阶段 4：数据采集

```bash
python -m lerobot.record \
  --robot.type=so101_follower --teleop.type=so101_leader \
  --dataset.repo_id=<用户/数据集名> --dataset.num_episodes=50 \
  --dataset.fps=30
```

录制 HDF5/Parquet 格式数据集，自动上传 HuggingFace Hub。

### 阶段 5：训练与部署

```bash
# ACT 训练（亦可选 Diffusion Policy、pi0 等）
python -m lerobot.scripts.train \
  --dataset.repo_id=<数据集> --policy.type=act \
  --output_dir=outputs/act_so101
# 真机推理
python -m lerobot.record --policy.path=outputs/act_so101/... --robot.type=so101_follower
```

### 常见坑

- **舵机 ID 冲突**：同臂舵机 ID 必须唯一，主从臂可分网段/分端口；
- **校准漂移**：每次重新插拔后建议快速重校准；夹爪零位最易漂；
- **打印强度**：肩部大关节件建议 4-6 壁厚；层高过大会导致齿轮啮合不佳；
- **USB 供电不足**：舵机堵转时电流尖峰大，务必使用足功率电源；
- **主臂不可承力**：主臂减速比小，绝不能当从臂用，会损坏舵机。

---

## 🚀 研究前瞻

### 1. VLA 时代的标准执行端

SO-ARM101 已成为开源 VLA（如 LeRobot π0、Isaac GR00T 微调教程）的标准执行端。Seeed 课程第四阶段即以"SO-ARM 数据上微调 GR00T"结尾。未来"百元臂 + 云端 VLA"可能成为具身智能的标准实验范式。

### 2. 移动化与双臂化扩展

社区已衍生 LeKiwi（SO 臂 + 轮底盘移动操作）与双臂 SO 平台，把 SO-ARM101 作为"手"装入移动底盘与上层框架，复现 Mobile ALOHA 式任务的成本可压到 $2000 以内。

### 3. 数据规模化与联邦采集

低成本 + 标准化使"分布式数据采集"成为可能：全球社区各自采集、统一格式、汇总预训练。LeRobotDataset + HuggingFace Hub 已经具备该闭环的全部要素，跨机种跨环境的通用策略是下一个里程碑。

### 4. Sim2Real 与学习型控制

MuJoCo 官方模型 + URDF 就绪，可在仿真中大规模预训练（domain randomization）再迁移实机；舵机力矩可读的特性还支持学习型力控与前馈补偿研究。

### 5. 教育课程化

从 Seeed 22 章课程可见，"组装 → 遥操作 → 模仿学习 → VLA 微调"已成体系化教学路径。DeepARM101 保留全部原始文件，可直接作为高校具身智能课程的硬件教材配套仓库。

---

## 📜 许可与致谢

- 本项目为 **Standard Open SO-100 & SO-101 Arms**（https://github.com/TheRobotStudio/SO-ARM100 ）的一比一复刻与更名版本（DeepARM101）；
- 原始设计版权归 TheRobotStudio（Rob Knight）与 HuggingFace 团队所有，基于 **Apache-2.0** 许可证发布（引用格式见 `CITATION.cff`）；
- 本仓库以相同 Apache-2.0 许可证继续开源；
- 致谢 Rob Knight、Pepijn Kooijmans、Remi Cadene、Simon Alibert、Michel Aractingi、Dana Aubakirova、Adil Zouitine 等原作者，以及全球 LeRobot 社区。

## 🔗 相关链接

- LeRobot 官方教程：https://huggingface.co/docs/lerobot/so101
- LeRobot 仓库：https://github.com/huggingface/lerobot
- Robonine 装配与校准指南：https://robonine.com/docs/so-arm101/
- Seeed SO-ARM 具身智能课程：https://wiki.seeedstudio.com/cn/robotics/soarm_physical_ai_course_introduction
- 本项目：https://github.com/open-embodied/deepARM101
