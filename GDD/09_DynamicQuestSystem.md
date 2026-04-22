# 09 · 动态任务生成系统

> **所属**：《道途》GDD 子系统文档
> **版本**：v0.1.0-alpha
> **最后更新**：2026-04-22
> **前置阅读**：`08_ReincarnationSystem.md`（轮回世界状态）、`03_ExplorationSystem.md`（探索/奇遇）、`04_SocialSystem.md`（社交/NPC）、`07_EndgameSystem.md`（终局内容）

---

## 设计哲学：为什么必须是动态的

### 核心矛盾

```
传统修仙游戏的固定任务 × 道途的轮回世界 = 完全不兼容

  固定任务: "去北山猎杀妖狼群，回报: 灵石×50"
  
  轮世 #1 后的世界:
    → 你把北山妖狼杀光了（唯一Boss已死，生态改变）
    → 任务发布者可能已经死了 / 转世 / 恨你
    
  轮世 #2 后的世界:
    → 北山变成了湖泊（上一世天劫改了地形）
    → 原来的"妖狼"位置现在住着水生妖兽
    
  轮世 #3 后的世界:
    → 你的功法流传到这里，当地人用你的剑法训练护卫
    → 原本的任务发布者宗门现在是你的功法传承地
  
  结论: 同一个固定任务文本在三周目里面对的是三个完全不同的现实
        固定任务 = 用昨天的报纸包明天的雨
```

### 动态任务系统的承诺

> **每一个生成的任务都必须是：**
> - **基于当前真实世界状态的** —— 不是从池子里随机抽一条
> - **与玩家历史有关的** —— 轮世遗产必须影响可用任务
> - **有意义的选择** —— 不是"去A杀B回来领C"
> - **有叙事质感的** —— 程序化生成不代表干瘪模板文

---

## 1. 架构总览

### 1.1 三层生成模型

```
┌─────────────────────────────────────────────────────────┐
│                   动态任务生成引擎                        │
│                                                         │
│   ┌──────────┐    ┌──────────────┐    ┌──────────────┐ │
│   │ 世界状态  │───▶│ 机会检测层    │───▶│ 任务组装层    │ │
│   │ 数据库    │    │ (有什么可做?) │    │ (具体怎么做?) │ │
│   └──────────┘    └──────┬───────┘    └──────┬───────┘ │
│                          │                    │         │
│   ┌──────────┐           ▼                    ▼         │
│   │ 任务模板  │    ┌──────────────┐    ┌──────────────┐│
│   │ 库(500+)  │◀───│ 约束过滤层    │    │ 叙事渲染层    ││
│   └──────────┘    │ (排除不可能的) │    │ (变成玩家看到的)││
│                    └──────────────┘    └──────────────┘│
│                                                         │
│   ┌──────────┐                                       │
│   │ AI 增强   │ ◀── 仅在叙事渲染层和特殊任务类型中使用    │
│   │ (可选)    │                                      │
│   └──────────┘                                      │
└─────────────────────────────────────────────────────────┘
```

### 1.2 数据流

```yaml
输入:
  - 当前世界状态快照 (WorldState)
  - 玩家当前状态 (PlayerState)
  - 玩家轮世历史摘要 (ReincarnationHistory)
  - 已完成任务日志 (CompletedQuests)
  - 当前活跃任务列表 (ActiveQuests)

处理流程:
  Step 1 - 扫描: 遍历世界状态，标记所有"潜在任务触发点"
  Step 2 - 匹配: 将触发点与任务模板库进行匹配
  Step 3 - 过滤: 排除与已完成任务重复的、难度不匹配的、逻辑矛盾的
  Step 4 - 排序: 按优先级/相关性/紧迫性排序
  Step 5 - 组装: 选出 Top N 个候选，填充参数
  Step 6 - 渲染: 生成任务描述、对话、奖励
  Step 7 - 投放: 放入任务板 / NPC对话 / 世界事件

输出:
  - 可接取任务列表（每个都是独一无二的实例）
```

---

## 2. 世界状态数据库

### 2.1 这是动态任务的根基

没有结构化的世界状态，就不可能有有意义的动态任务。`08_ReincarnationSystem.md` 定义了世界演化的输出——这里定义如何将其转化为 **机器可读的状态数据库**。

```yaml
WorldState 数据结构 (简化):

  regions:                                    # 区域数据
    - id: "north_mountain"
      name: "北山"
      current_biome: "lake"                  # 当前地貌（可能被改变了）
      original_biome: "mountain"              # 初始地貌
      spirit_density: 0.8                     # 灵气浓度
      danger_level: 3                         # 危险等级 1-10
      dominant_faction: "azure_gate"          # 控制势力
      notable_events:                         # 历史事件记录
        - {type: "tribulation", era: 1, cause: "player"}
        - {type: "ecological_shift", era: 1, detail: "wolf_extinction"}
      available_resources:                    # 当前可用资源
        - {type: "spirit_ore", abundance: "scarce", reason: "depleted_era1"}
        - {type: "water_spirit_beast", abundance: "common", reason: "new_ecology"}
      connections: ["eastern_forest", "northern_tundra"]  # 相邻区域
      
  factions:                                   # 势力数据
    - id: "azure_gate"
      name: "青云门"
      power_level: 7                          # 1-10
      player_relation: 85                     # 玩家关系 -100~100
      ancestor_relation: 60                   # 与玩家前世的关系
      internal_state: "split_faction"         # 内部状态
      known_techniques:                       # 该势力掌握的技术
        - {id: "flowing_light_sword", variant: "orthodox", quality: 5}
        - {id: "flowing_light_sword", variant: "assassin", quality: 4, source: "dark_moon"}
      notable_figures:                        # 关键人物
        - {id: "sect_leader_zhang", role: "leader", attitude: "friendly"}
        - {id: "elder_li_reformist", role: "elder", attitude: "neutral", faction: "reformist"}

  npcs:                                       # 关键NPC
    - id: "village_head_wang"
      name: "王村长"
      location: "peaceful_valley"
      role: "quest_giver"
      attitude_toward_player: 30              # 当前态度
      attitude_toward_ancestor: 70            # 对前世的记忆/态度
      memory_fragments:                       # 可触发的记忆片段
        - {trigger: "mention_sword_style", content: "先祖说过..."}
      personal_goals:                         # NPC自己的目标
        - {type: "protect_village", priority: "high"}
        - {type: "find_lost_daughter", priority: "medium", status: "active"}
        
  creatures:                                  # 生物/怪物数据
    - id: "north_mountain_wolves"
      original_species: "spirit_wolf"
      current_status: "extinct"               # 灭绝！
      extinction_cause: "era1_player_overhunt"
      descendant_species: "north_lake_water_serpent"  # 生态位替代者
      last_seen_era: 1
      
  items_artifacts:                            # 特殊物品
    - id: "ancestral_sword_fragment"
      type: "heritage_item"
      origin_era: 1
      owner_history: ["player_era1"] -> ["lost"] -> ["hidden_in_cave"]
      current_location: "unknown"             # 可能需要被发现
      associated_quest_potential: ["recovery", "legacy"]
      
  ongoing_world_events:                       # 全局进行中的事件
    - id: "azure_gate_succession_crisis"
      type: "faction_internal_conflict"
      intensity: 7
      player_relevance: "high"                # 与玩家的关联度
      potential_outcomes: [...]               # 可能的发展方向
```

### 2.2 状态数据的来源

```yaml
数据不是凭空产生的——每一项都有明确的来源：

  来自基础游戏设定 (~30%):
    - 地形/区域初始数据
    - 基础势力/生物/NPC 数据
    - 物品/资源基础信息

  来自轮世演化引擎 (~50%):
    - 08_ReincarnationSystem §3 的演化结果
    - Boss存活状态、地理改变、势力兴衰
    - 功法传播状态、名声分布

  来自当前周目的实时变化 (~20%):
    - 玩家的行为（杀戮/交易/结盟）
    - 其他势力的自主行动
    - 随机事件的影响
```

---

## 3. 机会检测层 —— "这个世界现在需要什么？"

### 3.1 机会类型分类

```yaml
机会 = 世界中存在的"不平衡"或"需求"

机会来源类别:

  A类 - 世界失衡 (World Imbalance):
    - 某区域危险等级异常（怪物泛滥/资源枯竭）
    - 某势力实力悬殊（一家独大/即将覆灭）
    - 某种资源极度稀缺或过剩
    - 生态系统异常（某物种灭绝导致连锁反应）
    
  B类 - 个人需求 (Personal Need):
    - NPC有未完成的目标/愿望
    - 某人有困难需要帮助
    - 某人想找人帮忙做一件自己做不到的事
    - 某人在寻找某人/某物
    
  C类 - 因果涟漪 (Karmic Ripple):
    - 玩家前世的行为在当世产生了后果
    - 前世的恩怨需要在今生了结
    - 前世的承诺/约定到了兑现的时间
    - 前世的遗物/传承等待被发现
    
  D类 - 势态发展 (Dynamic Event):
    - 两个势力之间关系变化（即将开战/正在谈判）
    - 天象异变即将发生
    - 秘境即将开启/关闭
    - 特殊节日/集会/大典
    
  E类 - 玩家驱动 (Player Triggered):
    - 玩家到达新区域（触发该区域的本地机会）
    - 玩家达到新境界（解锁新的机会层级）
    - 玩家做出了某个选择（产生新的因果线）
    - 玩家获得了关键物品（引发相关线索）
```

### 3.2 机会检测算法

```yaml
每次需要生成任务时（定时刷新 / 触发刷新）:

  机会检测函数:
  
    function detectOpportunities(worldState, playerState, history):
      opportunities = []
      
      // === A类: 世界失衡检测 ===
      for region in worldState.regions:
        if region.danger_level > threshold_high:
          opportunities.add({
            type: "region_danger",
            target: region,
            urgency: region.danger_level,
            source_type: "world_imbalance"
          })
        if hasResourceCrisis(region):
          opportunities.add({...})
          
      // === B类: 个人需求检测 ===
      for npc in worldState.npcs:
        for goal in npc.personal_goals:
          if goal.status == "active" && isNearby(npc, player):
            // 不是所有NPC的目标都暴露给玩家
            if canDiscoverGoal(player, npc, goal):
              opportunities.add({
                type: "personal_need",
                requester: npc,
                goal: goal,
                discoverability: calcDiscoverability(player, npc, goal)
              })
              
      // === C类: 因果涟漪检测 ===
      karmicRipples = history.getActiveRipples(currentEraOffset)
      for ripple in karmicRipples:
        if ripple.isMature():  // 到了该触发的时候
          opportunities.add({
            type: "karmic",
            ripple: ripple,
            urgency: ripple.urgency,
            emotional_weight: ripple.emotionalWeight
          })
          
      // === D类: 势态发展检测 ===
      for event in worldState.ongoing_events:
        if event.player_relevance != "none":
          opportunities.add({
            type: "world_event",
            event: event,
            participation_modes: event.getAvailableRoles(player)
          })
          
      return rankOpportunities(opportunities, playerState, history)
```

### 3.3 机会示例（基于同一世界的不同时间点）

```yaml
同一个世界在不同阶段会检测到完全不同的机会集:

  === 游戏初期 (炼气期, 刚进入世界) ===
  
  检测到的机会:
  1. [B类] 村长的女儿失踪了 (个人需求, 发现率: 高)
     → 村子就在出生点附近，容易发现
     
  2. [A类] 东林灵兽活动异常频繁 (世界失衡, 紧迫: 低)
     → 有传言但不紧急
     
  3. [C类] 你总觉得这个玉佩... (因果涟漪, 情感权重: 中)
     → 前世遗物在你身上但你不知道
     
  生成的任务:
  - "寻人: 小翠的去向" (主线引导任务)
  - "东林异动: 去看看怎么回事" (探索引导)

  === 游戏中期 (筑基期, 有了一定实力) ===
  
  新增检测到的机会:
  4. [D类] 青云门内部分歧公开化 (势态发展)
     → 你之前帮过他们一个小忙，现在被卷入
     
  5. [C类] 一位老者盯着你的剑看了很久 (因果涟漪)
     → 他认出了你前世用的剑法
     
  6. [A类] 北湖出现水怪袭击渔民 (世界失衡)
     → 这是你前世造成的生态改变的后果!
     
  7. [B类] 丹塔急需一批冰心莲原料 (个人需求)
     → 北境丹师公会发布的高价值委托

  === 游戏后期 (金丹期, 名声渐起) ===
  
  更深层的的机会浮现:
  8. [C类] 暗月宫的杀手已经在跟踪你三天了 (因果涟漪)
     → 前世血洗血煞教的后果终于来了
     
  9. [D类] 三大宗门将在天枢峰举行"论道大会" (势态发展)
     → 你收到了邀请函...以及一封匿名警告信
     
  10. [E类] 你的本命飞剑开始自行震动 (玩家驱动)
      → 它感应到了同源的力量（你前世埋下的另一把剑?）

  === 每个机会都会被匹配到一个或多个合适的任务模板
```

---

## 4. 任务模板库 —— "任务的基本形态"

### 4.1 模板设计原则

```yaml
任务模板 ≠ 固定任务文本
任务模板 = 参数化的任务骨架

  固定任务（坏）:
    Title: "清除北山妖狼"
    Description: "北山的妖狼最近很嚣张，去杀10只回来。"
    Target: kill 10 spirit_wolf
    Reward: spirit_stone x50
    
  任务模板（好）:
    TemplateId: "THREAT_ELIMINATION"
    Parameters:
      threat_source: {type: "entity_ref"}        # 威胁来源（引用世界状态中的实体）
      location: {type: "region_ref"}             # 发生地点
      requester: {type: "npc_ref"}               # 发布者
      urgency: {type: "enum", values: [low/medium/high/critical]}
      root_cause: {type: "enum", values: [natural/overflow/karmic/artificial]}
      scale: {type: "enum", values: [small/medium/large/catastrophic]}
    NarrativeVariants:
      - 条件: root_cause == "karmic"
        描述模板: "{requester}面色凝重:'{threat_source}的出现...怕是因过去的某些事'"
      - 条件: root_cause == "natural"
        描述模板: "{requester}叹气道:'{location}最近{threat_source}肆虐...'"
      - 条件: requester.relation_with_player > 60
        描述模板: "{requester}信任地看着你:'这事我只托付给你...'"
    SuccessConditions: [...]
    FailureConditions: [...]
    Consequences: [...]                           # 影响世界状态
```

### 4.2 核心模板分类

#### 类别一：战斗型 (Combat Templates)

| 模板ID | 名称 | 参数 | 典型场景 |
|--------|------|------|----------|
| `THREAT_ELIMINATION` | 威胁清除 | 威胁实体+地点+规模+根因 | 清除某地的怪物/邪修/祸害 |
| `BOSS_HUNT` | 目标狩猎 | Boss引用+前置条件+协助选项 | 猎杀特定强敌 |
| `DEFENSE_HOLD` | 据点防守 | 地点+攻击波次+盟友列表 | 保护某地不被攻破 |
| `ASSAULT_BREACH` | 强攻突破 | 目标地点+防御强度+潜入选项 | 攻入敌方据点 |
| `DUEL_CHAMPION` | 代表决战 | 对手引用+规则/限制+观众效应 | 代表势力出战 |
| `PURSUIT_TRACK` | 追踪猎物 | 目标+踪迹线索+时间压力 | 追捕逃跑的目标 |

#### 类别二：探索型 (Exploration Templates)

| 模板ID | 名称 | 参数 | 典型场景 |
|--------|------|------|----------|
| `REGION_SURVEY` | 区域勘察 | 目标区域+关注点列表+危险评估 | 探查未知区域 |
| `RUIN_EXCAVATE` | 遗迹发掘 | 废墟引用+预期产出+守护机制 | 发掘上古遗迹 |
| `SECRET_UNCOVER` | 隐藏发现 | 线索链+隐藏内容+揭示方式 | 发现秘密地点/物品 |
| `PATH_FIND` | 路径开辟 | 起点+终点+障碍类型+可选路线 | 开辟新的通行路线 |
| `ECO_INVESTIGATE` | 生态调查 | 异常现象+原因推测+解决选项 | 调查生态异常 |

#### 类别三：社交型 (Social Templates)

| 模板ID | 名称 | 参数 | 典型场景 |
|--------|------|------|----------|
| `FACTION_JOIN` | 势力加入 | 势力引用+入门考验+派系选择 | 加入某个组织 |
| `DIPLOMACY_MEDIATE` | 外交调解 | 冲突双方+调解筹码+可能的失败 | 调停两方矛盾 |
| `INFORMATION_TRADE` | 情报交换 | 己方情报+对方需求+可信度 | 获取/出售情报 |
| `RELATION_REPAIR` | 关系修复 | 目标NPC+伤害原因+修复方式 | 修复破裂的关系 |
| `RECRUIT_CONVINCE` | 招募说服 | 目标角色+动机分析+说服策略 | 说服某人加入/合作 |
| `IDENTITY_HIDE` | 身份掩饰 | 掩饰对象+怀疑程度+暴露风险 | 隐藏真实身份 |

#### 类别四：制作/收集型 (Craft/Gather Templates)

| 模板ID | 名称 | 参数 | 典型场景 |
|--------|------|------|----------|
| `RESOURCE_ACQUIRE` | 资源获取 | 目标资源+获取方式+稀缺度 | 获取特定材料 |
| `CRAFT_COMMISSION` | 制作委托 | 目标物品+技术要求+材料来源 | 为某人打造物品 |
| `ALCHEMY_REFINE` | 炼制挑战 | 目标丹药+难度+变数因素 | 炼制特定丹药 |
| `FORMATION_SETUP` | 阵法布设 | 目标阵法+环境要求+维护需求 | 布设/修复阵法 |

#### 类别五：因果/轮回型 (Karmic/Reincarnation Templates) ⭐

这是最核心的差异化模板类型：

| 模板ID | 名称 | 参数 | 典型场景 |
|--------|------|------|----------|
| `DEBT_SETTLE` | 恩怨了结 | 前世行为引用+当世后果+了结方式 | 了结前世留下的恩怨 |
| `PROMISE_FULFILL` | 承诺兑现 | 前世约定+兑现条件+对方现状 | 履行前世的诺言 |
| `LEGACY_DISCOVER` | 遗产发现 | 前世遗留物+藏匿位置+发现条件 | 发现自己前世留下的东西 |
| `HEIR_ENCOUNTER` | 后人相遇 | 前世关联人后代+关系继承+互动模式 | 遇到前世亲友/敌人的后人 |
| `REPUTATION_FACE` | 名声应对 | 前世名声+当世解读+应对方式 | 应对前世名声带来的影响 |
| `MEMORY_RECOVER` | 记忆找回 | 前世记忆片段+恢复条件+情感重量 | 找回前世的记忆 |
| `REGRET_REDO` | 遗憾重做 | 前世失败/遗憾+重做机会+不同路径 | 以不同的方式重新面对过去的选择 |
| `LINEAGE_CONTINUE` | 传承延续 | 前世建立的体系+当世状态+发展方向 | 继承/重建前世的事业 |

#### 类别六：悟道/修行型 (Cultivation Templates)

| 模板ID | 名称 | 参数 | 典型场景 |
|--------|------|------|----------|
| `INSIGHT_SEEK` | 寻找感悟 | 感悟主题+圣地位置+触发条件 | 寻找悟道契机 |
| `TECHNIQUE_LEARN` | 功法习得 | 目标功法+学习条件+教学者 | 学习新的功法 |
| `BREAKTHROUGH_PREP` | 突破准备 | 目标境界+所需条件+准备方式 | 准备境界突破 |
| `TRIBULATION_FACE` | 面对天劫 | 天劫类型+准备程度+特殊变数 | 经历天劫考验 |
| `HEART_DEMON_CONFRONT` | 心魔对决 | 心魔类型+触发条件+化解方式 | 直面并化解心魔 |

### 4.3 模板数量规划

```yaml
模板库规模目标:

  Phase 1 (首发): 200+ 模板
    - 每种类别 25-40 个
    - 足够支撑首发的所有内容
    - 重点打磨因果/轮回类模板 (至少 20 个)
    
  Phase 2 (首发后3个月): 350+ 模板
    - 新增更多细分场景
    - 增加更多跨模板组合（复合任务）
    
  Phase 3 (长期): 500+ 模板
    - 覆盖几乎所有合理场景
    - 开始引入 AI 辅助的新模板自动生成

  注意: 模板数量不等于任务数量
  一个模板 × 不同的参数组合 = 数百种不同的任务体验
  200 个模板 × 平均每个 15 个参数位 × 每位平均 5 种取值
  = 理论上亿级别的组合空间（实际受限于世界状态的真实可能性）
```

---

## 5. 任务组装层 —— "从机会到完整任务"

### 5.1 组装流程

```yaml
assembleQuest(opportunity, template, worldState, playerState, history):

  // Step 1: 参数绑定
  // 将模板的参数槽位填入具体的值
  
  boundParams = {}
  for param in template.parameters:
    value = resolveParam(param, opportunity, worldState, playerState, history)
    boundParams[param.name] = value
    
    // 例: THREAT_ELIMINATION 模板的 threat_source 参数
    // 如果 opportunity 是 "北湖水怪泛滥"
    // → threat_source = worldState.creatures["north_lake_water_serpent"]
    // → 这个值包含了怪物的完整属性（由生态演变决定）

  // Step 2: 成功/失败条件具象化
  successConditions = instantiate(template.successConditions, boundParams)
  failureConditions = instantiate(template.failureConditions, boundParams)
  
  // Step 3: 后果链计算
  consequences = calculateConsequences(template.consequences, boundParams, worldState)
  // 例: 杀死这只水怪 → 北湖生态再次改变 → 可能引出新问题
  // （这就是"动态任务链"的基础）

  // Step 4: 难度校准
  difficulty = calibrateDifficulty(
    baseDifficulty: template.baseDifficulty,
    playerPower: playerState.effectivePower,
    opportunityUrgency: opportunity.urgency,
    playerHistory: history.relevantExperience
  )
  
  // Step 5: 奖励确定
  rewards = generateRewards(
    template.rewardPool,
    difficulty,
    opportunity.type,
    worldState.economy  // 奖励也受经济系统影响
  )
  
  // Step 6: 分支选项生成
  branches = generateBranches(template, boundParams, worldState, playerState)
  // 不是所有任务都只有"做/不做"两个选择
  
  return QuestInstance(
    templateId: template.id,
    params: boundParams,
    successConditions,
    failureConditions,
    consequences,
    difficulty,
    rewards,
    branches,
    metadata: {
      generatedAt: currentTime,
      opportunitySource: opportunity,
      worldStateSnapshot: worldState.version  // 用于验证一致性
    }
  )
```

### 5.2 动态难度校准

```yaml
核心原则: 任务难度应该总是"略有挑战但可以完成"

  校准公式:
    
    effectiveDifficulty = 
      baseDifficulty                          // 模板基础难度
      × playerLevelFactor                     // 玩家水平因子
      × urgencyMultiplier                     // 紧急程度加成
      × partySizeAdjustment                   // 队伍大小调整
      ± historicalPerformanceAdjustment       // 历史表现调整
      ± karmicWeight                          // 因果任务的情感加成
      
    目标: effectiveDifficulty ≈ 0.65 (65%的成功挑战感)
    
    具体机制:
    
    玩家太强?
      → 怪物获得强化buff / 增加附加条件 / 时间限制更紧
      → 但: 不靠单纯堆数值（那很无聊）
      → 而是: 要求更高的操作/策略/多目标同时处理
      
    玩家太弱?
      → 提供辅助选项（盟友支援/道具提示/降低非核心条件）
      → 或者: 引导玩家先去做其他准备任务
      
    因果任务特殊处理:
      → 难度不完全取决于战力
      → 更多取决于"你是否理解了情境""你是否做出了正确的选择"
      → 战斗可能是其中一部分，但不是全部
```

### 5.3 任务分支系统

```yaml
好的动态任务不应该是一条直线：

  单线性任务（避免）:
    接任务 → 做A → 做B → 做C → 交任务 → 领奖
    
  分支式任务（标准）:
    接任务 
      → 分支1: 正面解决（战斗/对抗）
      → 分支2: 谈判/外交
      → 分支3: 智取/绕道
      → 分支4: 寻求他人帮助
      各分支有不同的:
        - 难度曲线
        - 所需资源类型
        - 奖励差异
        - 世界状态影响
        
  示例: "暗月宫的威胁"（因果任务，源自前世灭门血煞教）
  
    ┌─ 接收任务: 有人告诉你暗月宫的人在附近活动
    │
    ├─ 分支A: 先发制人
    │   → 直接去找暗月宫据点
    │   → 战斗为主，需高战力
    │   → 结果: 消灭当地暗月宫势力
    │   → 影响: 暗月宫总部对你仇恨+，但本地安全
    │   → 奖励: 大量战斗经验 + 战利品
    │
    ├─ 分支B: 调查取证
    │   → 先收集情报了解他们的目的
    │   → 探索/社交为主，需高神识
    │   → 发现: 他们其实只是来找一个人（不是来报复的？）
    │   → 子分支: 相信 / 不相信
    │   → 奖励: 情报网络建立 + 可能化解仇恨
    │
    ├─ 分支C: 借力打力
    │   → 联络青云门（你的前世宗门）
    │   → 外交/政治为主，需高声望
    │   → 结果: 青云门出面处理，你从中协调
    │   → 影响: 青云门两派都注意到了你
    │   → 奖励: 势力关系提升 + 内部情报
    │
    └─ 分支D: 将计就计（隐藏分支）
        → 条件: 发现了分支B的情报后才能看到
        → 主动接触暗月宫的人
        → 了解他们的真正目的
        → 可能发现: 他们中也有人不想复仇
        → 结果: 从内部瓦解 / 达成某种协议
        → 影响: 最深远——可能改变整个势态度
        → 奖酬: 最高，但也最不确定
```

---

## 6. 叙事渲染层 —— "让程序生成的任务有灵魂"

### 6.1 渲染管线

```yaml
原始数据 (QuestInstance 的参数和元数据)
    ↓
┌─────────────────────────────────┐
│         叙事渲染管线             │
│                                 │
│  Layer 1: 结构化信息填充        │
│    → 任务标题/目标/条件描述     │
│    → 纯功能性文字，无感情色彩   │
│                                 │
│  Layer 2: 上下文注入            │
│    → 注入NPC性格/关系/历史      │
│    → 注入地域特色/氛围          │
│    → 注入轮世关联信息           │
│                                 │
│  Layer 3: 风格化处理            │
│    → 根据说话者的语气调整措辞  │
│    → 根据场景氛围调整描写       │
│    → 加入感官细节（视/听/嗅）  │
│                                 │
│  Layer 4: AI润色（可选）        │
│    → LLM 对自然度做最终打磨    │
│    → 或: 使用高质量模板库 fallback │
│                                 │
└─────────────────────────────────┘
    ↓
最终呈现给玩家的任务文本
```

### 6.2 无AI方案：高级模板系统

```yaml
即使不使用LLM，也可以通过精心设计的模板系统实现高质量的叙事渲染：

技术一: 分段模板组合
    
  不再是一整段文字，而是多个可组合的片段:
  
  开头片段池 (根据NPC类型和关系选择):
    - [陌生人] "这位道友，请留步..."
    - [熟人] "哎呀，你来得正好..."
    - [敬畏] "大人大驾光临，小店蓬荜生辉..."
    - [警惕] "...你。跟我来，这里不方便说话。"
    - [故人之后] "你让我想起了...算了，不说这个。"
    
  背景/缘起片段池 (根据任务类型选择):
    - [危机] "...最近{location}不太平。{threat_description}..."
    - [求助] "...我遇到了一点麻烦。{problem_description}..."
    - [交易] "...有一笔生意，不知道你感不感兴趣..."
    - [因果] "...这件事说起来，和你有些渊源..."
    - [传承] "...这是我祖上留下的话，说是有一天会给'那个人'听..."

  请求/委托片段池 (根据紧迫度和NPC性格选择):
    - [恳切] "若你能帮忙，我感激不尽..."
    - [交易] "报酬好商量。事成之后..."
    - [试探] "当然，这事儿有一定风险，你自己斟酌..."
    - [命令] "此事关乎重大，还请务必..."
    - [含蓄] "或许...你会想知道更多的。"

  组合示例:
    NPC=村长(熟人), 类型=危机, 感情=恳切
    → "哎呀，你来得正好...最近后山不太平。
       听说有水怪出来伤人了...若你能帮忙看看，
       我全村老小感激不尽。"

  NPC=神秘老人(陌生人→故人之后), 类型=因果, 感情=含蓄
    → "......你让我想起了...算了，不说这个。
       这件事说起来，和你有些渊源。
       或许...你会想知道更多的。"
       
    (这段话的信息密度极高: 有欲言又止的前世关联暗示)

技术二: 上下文变量替换

  文本模板中的变量不只是简单的{name}替换，
  还包含上下文感知的条件替换:

  {{npc_attitude_description}}:
    高好感 → "他眼中满是期待"
    中等 → "他的表情难以捉摸"
    低好感/敌意 → "他冷冷地说道"
    复杂（爱恨交织）→ "他看着你的眼神十分复杂"
    故人之后 → "他似乎在你的脸上寻找着什么"

  {{region_flavor_text}}:
    北山(已成湖) → "波光粼粼的湖面下暗流涌动"
    北山(原貌) → "苍翠的山林间隐约有兽吼传来"
    北山(废墟) → "断壁残垣间依稀可见当年的战痕"

  {{time_flavor}}:
    清晨 → "晨雾尚未散去"
    黄昏 → "夕阳将天边染成了血色"
    夜晚 → "月光如水般洒落"
    雨天 → "雨丝织成的帷幕中"

技术三: 动态细节注入

  根据世界状态自动生成环境细节:

  玩家刚经历过战斗?
    → "你身上的血腥味还未散去，他就迎了上来"
    
  当前区域有特殊的灵气特征?
    → "这里的灵气稀薄得让人胸口发闷"
    
  正在下雨?
    → "雨水顺着屋檐滴落在青石板上，滴答，滴答"
    
  NPC知道玩家的前世身份?
    → 他的话语中有意无意地带上了几分敬称
```

### 6.3 AI增强方案

```yaml
当可以使用LLM时，它可以显著提升叙事渲染的质量:

  使用方式: 不是让AI从头写任务，而是让它"润色"已经组装好的结构化内容

  Prompt 设计:
    
    system_prompt: |
      你是一个仙侠小说风格的文本润色助手。
      你的任务是让一段功能性的任务描述变得生动、有沉浸感。
      保持原有信息不变。只增加氛围、情感和感官细节。
      风格: 古风仙侠，简洁有力，不过度修饰。
      字数控制: 在原文基础上增加不超过50%的字数。
      
    user_input: |
      [上下文]
      NPC: 王村长 (态度: 熟人, 暗示: 知道一些关于玩家前世的事)
      地点: 平静谷村口 (天气: 黄昏, 氛围: 宁静但隐隐不安)
      
      [基础文本]
      王村长说："你来了。最近后山水怪闹得很凶，已经有三个渔民失踪了。
      我听说你是修士，能不能去看看？报酬好说。"
      
      [需要注入的关键信息]
      - 水怪的出现在某种程度上与玩家前世有关（生态改变）
      - 王村长的祖父辈可能见过玩家的前世
      - 需要暗示但不直接说明这些联系

  AI 输出示例:
    "你来了。"王村长站在村口的老槐树下，暮色将他的影子拉得很长。
    他看着你的眼神有些复杂——像是在看一位故人，又像是在确认什么。
    
    "后山……那片湖，近来不太平。"他顿了顿，"水怪。已经……三个人了。"
    风从湖面方向吹来，带着一股说不清的腥气。
    
    "我听人说你是修道之人。"老人的声音低了下去，
    "若能去看一眼……自然重重感谢。"
    
    他没再说下去。但你觉得他还有话没说完。
    也许，和那湖一样，有些事情藏在水面之下。

  关键: AI在这里做的只是"文学加工"
  所有的事实性信息（谁说了什么、什么事、在哪里）
  都是由程序化系统确定的
  AI不能编造不存在的事实
```

### 6.4 对话生成策略

```yaml
任务相关的对话分为三种，采用不同策略：

  类型一: 功能性对话（任务接受/提交/进度确认）
    → 使用对话树 + 模板
    → 不需要AI，确定性逻辑即可
    → 例: "做好了吗？""还差X个""谢谢您"
    
  类型二: 信息传递对话（背景介绍/世界观/提示）
    → 使用模板组合 + 上下文变量
    → 轻量AI可用于润色
    → 例: "这个地方的来历是..." "你要小心..."
    
  类型三: 角色扮演对话（自由聊天/情感交流）
    → 使用LLM + Persona Prompt
    → 受限于角色知识范围
    → 必须有Fallback到选项式对话
    → 例: "师父，您当年为什么要创建这套剑法？" 
    
  性能优化:
    - 类型一和二的对话在任务生成时预计算好
    - 只有类型三需要实时调用
    - 大多数情况下玩家遇到的是前两种
```

---

## 7. 任务生态系统

### 7.1 任务之间的关联

```yaml
动态任务不是孤立存在的——它们构成一张网：

  关联类型:

  ① 因果链 (Causal Chain):
    任务A的完成/失败 直接导致 任务B 的出现
    
    例: "清除北湖水怪"(A完成) 
      → 水怪其实是有人在喂养
      → 出现新任务 "追查喂养者"(B)
        → 喂养者在收集材料做邪法仪式
        → 出现新任务 "阻止仪式"(C)
          → 仪式现场发现了与前世的关联...
    
  ② 条件锁 (Condition Lock):
    任务B 需要 任务A 完成后才能出现
    
    例: 必须先 "加入青云门"(A) 
      才能 "参与内部分裂之争"(B)
      才能 "见到某位长老得知秘密"(C)

  ③ 互斥 (Mutual Exclusion):
    任务A 和 任务B 只能选一个
    
    例: "支持正统派"(A) vs "支持改革派"(B)
      选择会影响后续所有相关任务
    
  ④ 共享前置 (Shared Precursor):
    多个任务共享同一个前置条件
    
    例: "达到金丹期" 同时解锁:
      - "开辟洞天资格申请"
      - "收徒资格考核"
      - "参与三宗会武邀请"
      - "秘境·金丹期层 开放"
    
  ⑤ 轮世继承 (Reincarnation Inheritance):
    上一世的任务状态影响本世
    
    例: 上一世 "未竟之志: 消灭邪神" 失败
      → 本世出现 "续志: 再战邪神"
      且: 你保留了上一世的弱点分析笔记
      → 本次有信息优势
```

### 7.2 任务节奏控制

```yaml
全局任务调度器负责维持健康的任务节奏:

  原则:
    - 同时活跃任务: 3-5 个 [TUNABLE]
    - 主线级任务: 始终 0-1 个
    - 支线级任务: 2-3 个
    - 日常/循环任务: 不限（可选）
    
  任务投放时机:
    - 登录时: 根据上次离线时的世界变化推送
    - 到达新区域: 自动扫描该区域的机会
    - 完成任务后: 检测是否触发了后续链
    - 达到里程碑: 境界突破/重大事件后批量解锁
    - 时间推进: 每过一段时间刷新一次机会池
    - 玩家主动询问: 向NPC询问"有什么事吗"
    
  防止任务堆积:
    - 超过上限时不生成新任务（除非是紧急/因果类）
    - 长时间未完成的任务逐渐"过期"（有人做了/情况变了）
    - 过期任务变为"传闻"存档（不影响任何东西，纯 flavor）
    
  确保多样性:
    - 同一类型任务不连续出现超过 2 个
    - 战斗/探索/社交/制作 任务比例控制在合理范围
    - 定期强制投放非战斗任务（防止疲劳）
```

### 7.3 任务质量保障

```yaml
如何确保动态生成的任务不会"生成出垃圾":

  事前保障（模板设计阶段）:
    - 每个模板必须有设计师人工审阅
    - 所有叙事变体必须有至少一个正面案例
    - 参数边界测试：极端参数组合下是否仍有意义
    
  事中保障（生成阶段）:
    - 一致性检查: 任务描述与世界状态是否有矛盾？
    - 逻辑检查: 前置条件是否真的满足？
    - 重复检查: 是否与已完成/进行中任务过度相似？
    - 有意义性检查: 这个任务是否真的值得做？（收益/成本比）
    
  事后保障（玩家反馈）:
    - 每个任务完成后弹出简短评分（1-5星，可选）
    - 低分任务自动标记供设计师审查
    - 低分模板的触发频率自动降低
    - 异常模式检测: 连续多个低分 → 暂停该模板
```

---

## 8. 特殊任务类型的深度设计

### 8.1 因果任务 —— 轮回系统的灵魂

```yaml
因果任务是道途任务系统的最大差异化所在。

定义: 直接由玩家上一世（或更早周目）的行为在当世产生的任务。

设计原则:

  1. 因果任务不应该是"惩罚"
     → 不应该是"因为你上一世杀了人所以这辈子要赎罪"
     → 而应该是"因为你做过这件事，所以世界变成了这样，
        而你需要决定怎么面对它"
     
  2. 因果任务应该有情感重量
     → 不是机械的"去A做B"
     → 而是"你站在那里，看着自己造成的后果"
     
  3. 因果任务应该有多种应对方式
     → 不是只有一种"正确解"
     → 每种选择都应该有其合理性

因果任务的生命周期:

  T0 (前世行为发生):
    玩家做了一个重要选择/行为
    → 行为被记录到轮世历史中
    → 设定了一个"因果种子"（未来会发芽的事件）
    
  T0+N年 (演化中):
    因果种子在世界演化引擎中缓慢发酵
    → 影响了某些NPC的人生轨迹
    → 影响了某些地区的发展方向
    → 影响了某些事物的存在与否
    
  Tcurrent (新周目):
    因果种子成熟为一个可交互的"因果任务节点"
    → 当玩家接触到相关信息/地点/人物时激活
    
因果任务的具体示例:

  例1: "血色余晖"
  前世行为: 血洗血煞教（杀了几千人）
  因果种子: "大量死亡 → 怨念聚集 → 可能孕育邪祟"
  演化过程: 
    - 血煞教废墟成为了禁地
    - 传说每到夜晚能听到哭声
    - 有人在那里看到了"鬼影"
    - 一个新兴邪修门派去那里"取经"（吸收残留怨气修炼）
  当世任务:
    "血煞废墟近日异象频传，有人说那里出现了真正的冤魂。
    而奇怪的是...那些冤魂似乎在躲避你，
    又似乎在...向你诉说什么。"
  分支:
    - 超度: 尝试安抚冤魂（需要心境高）
    - 镇压: 用武力驱散（简单但有业力代价）
    - 调查: 弄清楚到底发生了什么
    - 离开: 这不是我的责任（但以后可能会有更大的麻烦）
  深层真相: 冤魂不是在怨恨你——
  它们是在"害怕"你。因为你还活着，而且更强了。
  其中有一个冤魂...是你当年放过的一个孩子。
  他长大了，然后死了，但他记得你放过了他。

  例2: "传人之邀"
  前世行为: 收了三个徒弟，其中一个叛变了
  因果种子: "徒弟叛变 → 其 lineage 可能敌对/复杂"
  演化过程:
    - 叛徒徒弟自创了一派（魔道路线）
    - 他的子孙继承了这种敌对态度
    - 但其中也有人不认同祖上的做法
  当世任务:
    你在路上被一群人拦住。
    为首的年轻人冷笑道："终于找到你了。
    我祖上说，总有一天要让你偿命。"
    但他身后的一个少女却在偷偷看你——
    她的眼中不是仇恨，而是好奇。
  分支:
    - 战斗: 打败他们（但可能制造更多仇恨）
    - 对话: 试着解释（效果取决于你的口才/证据）
    - 退让: 不想打就走（但他们可能会跟踪你）
    - 利用分化: 注意到那个少女的态度，尝试策反
  深层: 这不是一个简单的"仇人后代复仇"故事。
  它是关于"仇恨如何在几代人之间传承和变异"的故事。
  你可以选择打破这个循环，也可以选择让它继续。
```

### 8.2 悟道任务 —— 修行系统的核心

```yaml
悟道任务不同于普通任务——它的"完成"不是杀死多少敌人或收集多少物品，
而是"获得某种理解"。

  悟道任务的结构:
  
    阶段1 - 触发:
      到达悟道圣地 / 经历特殊事件 / 达到特定境界
      → 解锁悟道任务入口
      
    阶段2 - 沉浸:
      进入悟道状态（特殊界面/场景）
      → 不能用常规手段"解决"
      → 需要观察/感受/思考/选择
      
    阶段3 - 顿悟:
      在某个时刻触发"顿悟事件"
      → 可能是做出了正确选择
      → 可能是观察到了关键细节
      → 可能是将之前的碎片拼凑起来了
      
    阶段4 - 融合:
      顿悟的内容融入角色的成长
      → 法则点 +
      → 心境变化
      → 可能解锁新能力

  悟道任务的动态性:

    每次悟道任务的具体内容受到以下因素影响:
    - 当前主修的法则方向
    - 最近经历的重大事件
    - 心境当前状态
    - 前世相关的记忆碎片（如果已觉醒）
    - 使用的功法的哲学倾向
    - 与当前同行者的关系
    
    例: 同样是"何为'强'"的悟道任务
      一个刚经历了战友死亡的体修玩家
      → 悟道场景会更侧重于"力量保护不了所有人"的困境
      → 顿悟方向偏向"力量的限度"和"守护的意义"
      
      一个刚刚突破成功的剑修玩家
      → 悟道场景会侧重于"力量增长后的空虚感"
      → 顿悟方向偏向"力量本身不是目的"
      
      一个前世犯过杀人大错的转世玩家
      → 悟道场景会出现前世的模糊闪回
      → 顿悟方向可能与"力量与责任"或"悔悟"有关
```

### 8.3 世界事件任务 —— 非玩家驱动的宏大叙事

```yaml
有些任务不由玩家触发，而是世界自己在运转：

  类型:
    
    势力战争:
      两个势力正式开战
      → 双方都在招募外援
      → 玩家可以选择: 参战(A方) / 参战(B方) / 调停 / 渔利 / 隔岸观火
      → 战争的结果会影响版图（无论玩家是否参与）
      → 但玩家的介入可以改变战争的天平和走向
      
    天灾降临:
      灵潮汐/天外陨落/古宝出世/封印松动
      → 全服级事件
      → 所有玩家都可以参与
      → 参与方式和程度各自不同
      → 事件结束后永久改变世界状态
      
    秘境开启:
      特定秘境的周期性开放
      → 开放期间涌入大量修士
      → 资源竞争 + 合作机会
      → 每次开放的内部布局略有不同
      → 可能发现前人（其他玩家或NPC）留下的痕迹

  世界事件的关键设计:
    - 无论玩家是否参与，世界都会继续运转
    - 玩家的参与可以改变事件的"细节"但不一定能阻止事件本身
    - 事件的结果会被写入世界状态，影响后续的一切
```

---

## 9. 技术架构

### 9.1 系统模块划分

```
┌──────────────────────────────────────────────────────┐
│                    Game Runtime                       │
│                                                        │
│  ┌────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ WorldState  │  │ QuestEngine  │  │NarrativeEngine│  │
│  │ Manager     │  │              │  │              │  │
│  │             │  │ Opportunity  │  │ Template      │  │
│  │ - CRUD      │  │ Detector     │  │ Renderer      │  │
│  │ - Versioning│  │ Template     │  │ Context       │  │
│  │ - Query     │  │ Matcher      │  │ Injector      │  │
│  │ - Snapshot  │  │ Assembler    │  │ AI Polisher   │  │
│  │             │  │ Difficulty   │  │ (optional)    │  │
│  └──────┬─────┘  │ Calibrator   │  └──────┬───────┘  │
│         │         │ BranchGen    │         │          │
│         │         └──────┬───────┘         │          │
│         │                │                  │          │
│  ┌──────┴────────────────┴──────────────────┴─────────┐│
│  │              Quest Scheduler                      ││
│  │  (节奏控制 / 投放管理 / 过期清理 / 质量监控)       ││
│  └───────────────────────────────────────────────────┘│
│                                                        │
│  ┌───────────────────────────────────────────────────┐│
│  │            Reincarnation Bridge                    ││
│  │  (读取上一世数据 → 注入世界状态 → 生成因果种子)     ││
│  └───────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────┘
```

### 9.2 数据模型

```yaml
// 核心数据结构

QuestTemplate:
  id: string
  category: enum[combat/exploration/social/craft/karmic/cultivation/world_event]
  difficulty_range: [min, max]           // 适用难度区间
  estimated_duration: [min_max] minutes   // 预估时长
  parameters:                             // 参数槽位定义
    - name: string
      type: enum[entity_ref/region_ref/item_ref/int/enum/text/...]
      constraints: {...}                 // 取值约束
      required: bool
  narrative_variants: [...]              // 见 §6
  success_conditions: [...]
  failure_conditions: [...]
  consequences: [...]                   // 世界状态修改指令
  reward_pool: [...]
  branch_definitions: [...]
  prerequisites: [...]
  tags: string[]                        // 用于检索/过滤
  version: int
  author: string                        // 最后修改人
  qa_status: enum[draft/reviewed/approved/retired]

QuestInstance (运行时实例):
  instance_id: UUID
  template_id: string
  parameter_bindings: map<string, any>   // 参数→实际值的绑定
  state: enum[available/accepted/in_progress/completed/failed/expired/abandoned]
  assigned_to: player_ref
  generated_at: timestamp
  world_state_version: int               // 生成时的世界快照版本
  difficulty: float                      // 校准后的实际难度
  actual_rewards: list                   // 确定的奖励（可能已随机化）
  chosen_branch: string | null           // 玩家选择的分支
  player_choices: list                   // 沿途做出的关键选择
  completion_metadata:                   // 完成时的额外数据
    time_taken: duration
    deaths_count: int
    help_received: bool
    rating: int | null                  // 玩家评分

Opportunity (机会):
  id: UUID
  type: enum[world_imbalance/personal_need/karmic_ripple/dynamic_event/player_trigger]
  source_data: any                      // 来源的具体数据
  urgency: float [0-1]
  relevance_to_player: float [0-1]
  emotional_weight: float [0-1]         // 因果任务专用
  valid_until: timestamp | null         // 过期时间（null=永不过期)
  detected_at: timestamp
  matched_templates: list<string]       // 匹配到的模板ID列表
```

### 9.3 性能考量

```yaml
性能预算:

  任务生成（单次全量刷新）: < 100ms
    - 大部分工作是世界状态查询 + 模板匹配
    - 叙事渲染可以延迟到实际展示时
    
  任务投放（单个任务UI渲染）: < 50ms
    - 从缓存好的实例中读取
    - 叙事渲染（无AI）/ 或 AI调用（有AI）
    
  世界状态查询（单次）: < 10ms
    - 需要良好的索引设计
    - 增量更新而非全量重算
    
  AI调用（单次对话/渲染）: < 3s（异步可接受）
    - 不是所有任务都需要AI
    - 可以批量预渲染
    - 超时时降级到模板

优化策略:
  - 缓存: 世界状态变化不频繁时复用检测结果
  - 增量: 只重新评估变化了的部分
  - 延迟: 叙事渲染推迟到需要显示时
  - 预热: 加载时预生成一批常用任务
  - 分级: 不同距离的区域用不同精度的检测
```

---

## 10. 开发优先级与分期

### 10.1 MVP（首发日）

```yaml
必须具备的能力:

  ✅ 世界状态数据库（基础版，不含完整演化）
  ✅ 80 个核心任务模板（覆盖主要场景）
  ✅ 机会检测引擎（基础5类机会）
  ✅ 任务组装器（参数绑定+难度校准+奖励生成）
  ✅ 叙事渲染器（分段模板组合，无AI）
  ✅ 任务调度器（基本节奏控制）
  ✅ 10 个因果/轮回专用模板
  ✅ 任务分支系统（每任务至少2个分支）
  ✅ 任务链（基础因果链）
  ✅ 轮世接口（读取上一世基础数据）

  MVP不做的事:
  ❌ AI叙事增强
  ❌ 复杂的多任务网状关联
  ❌ 世界事件的全动态演化
  ❌ 悟道任务的完全动态生成（先用半手工+参数化）
```

### 10.2 Phase 2（首发后 3-6 月）

```yaml
新增能力:
  ⏳ 模板扩展至 250+
  ⏳ AI叙事渲染接入（可选开关）
  ⏳ 因果任务模板扩展至 40+
  ⏳ 世界事件系统上线
  ⏳ 任务质量反馈闭环
  ⏳ 更复杂的分支逻辑
  ⏳ 跨任务关联加强
```

### 10.3 Phase 3（长期）

```yaml
终极目标:
  ⏳ AI辅助模板生成（设计师审核后入库）
  ⏳ 完全动态的悟道任务（LLM 根据玩家历史实时生成）
  ⏳ "无限"因果任务（不再依赖预设模板）
  ⏳ 玩家创造的任务（UGC 任务框架）
  ⏳ 多玩家共享的世界事件（MMO 级别）
```

---

## 附录：一个完整的动态任务生成实例追踪

```yaml
让我们追踪一个任务从"世界状态"到"玩家眼前"的完整过程:

=== 步骤0: 当前世界状态（简化）===

  玩家: 李逍遥, 筑基中期, 剑修
  当前位置: 平静谷
  前世摘要: 曾为青云门弟子，血洗过血煞教，
            创建了《流光十三剑》，道侣莫烟雨早逝
  轮世次数: 第2次
  记忆觉醒阶段: 阶段2（似曾相识）
  
  相关世界状态片段:
    -平静谷: 安全区域，王村长管理
    -王村长: 态度友好，其祖父据说见过"一位仙人"
    -北湖: 由北山变化而来（前世天劫），现居水怪
    -水怪: 亚龙种，生态变异产物（前世妖狼灭绝后的连锁反应）
    -青云门: 当前天下第一大派，内部分正统/改革两派
    -暗月宫: 血煞教残党重组，视青云门为死敌

=== 步骤1: 机会检测 ===

  检测到的机会（按优先级排序）:
  
  1. [B类-个人需求] 王村长的隐忧
     → 系统检测到: 王村长的个人目标中有"保护村庄"
     → 世界状态: 北湖水怪活动范围扩大，可能威胁村庄
     → 玩家位置: 就在村内
     → 紧迫度: 中等（目前只威胁到渔民的作业区）
     
  2. [C类-因果涟漪] 北湖的异变
     → 系统检测到: 北湖的水怪源于前世生态破坏
     → 因果种子: "玩家_era1_overhunt_north_mountain"
     → 种子状态: mature（已成熟，可以触发）
     → 情感权重: 高（直接因果关系）
     
  3. [B类-个人需求] 莫姓少女的疑惑
     → 系统检测到: 平静谷有一位莫姓少女
     → 她的家族传说中有一位"先祖的挚友"
     → 描述与玩家前世高度吻合
     → 她有一个个人目标:"弄清祖先留下的谜语"
     → 这是一个潜在的"道侣后人"相遇机会

=== 步骤2: 模板匹配 ===

  机会1 匹配到的模板:
    - THREAT_ELIMINATION (最佳匹配, score: 0.92)
    - INVESTIGATE_FIRST (备选, score: 0.78)
    - COMMUNITY_HELP (备选, score: 0.71)
    
  机会2 匹配到的模板:
    - DEBT_SETTLE (最佳匹配, score: 0.95) ← 因果专用模板
    - REGRET_REDO (备选, score: 0.82)
    - LEGACY_DISCOVER (备选, score: 0.75)
    
  机会3 匹配到的模板:
    - HEIR_ENCOUNTER (最佳匹配, score: 0.98) ← 因果专用模板
    - MEMORY_RECOVER (备选, score: 0.70)
    - SECRET_UNCOVER (备选, score: 0.65)

=== 步骤3: 过滤与排序 ===

  过滤规则:
    - 玩家当前已有 2 个活跃任务（在限额内 ✓）
    - HEIR_ENCOUNTER 的情感权重大 → 优先级提升
    - DEBT_SETTLE 的难度可能偏高（水怪是亚龙）→ 检查玩家实力
      玩家筑基中期 vs 亚龙（约等于筑基巅峰难度）
      → 可行但偏难 → 标记为"建议组队/充分准备"
    - 三个机会之间不互斥 → 可以同时投放
    
  最终排序:
    1. HEIR_ENCOUNTER（莫姓少女）→ 情感优先，且可能引出更多信息
    2. THREAT_ELIMINATION（水怪）→ 实际问题需要解决
    3. DEBT_SETTLE（北湖因果）→ 可能与#2合并为复合任务！

=== 步骤4 & 5: 组装 + 渲染 ===

  (以 #1 HEIR_ENCOUNTER 为例展示最终效果)
  
  任务实例数据:
    template: HEIR_ENCOUNTER
    heir: npc["mo_girl"]  // 莫姓少女
    ancestor_relationship: spouse_of_previous_life
    ancestor_memory: "留下了半块玉佩和一个谜语"
    current_heir_situation: curious_but_unsure
    player_awareness_level: 2  // 阶段2，似曾相识
    
  渲染后的玩家可见内容:
  
    ┌─────────────────────────────────────────────┐
    │                                             │
    │   【奇遇】陌上花开                           │
    │                                             │
    │   你在村中漫步时，一位少女叫住了你。          │
    │   她看上去十七八岁，眉眼间有种说不清的熟悉感。  │
    │                                             │
    │   "请问...您是修士吧？"她犹豫了一下，        │
    │   从怀中取出半块玉佩。                      │
    │                                             │
    │   你的心跳漏了一拍。                         │
    │   那块玉佩...                               │
    │   你好像...在哪见过？                        │
    │                                             │
    │   "这是我祖先留下的，"少女轻声道，            │
    │   "她说，总有一天，会有一个人               │
    │   拿着另外半块来找我。"                     │
    │                                             │
    │   她抬起眼，认真地看着你。                   │
    │                                             │
    │   [ 接受 ]  [ 婉拒 ]  [ 询问更多 ]           │
    │                                             │
    └─────────────────────────────────────────────┘
    
  (注: "你的心跳漏了一拍"是系统检测到玩家处于阶段2后
   自动注入的身体反应描写。玉佩的"熟悉感"也是同理。
   
   如果玩家选择了"接受":
   → 开启 HEIR_ENCOUNTER 任务链
   → 可能最终导向发现另外半块玉佩（在前世埋藏的某处）
   → 可能引出道侣转世的重逢剧情
   → 也可能只是一个美丽的误会（概率性分支）)
   
  (而 #2 和 #3 在玩家完成 #1 之后会被智能合并:
    "原来那水怪...和我有关。"
    莫姓少女可能知道一些关于北湖的古老传说——
    因为她的祖先（你的道侣）曾经和你一起去过那里...)
```

---

这就是动态任务生成系统的完整图景。核心思想一句话：

> **任务不是"设计出来的"，是从活着的世界上"生长出来的"。**
