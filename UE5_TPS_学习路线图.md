# UE5 TPS游戏Demo — 学习与开发全流程规划

> **项目定位：** 从零开始学习UE5引擎，以实际项目驱动，最终产出一个带有射击、动作、技能、敌人元素的TPS游戏Demo  
> **开发方式：** 蓝图为主 + 少量C++  
> **游戏类型：** 第三人称射击（TPS，类Gears of War风格）  
> **预计周期：** 1-2个月（紧凑节奏，约45天）  
> **学习者背景：** 有Unity引擎经验的游戏策划，目标方向为技术策划/战斗策划

---

## 目录

- [整体工作流程图](#整体工作流程图)
- [阶段一：引擎基础与环境搭建（第1-3天）](#阶段一引擎基础与环境搭建第1-3天)
- [阶段二：3C系统（第4-12天）](#阶段二3c系统第4-12天)
- [阶段三：战斗系统核心（第13-25天）](#阶段三战斗系统核心第13-25天)
- [阶段四：敌人AI系统（第26-35天）](#阶段四敌人ai系统第26-35天)
- [阶段五：系统整合与编辑器工具（第36-45天）](#阶段五系统整合与编辑器工具第36-45天)
- [项目文件夹结构建议](#项目文件夹结构建议)
- [关键建议与资源](#关键建议与资源)
- [Unity → UE5 概念对照表](#unity--ue5-概念对照表)

---

## 整体工作流程图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    UE5 TPS游戏Demo 学习开发流程                          │
└─────────────────────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────┐
  │  🟦 阶段一：引擎基础 (第1-3天)        │
  │                                      │
  │  Day1: 创建UE5项目 / 熟悉编辑器界面   │
  │           ↓                          │
  │  Day2: 关卡编辑基础 / BSP白盒搭建     │
  │           ↓                          │
  │  Day3: 蓝图入门 / 变量/函数/事件/调试  │
  └──────────────┬───────────────────────┘
                 ↓
  ┌──────────────────────────────────────┐
  │  🟩 阶段二：3C系统 (第4-12天)         │
  │                                      │
  │  Day4-5:  Character 角色系统          │
  │           ↓                          │
  │  Day6-7:  Camera 相机系统             │
  │           ↓                          │
  │  Day8-10: Control 射击控制系统        │
  │           ↓                          │
  │  Day11-12: 动画基础 ABP/状态机        │
  └──────────────┬───────────────────────┘
                 ↓
  ┌──────────────────────────────────────┐
  │  🟨 阶段三：战斗系统核心 (第13-25天)   │
  │                                      │
  │  Day13-15: GAS技能框架入门            │
  │           ↓                          │
  │  Day16-18: 技能实现(射击/闪避/近战等)  │
  │           ↓                          │
  │  Day19-21: 角色状态机系统             │
  │           ↓                          │
  │  Day22-25: 受击与伤害管线             │
  └──────────────┬───────────────────────┘
                 ↓
  ┌──────────────────────────────────────┐
  │  🟧 阶段四：敌人AI系统 (第26-35天)    │
  │                                      │
  │  Day26-28: AI基础 / 行为树 / 黑板     │
  │           ↓                          │
  │  Day29-31: 敌人类型设计与实现          │
  │           ↓                          │
  │  Day32-35: 敌人战斗系统完善            │
  └──────────────┬───────────────────────┘
                 ↓
  ┌──────────────────────────────────────┐
  │  🟥 阶段五：整合与工具 (第36-45天)     │
  │                                      │
  │  Day36-38: UI系统 / HUD              │
  │           ↓                          │
  │  Day39-41: 编辑器工具开发             │
  │           ↓                          │
  │  Day42-43: 关卡设计与组装             │
  │           ↓                          │
  │  Day44-45: 打磨与打包出Demo           │
  └──────────────────────────────────────┘
```

---

## 阶段一：引擎基础与环境搭建（第1-3天）

**目标：** 能自如操作UE5编辑器，理解UE与Unity的核心概念映射

### Day 1：创建项目，熟悉编辑器

- [ ] 使用Epic Games Launcher安装UE 5.3+
- [ ] 创建 **Third Person** 模板项目
- [ ] 熟悉编辑器核心面板：
  - **Viewport**（视口）→ 对应Unity的Scene窗口
  - **Outliner**（大纲）→ 对应Unity的Hierarchy
  - **Details**（细节）→ 对应Unity的Inspector
  - **Content Browser**（内容浏览器）→ 对应Unity的Project窗口
- [ ] 学习基本视口操作：导航、选择、变换
- [ ] 了解World Settings、Project Settings基本配置

### Day 2：关卡编辑基础，BSP白盒搭建

- [ ] 使用BSP Brush几何体搭建白盒测试关卡
- [ ] 包含元素：地面平台、掩体墙壁、高低差地形、楼梯/坡道
- [ ] 了解Static Mesh与BSP的区别
- [ ] 基础Material材质指定（用于区分区域）
- [ ] 基础光照：方向光、天空光、天空球

### Day 3：蓝图入门

- [ ] 创建第一个蓝图Actor
- [ ] 学习蓝图核心概念：
  - Event Graph（事件图表）
  - 变量类型：Bool、Int、Float、Vector、String
  - 函数（Function）与自定义事件（Custom Event）
  - 流程控制：Branch、ForLoop、Switch
- [ ] 调试方法：Print String、断点
- [ ] 理解 BeginPlay / Tick 事件（对应Unity的Start/Update）

### ✅ 阶段一里程碑

> 完成一个简单的白盒测试场地，包含平台、掩体、墙壁，能在其中以第三人称模板角色跑动。

---

## 阶段二：3C系统（第4-12天）

**目标：** 掌握TPS游戏的Character、Camera、Control核心系统，这是技术策划/战斗策划的核心功底。

### Day 4-5：Character（角色）

- [ ] 替换为自定义 `Character` 蓝图（基于 `ACharacter`）
- [ ] 学习 **Enhanced Input System**：
  - Input Action（输入动作）
  - Input Mapping Context（输入映射上下文）
- [ ] 实现基础移动：
  - WASD移动
  - 跳跃（Space）
  - 冲刺（Shift，修改MaxWalkSpeed）
  - 蹲伏（Ctrl）
- [ ] 深入理解 `CharacterMovementComponent` 参数调优：
  - 移动速度、加速度、摩擦力
  - 跳跃高度、空中控制
  - 重力设置

### Day 6-7：Camera（相机）

- [ ] `SpringArm`（弹簧臂）+ `Camera`（相机）组件配置
- [ ] TPS经典相机设置：
  - 右肩视角偏移（Socket Offset）
  - 相机与角色的距离（Target Arm Length）
- [ ] **瞄准模式切换**：
  - 按住右键进入瞄准：FOV收窄、相机靠近角色、准星出现
  - 松开右键恢复：FOV还原、相机回退
  - 使用Timeline/Lerp实现平滑过渡
- [ ] 相机碰撞检测（Probe Channel）
- [ ] Camera Lag（相机滞后）实现丝滑跟随

### Day 8-10：Control（射击控制系统）

- [ ] 创建武器Actor蓝图
- [ ] 武器挂载：通过Socket附加到角色骨骼手部
- [ ] **射击系统**：
  - `Line Trace By Channel`（射线检测）实现命中判定
  - 从相机中心发射射线（不是枪口）
  - 弹道散布（Spread）：站立/移动/瞄准不同精度
  - 后坐力（Recoil）：向上偏移 + 恢复
  - 开火间隔 / 射速控制
- [ ] **视觉反馈**：
  - 枪口闪光（Muzzle Flash）— Niagara粒子
  - 命中特效（Impact Effect）— 根据物理材质切换
  - 弹道轨迹（可选，Tracer）
- [ ] **弹药系统**：
  - 弹夹容量 / 当前弹药
  - 换弹逻辑 + 换弹时间

### Day 11-12：动画基础

- [ ] **Animation Blueprint（ABP）** 概念与创建
- [ ] **Blend Space**（混合空间）：
  - 2D Blend Space：Speed × Direction → Idle/Walk/Run
- [ ] **Aim Offset**：
  - 角色上半身跟随瞄准方向旋转
  - Pitch（仰俯）+ Yaw（偏航）
- [ ] **动画状态机**（AnimGraph State Machine）：
  - Locomotion → Jump Start → Jump Loop → Fall → Land
  - 各状态间过渡条件设置
- [ ] **Animation Montage**（动画蒙太奇）：
  - 射击动画播放
  - 换弹动画播放
  - 使用Slot和Montage Section

### ✅ 阶段二里程碑

> 角色能在白盒场景中自由移动，切换瞄准/非瞄准，射击有完整的视觉反馈（枪口闪光、命中特效），动画流畅过渡（跑动、跳跃、瞄准、射击）。

---

## 阶段三：战斗系统核心（第13-25天）

**目标：** 构建完整的战斗系统，这是战斗策划的灵魂部分，也是项目中技术含量最高的阶段。

### Day 13-15：GAS技能框架入门

**Gameplay Ability System（GAS）** 是UE5战斗系统的标准框架，技术策划/战斗策划必须掌握。

- [ ] 理解GAS五大核心概念：
  - **Gameplay Ability（GA）**：技能逻辑载体
  - **Gameplay Effect（GE）**：数值修改器（伤害/回复/Buff）
  - **Gameplay Tag**：标签标记系统
  - **Gameplay Attribute（GA）**：属性（血量/体力/弹药等）
  - **Gameplay Cue（GC）**：表现层（特效/音效触发）
- [ ] 配置 `AbilitySystemComponent`（**此处需要少量C++**）：
  - 创建C++基类角色，挂载ASC
  - 蓝图继承该C++基类
- [ ] 创建 `AttributeSet`（属性集）：
  - Health（生命值）、MaxHealth
  - Stamina（体力值）、MaxStamina
  - Ammo（弹药）
- [ ] 创建基础 `GameplayEffect`：
  - 伤害GE（Instant，减少Health）
  - 回复GE（Instant/Duration）
  - Buff GE（Duration，修改属性）
- [ ] 配置 `GameplayTag` 层级结构：
  ```
  State.Alive / State.Dead
  State.Aiming / State.Firing
  State.Dodging / State.Stunned
  Ability.Shoot / Ability.Dodge / Ability.Melee / Ability.Grenade
  Damage.Physical / Damage.Explosive
  Cooldown.Ability.Dodge / Cooldown.Ability.Grenade
  ```

### Day 16-18：技能实现

用 `GameplayAbility` 蓝图实现具体技能：

- [ ] **射击技能**：
  - 触发条件：瞄准中 + 按下开火键
  - 逻辑：射线检测 → 命中目标 → 应用伤害GE
  - 消耗弹药（Cost GE）
- [ ] **闪避翻滚**：
  - 触发条件：有足够体力 + 不在其他技能中
  - 逻辑：播放翻滚Montage + 位移曲线（Root Motion或AddMovementInput）
  - 无敌帧（i-frame）：通过GameplayTag临时免疫伤害
  - 消耗体力（Cost GE）+ 冷却（Cooldown GE）
- [ ] **近战攻击**：
  - 碰撞检测方式：前方扇形/球形Overlap检测
  - 连招系统：连招窗口（Montage Notify）→ 再次按键 → 下一段
  - 每段伤害不同（不同GE）
- [ ] **手雷投掷**：
  - 抛物线预测轨迹（Predict Projectile Path）
  - 投掷物Projectile Actor
  - 落地爆炸 → 范围伤害（Sphere Overlap + GE）
  - 冷却时间

### Day 19-21：角色状态机

- [ ] 设计角色战斗状态图：

```
                    ┌──────────┐
                    │   Idle   │◄──────────────────────┐
                    └────┬─────┘                       │
                         │ 移动输入                     │ 动画结束
                    ┌────▼─────┐      闪避键      ┌────┴─────┐
              ┌─────│Locomotion│───────────────►   │ Dodging  │
              │     └────┬─────┘                   └──────────┘
              │          │ 按住右键
              │     ┌────▼─────┐
              │     │  Aiming  │◄──── 停止开火
              │     └────┬─────┘
              │          │ 开火                 技能键
              │     ┌────▼─────┐          ┌──────────┐
              │     │  Firing  │          │  Skill   │
              │     └──────────┘          └──────────┘
              │
              │ 近战键            受击打断           HP≤0
         ┌────▼──────┐     ┌──────────┐     ┌──────────┐
         │MeleeAttack│     │ Stunned  │     │   Dead   │
         └───────────┘     └──────────┘     └──────────┘
          (可连招循环)       (自动恢复)
```

- [ ] 使用 **GameplayTag** 驱动状态管理：
  - 每个状态对应一组Tag
  - Tag互斥关系实现状态排斥
  - 例：`State.Dodging` 存在时，阻止 `Ability.Shoot` 激活
- [ ] 状态影响游戏性：
  - 影响移动速度（Aiming减速、Sprinting加速）
  - 影响可用操作（Stunned时不能做任何事）
  - 影响动画层级切换

### Day 22-25：受击与伤害管线

- [ ] **伤害计算完整流程**：
  ```
  攻击方发起攻击
    → 命中检测（射线/碰撞）
    → 创建伤害GE Spec（设置伤害值、来源、标签）
    → 应用到目标ASC
    → 目标AttributeSet处理数值变化
    → 触发 GameplayCue（表现反馈）
    → 检查HP≤0 → 死亡逻辑
  ```
- [ ] **受击反馈全套**：
  - 屏幕震动（Camera Shake）
  - 受击动画（Hit React Montage，根据方向播放不同动画）
  - 受击硬直（短暂禁止操作，通过Tag实现）
  - 击退位移（Launch Character 或添加Impulse）
  - 屏幕闪红/受击方向指示
- [ ] **Hit Stop（帧冻结）**：
  - 命中瞬间全局时间暂停0.05-0.1秒
  - 增强打击感与力量感
- [ ] **死亡系统**：
  - HP归零 → 播放死亡动画/切换Ragdoll布娃娃
  - 禁用碰撞与输入
  - 触发死亡结算逻辑

### ✅ 阶段三里程碑

> 角色拥有完整的战斗能力——射击、闪避翻滚、近战连招、手雷投掷，受击有强烈反馈（震屏、硬直、击退），状态间转换清晰合理，伤害管线完整。

---

## 阶段四：敌人AI系统（第26-35天）

**目标：** 创建有行为逻辑的敌人，理解UE5 AI框架。

### Day 26-28：AI基础

- [ ] 理解UE5 AI框架核心组件：
  - **AI Controller**：AI的大脑，控制Pawn
  - **Behavior Tree（行为树）**：决策逻辑
  - **Blackboard（黑板）**：AI的记忆/数据共享
- [ ] 学习行为树核心节点：
  - **Composite**：Selector（选择）/ Sequence（序列）
  - **Decorator**：条件判断（Blackboard Based Condition等）
  - **Service**：持续运行的后台服务（如更新目标距离）
  - **Task**：具体执行动作（MoveTo、Wait、自定义Task等）
- [ ] 实现基础AI行为：
  - 巡逻（Patrol）：在巡逻点之间移动
  - 发现玩家 → 追击 → 到达攻击距离 → 攻击
  - 丢失目标 → 返回巡逻
- [ ] **AI Perception System（AI感知系统）**：
  - 视觉感知（Sight）：视野范围、视野角度
  - 听觉感知（Hearing）：对射击声响应
  - 感知事件回调：OnTargetPerceptionUpdated

### Day 29-31：敌人类型设计与实现

| 敌人类型 | 行为模式 | 关键技术点 |
|---------|---------|-----------|
| **近战冲锋型** | 发现目标→冲刺接近→近战攻击→短暂后撤 | NavMesh寻路、攻击范围检测、冲刺速度曲线 |
| **远程射击型** | 发现目标→寻找掩体→探头射击→转移位置 | EQS（环境查询系统）、掩体选择、射击精度 |
| **精英型** | 多阶段行为、技能组合、强化攻击 | 复合行为树、阶段切换（血量阈值）、多种攻击模式 |

- [ ] 为每种敌人创建独立的行为树
- [ ] 使用 **NavMesh**（导航网格）实现寻路：
  - 在关卡中放置NavMeshBoundsVolume
  - 确保白盒关卡可以正确导航
- [ ] （可选）学习 **EQS（Environment Query System）**：
  - 查询周围掩体位置
  - 查询最佳射击位置

### Day 32-35：敌人战斗系统完善

- [ ] 敌人接入GAS系统：
  - 敌人拥有AttributeSet（HP）
  - 敌人能受到玩家伤害GE
  - 敌人受击反馈（Hit React动画、击退）
  - 敌人死亡（死亡动画/Ragdoll、从AI Controller释放）
- [ ] 敌人攻击能力：
  - 近战敌人：靠近后播放攻击动画，碰撞检测伤害
  - 远程敌人：向玩家发射投射物（Projectile）
- [ ] **仇恨/索敌/脱战逻辑**：
  - 仇恨值（Threat）管理
  - 超出追击范围 → 脱战返回
  - 多目标优先级（距离、仇恨值权重）
- [ ] **敌人状态机**（结构类似角色状态机）：
  - Idle → Patrol → Alert → Chase → Attack → Stunned → Dead
- [ ] **敌人生成器（Spawner）**：
  - 波次（Wave）生成逻辑
  - 每波敌人数量、类型配置
  - 波次间歇时间
  - 全部清除后触发下一波

### ✅ 阶段四里程碑

> 至少2种不同行为模式的敌人能在场景中巡逻、感知玩家、发起攻击，被击杀后有完整死亡表现。波次系统可以持续产生战斗。

---

## 阶段五：系统整合与编辑器工具（第36-45天）

**目标：** 完善所有系统，制作编辑器工具（技术策划加分项），打包最终Demo。

### Day 36-38：UI系统

- [ ] 学习 **UMG（Unreal Motion Graphics）** 基础
- [ ] 创建HUD Widget蓝图，包含：
  - 玩家血条 / 体力条
  - 弹药显示（当前弹夹 / 总弹药）
  - 技能冷却图标（CD转圈效果）
  - 准星（Crosshair）：根据状态变化大小
- [ ] **敌人头顶血条**：
  - Widget Component附加到敌人
  - 面向摄像机（Screen Space或始终面对相机）
- [ ] **伤害飘字（Damage Number）**：
  - 生成浮动文字Widget
  - 动画：上浮 + 渐隐
  - 暴击/普通不同样式
- [ ] **其他UI**：
  - 简单暂停菜单
  - 死亡画面 / 重新开始
  - 波次提示（"Wave 3 Incoming!"）

### Day 39-41：编辑器工具开发 —— 技术策划核心能力

- [ ] **DataTable（数据表）**：
  - 创建武器数据表（伤害、射速、弹夹容量、散布范围等）
  - 创建敌人配置表（血量、速度、攻击力、行为类型等）
  - 创建技能参数表（伤害、冷却、消耗、范围等）
  - 运行时从DataTable读取数据初始化
- [ ] **DataAsset（数据资产）**：
  - 为武器/技能创建DataAsset类
  - 方便设计师在编辑器中直观配置
- [ ] **Blueprint Function Library（蓝图函数库）**（少量C++）：
  - 封装通用工具函数
  - 暴露为蓝图可调用节点
  - 例：计算散布角度、获取方向向量、范围检测等
- [ ] **Editor Utility Widget（编辑器工具Widget）**：
  - 制作简易的**敌人波次编辑器**
  - 可在编辑器中可视化配置：每波敌人数量、类型、生成点、间隔
  - 保存配置到DataTable/DataAsset
- [ ] （可选）**自定义蓝图节点**：
  - 将常用复杂逻辑封装为一个蓝图节点
  - 让设计师（或未来的自己）更方便使用

### Day 42-43：关卡设计与组装

- [ ] 将白盒关卡升级美化：
  - 使用 **Quixel Megascans** 免费资产替换白盒
  - 基础光照与后处理调整
- [ ] 关卡内容组装：
  - 布置敌人Spawner和巡逻路径
  - 放置弹药/血包拾取物
  - 设置触发器（Trigger Volume）推进流程
- [ ] **关卡流程设计**：
  ```
  玩家出生 → 教学区域（基础操作提示）
    → 第一波战斗（近战敌人为主，熟悉射击）
    → 第二波战斗（远程+近战混合）
    → 第三波战斗（加入精英敌人）
    → Boss/强化精英 → 击杀 → 结算画面
  ```
- [ ] （可选）**Level Sequence** 制作简单过场动画

### Day 44-45：打磨与打包

- [ ] **射击手感调优**：
  - 后坐力曲线微调
  - 镜头抖动参数
  - 命中反馈力度
  - 开火节奏感
- [ ] **音效集成**：
  - 射击音效（开火、命中、空仓）
  - 角色音效（脚步、受击、死亡、翻滚）
  - 敌人音效（发现玩家吼叫、攻击、死亡）
  - 环境音（背景音乐、氛围音效）
- [ ] **Niagara特效完善**：
  - 枪口火焰优化
  - 命中火花/血雾
  - 爆炸效果（手雷）
  - 受击方向指示特效
- [ ] **打包测试**：
  - Packaging Settings配置
  - 打包为Windows可执行文件
  - 测试、修复Bug
  - 完成Demo！🎉

### ✅ 阶段五里程碑

> 一个可玩的TPS战斗Demo，有完整的射击/技能/敌人体验，配有数据驱动的编辑器工具，可以打包分享。

---

## 项目文件夹结构建议

当你创建UE5项目后，建议在 `Content` 目录下按以下结构组织资产：

```
Content/
├── Blueprints/
│   ├── Characters/        # 玩家角色蓝图
│   ├── Enemies/           # 敌人蓝图
│   ├── Weapons/           # 武器蓝图
│   ├── Abilities/         # GAS技能蓝图
│   ├── AI/                # 行为树、AIController、EQS
│   └── Core/              # GameMode, GameInstance, PlayerController等
├── Animations/
│   ├── Player/            # 玩家动画资产（ABP、BlendSpace、Montage）
│   └── Enemies/           # 敌人动画资产
├── Data/
│   ├── DataTables/        # 数据表（武器、敌人、技能配置）
│   └── DataAssets/        # 数据资产
├── Effects/
│   ├── Niagara/           # Niagara粒子特效
│   └── Materials/         # 特效材质
├── UI/
│   └── Widgets/           # UMG Widget蓝图（HUD、菜单等）
├── Maps/
│   ├── TestMap/           # 白盒测试关卡
│   └── MainLevel/         # 正式关卡
├── Audio/
│   ├── SFX/               # 音效
│   └── Music/             # 音乐
├── Input/                 # Enhanced Input资产（IA、IMC）
└── EditorTools/           # 编辑器工具Widget
```

---

## 关键建议与资源

### 资产来源（不要自己做美术）

| 资源 | 用途 | 说明 |
|------|------|------|
| **Mixamo** | 角色模型 + 动画 | 免费，Adobe账号即可，支持FBX导出到UE |
| **UE Marketplace 每月免费** | 各类资产 | 每月Epic赠送免费资产，积累起来很丰富 |
| **Quixel Megascans** | 场景环境资产 | UE用户免费，高质量照片级扫描资产 |
| **Kenney.nl** | 简单原型资产 | 免费CC0资产，适合快速原型 |
| **Freesound.org** | 音效 | 免费音效库 |

### GAS学习重点提示

GAS是UE5战斗系统的标准框架，也是学习曲线最陡的部分：

1. **前期理解概念可能较慢**，这是正常的，不要着急
2. **先理解GA + GE + Tag的三角关系**，这是GAS的核心
3. 蓝图能做大部分GAS逻辑，只有ASC初始化和AttributeSet需要C++
4. 推荐参考：Epic官方 **ActionRPG** 示例项目

### 少量C++使用场景

作为"蓝图为主+少量C++"的路线，C++主要用在：

- GAS的 `AbilitySystemComponent` 初始化配置
- `AttributeSet` 属性定义
- `Blueprint Function Library` 工具函数
- 性能敏感的计算逻辑（如有需要）

**你不需要精通C++**，只需要能读懂、能做简单修改即可。

---

## Unity → UE5 概念对照表

| Unity概念 | UE5对应概念 | 备注 |
|-----------|------------|------|
| GameObject | **Actor** | UE中一切可放置到场景的实体 |
| Component | **Component** | 几乎完全一致的组件化设计 |
| Prefab | **Blueprint Class** | UE蓝图比Prefab更强大，包含逻辑 |
| MonoBehaviour | **ActorComponent / 蓝图EventGraph** | 挂载脚本逻辑 |
| ScriptableObject | **DataAsset** | 数据容器 |
| Animator Controller | **Animation Blueprint (ABP)** | UE的ABP功能更强大 |
| Animator State Machine | **AnimGraph State Machine** | 概念类似 |
| Animation Clip | **Animation Sequence** | 单个动画片段 |
| Blend Tree | **Blend Space** | 混合动画 |
| C# Script | **Blueprint / C++** | 蓝图是可视化脚本 |
| NavMeshAgent | **AI Controller + NavMesh** | UE将AI控制分离出来 |
| Behavior Designer | **Behavior Tree** | UE内置行为树 |
| Canvas / UGUI | **UMG Widget** | UE的UI系统 |
| Input System | **Enhanced Input System** | UE5新输入系统 |
| Physics.Raycast | **Line Trace** | 射线检测 |
| Coroutine | **Latent Action / Delay / Timeline** | 异步逻辑方式不同 |
| SceneManager | **Level Streaming / Open Level** | 关卡管理 |
| PlayerPrefs | **SaveGame** | 存储系统 |

---

## 每日学习建议

1. **每天开发前**：明确今天的具体目标（参考上面的日程）
2. **每天开发后**：记录遇到的问题和解决方案
3. **遇到卡点**：先查UE官方文档，再搜社区，最后问AI
4. **版本管理**：使用Git进行版本控制，每完成一个小功能就提交
5. **定期测试**：每完成一个阶段就充分测试，不要堆积Bug

---

> 📅 **预计开始日期：** ________  
> 📅 **预计完成日期：** ________  
> 📌 **当前进度：** 阶段 __ / 5

---

*本文档由学习规划工具生成，可根据实际进度灵活调整各阶段时间分配。*
