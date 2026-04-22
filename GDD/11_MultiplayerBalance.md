# GDD-11: 多人世界平衡架构

> **状态**: 初稿 | **创建日期**: 2026-04-22 | **最后更新**: 2026-04-22  
> **关联文档**: [07 终局体系](./07_EndgameSystem.md) · [08 轮回系统](./08_ReincarnationSystem.md) · [09 动态任务](./09_DynamicQuestSystem.md) · [10 资产管理](./10_AssetManagementSystem.md) · [02 战斗系统](./02_CombatSystem.md)

---

## 1. 问题定义：为什么多人 × 动态世界 = 平衡噩梦

### 1.1 核心矛盾

《道途》的多人体验面临一个**前所未有的设计挑战**——传统 MMO 的所有平衡假设在这里都不成立：

```
传统 MMO 世界:
  ┌─────────────────────────────┐
  │  世界是静态的（设计师写死的） │
  │  所有玩家看到同一个世界       │
  │  Boss 固定刷新               │
  │  任务对所有人一样             │
  │  玩家之间的差异 = 数值差异     │
  └─────────────────────────────┘
  → 平衡问题本质上是"数值调参"
  → 解决方案是公式和系数

道途的动态世界:
  ┌───────────────────────────────────────────┐
  │  每个玩家/每群玩家的世界都不同              │
  │  玩家 A 的第3周目 ≠ 玩家 B 的第3周目        │
  │  玩家 A 杀掉的 Boss 在玩家 B 面前还活着      │
  │  玩家 A 创的功法在玩家 B 的世界里可能是禁术   │
  │  玩家 A 是正道领袖 / 玩家 B 是魔道大反派     │
  │  同一个坐标，不同时代，完全不同的内容         │
  └──────────────────────────────────────────┘
  → 平衡问题变成了"如何让不同世界的玩家公平互动"
  → 没有现成答案，需要从架构层面重新思考
```

### 1.2 冲突场景清单

以下是**必须解决**的具体冲突：

| # | 冲突场景 | 描述 | 严重度 |
|---|---------|------|--------|
| C1 | 周目数碾压 | 第 20 周目的老玩家 vs 第 1 周目的新人 | 🔴 致命 |
| C2 | 因果遗产不对称 | 上辈子的积累导致起点完全不同 | 🔴 致命 |
| C3 | 世界状态分歧 | 同一区域在两个玩家眼中完全不同 | 🟠 严重 |
| C4 | PvP 战力失衡 | 大乘期 vs 筑基期怎么打？ | 🔴 致命 |
| C5 | 资源竞争 | 多人争夺同一有限资源 | 🟠 严重 |
| C6 | 世界改变权冲突 | 谁有资格永久改变共享世界？ | 🔴 致命 |
| C7 | 信息不对称 | 老玩家知道所有秘密，新人全盲 | 🟡 中等 |
| C8 | 社交地位不平等 | 宗门掌门 vs 散修的权力差距 | 🟡 中等 |
| C9 | 跨周目装备/功法差异 | 传承下来的东西 vs 新手初始装 | 🟠 严重 |
| C10 | 动态事件冲突 | 一个玩家的"救世主事件"可能毁掉另一个的游戏体验 | 🔴 致命 |

---

## 2. 架构哲学：分层共存模型

### 2.1 核心原则

> **"让每个人在自己的故事里当主角，同时在别人的故事里当配角。"**

这不是一句空话，而是一套具体的技术架构。核心思路：

```
                    ┌─────────────────────────────────┐
                    │          共享层 (Shared)           │
                    │  物理空间坐标 / 基础地形 / 天气    │
                    │  全服事件 / 排行榜 / 聊天频道       │
                    │  经济市场 / 公共拍卖行              │
                    └──────────┬────────────────────────┘
                               │
            ┌──────────────────┼──────────────────┐
            ↓                  ↓                  ↓
    ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
    │  个人叙事层    │  │  小队/宗门层   │  │  区域影响层    │
    │  (Personal)   │  │  (Group)      │  │  (Regional)   │
    ├───────────────┤  ├───────────────┤  ├───────────────┤
    │ 你的周目进度   │  │ 共享的任务目标  │  │ 你改变的地理   │
    │ 你的因果线     │  │ 共享的副本进度  │  │ 影响同区域的人  │
    │ 你的觉醒阶段   │  │ 共享的资源池    │  │ 但只限当前区域  │
    │ 你的传说评分   │  │ 共享的建筑      │  │ 且可被覆盖/修复│
    └───────────────┘  └───────────────┘  └───────────────┘
    
    关键: 每一层都有独立的可见性和修改权限规则
```

### 2.2 四层可见性矩阵

这是整个架构的核心数据结构——**谁能在什么层面上看到/影响到什么**：

```yaml
# 数据结构伪代码
WorldView:
  shared_layer:                    # 所有人看到的相同基础
    terrain_base: MeshReference     # 基础地形 mesh
    biome_type: Enum               # 生物群落类型
    weather_system: SharedState     # 全局天气
    day_night_cycle: SharedState   # 日夜循环
    region_name: String            # 区域名称
    
  regional_layer:                  # 同区域玩家共享
    modifier_stack:                 # 该区域所有玩家造成的修改堆叠
      - {player_id, change_type, magnitude, timestamp}
    dominant_influence:             # 当前占主导地位的修改来源
      player_id: ID or NULL
      change_type: Enum
    ecological_state: RegionalState # 区域生态状态
    
  group_layer:                      # 小队/宗门成员共享
    instance_progress: Dict         # 副本/秘境进度
    shared_buildings: List          # 共享建筑状态
    faction_reputation: Dict        # 势力声望
    group_quests: List              # 共享任务列表
    resource_pool: ResourceState    # 共享资源池
    
  personal_layer:                   # 只有自己能看到
    reincarnation_count: Int        # 当前周目数
    awakening_stage: Enum           # 觉醒阶段
    personal_legacy: LegacyData     # 个人遗产数据
    causality_chains: List          # 个人因果链
    narrative_flags: Dict           # 个人剧情标记
    hidden_perceptions: List        # 觉醒后才能感知到的隐藏信息
```

### 2.3 渲染规则引擎

当多个玩家站在同一个坐标时，他们看到的画面**可以不完全相同**：

```python
def render_world_for_player(player, position, other_players_nearby):
    """
    为特定玩家渲染其视角的世界状态
    这是服务端的核心函数之一
    """
    
    # 1. 基础层 —— 所有人相同
    base_view = get_shared_terrain(position)
    
    # 2. 区域修改层 —— 叠加该区域的所有已确认修改
    regional_mods = get_regional_modifiers(position)
    for mod in regional_mods:
        if mod.is_dominant():  # 有足够影响力的修改才全局生效
            base_view.apply(mod)
    
    # 3. 个人因果层 —— 只对自己可见的修改
    personal_mods = get_personal_modifiers(player, position)
    for mod in personal_mods:
        if mod.type == "VISUAL_ONLY":
            # 纯视觉修改：只改外观不改碰撞（如"看到前世残影"）
            base_view.apply_visual_only(mod)
        elif mod.type == "GHOST_INTERACTION":
            # 幽灵交互：可以看到/与前世遗留物互动
            base_view.add_ghost_entity(mod)
        elif mod.type == "NARRATIVE_OVERLAY":
            # 叙事覆盖：基于个人经历的文本/提示变化
            base_view.add_narrative_overlay(mod)
    
    # 4. 其他玩家的"幻影" —— 可见但不一定可交互
    for other in other_players_nearby:
        ghost = create_player_ghost(other, viewer=player)
        # 根据双方的相对状态决定可见性细节
        ghost.detail_level = calculate_visibility(player, other)
        base_view.add_entity(ghost)
    
    return base_view
```

---

## 3. 核心平衡机制

### 3.1 战力归一化系统（ELO-Based Power Normalization）

**解决冲突 C1、C4、C9**

这是最关键的平衡工具——**让不同周目/境界的玩家可以公平互动**。

```yaml
战力归一化核心原则:
  "老玩家的优势应该是'选择更多'，而不是'数值更大'"
```

#### 3.1.1 有效战力值（Effective Power, EP）

每个玩家在任何交互场景中都有一个 **EP 值**，不是原始属性值的简单求和，而是经过多维度校准后的综合评估：

```python
class EffectivePower:
    """有效战力计算"""
    
    def calculate(self, player, context):
        # 原始战力（Raw Power）= 所有属性的加权和
        raw = self.calc_raw_power(
            realm=player.realm,              # 境界
            equipment_score=player.equip_score,  # 装备评分
            technique_mastery=player.tech_mastery,  # 功法熟练度
            artifact_power=player.artifact_power,  # 法宝威力
            special_buffs=player.active_buffs  # 特殊buff
        )
        
        # 周目衰减系数（Reincarnation Decay）
        # 目的: 让第20周目的玩家不会碾压第1周目
        decay = self.reincarnation_decay(
            cycle_count=player.reincarnation_count,
            target_cycle=context.avg_cycle_count  # 对方或场景平均周目数
        )
        # 例: 第10周目 vs 第1周目 → decay ≈ 0.55
        #     即: 老玩家只能发挥 55% 的原始战力
        
        # 遗产加成（Legacy Bonus）
        # 目的: 让老玩家有一些"质感优势"但不是数值碾压
        legacy = self.legacy_bonus(
            heritage_points=player.heritage_investment,
            context_type=context.interaction_type
        )
        # 例: 投资了"战斗本能"→ 在PvP中有 +8% 反应速度
        #     但不会变成"攻击力 +500%"
        
        # 场景适配（Context Scaling）
        # 目的: 不同场景用不同的归一化规则
        scale = self.context_scaling(
            interaction_type=context.type,  # PVP_EXPLORATION / PVP_DUEL / COOP_BOSS ...
            realm_difference=abs(player.realm - opponent.realm),
            is_consentual=context.is_consentual  # 是否双方同意
        )
        
        EP = raw * decay * (1 + legacy) * scale
        return clamp(EP, min=context.floor, max=context.ceiling)
```

#### 3.1.2 五种交互模式的归一化规则

| 交互模式 | 归一化方式 | 老玩家保留的优势 | 设计意图 |
|----------|-----------|-----------------|---------|
| **野外遭遇（非同意）** | 强归一化 | EP 差距 < 30% | 防止虐新 |
| **正式斗法（双方同意）** | 弱归一化 | EP 差距 < 80%，境界压制×0.5 | 允许技术差距体现 |
| **合作 PvE（组队）** | 自适应缩放 | 高等级自动降级到队伍平均水平 | 大家都有参与感 |
| **宗门战争（大规模）** | 领域归一化 | 以"宗门整体实力"为单位的平衡 | 个人英雄主义受限 |
| **经济交易** | 无归一化 | 资产差异完全保留 | 这是合法的积累体现 |

#### 3.1.3 ELO 匹配系统

```yaml
匹配维度（多维度 ELO 分）:

  dimension_combat:      # 战斗能力 ELO
    rating: 1200 ± N
    factors: [原始属性, 操作水平, 战术选择, 历史胜率]
    volatility: 中等（战斗技术可以快速提升）
    
  dimension_exploration: # 探索能力 ELO
    rating: 1200 ± N
    factors: [发现秘密区域数量, 秘境通关率, 解谜速度]
    volatility: 低（探索经验需要时间积累）
    
  dimension_crafting:    # 炼丹/炼器 ELO
    rating: 1200 ± N
    factors: [成品品质分布, 配方掌握数量, 创新成功率]
    volatility: 低
    
  dimension_social:      # 社交影响力 ELO
    rating: 1200 ± N
    factors: [宗门规模, 徒弟质量, 名声维度, 人脉广度]
    volatility: 极低（声誉建立很慢）

匹配算法:
  input: 玩家A的多维ELO + 想要的活动类型
  output: 最佳匹配的玩家/团队
  
  核心: 不是"找战力相近的人"，而是"找在该活动类型上水平相近的人"
  
  例: 
    玩家A: combat_elo=1800, exploration_elo=1000, 想打斗法
    → 匹配 combat_elo 在 1650~1950 范围内的玩家
    → 不看 exploration_elo（与斗法无关）
    
    玩家B: combat_elo=1400, exploration_elo=1900, 想组队探秘境
    → 组队时: combat 部分自适应缩放, exploration 作为主要匹配依据
```

### 3.2 世界状态同步协议

**解决冲突 C3、C6、C10**

当多个玩家的世界状态不一致时，系统如何决定"到底哪个版本是真的"？答案是：**没有唯一真相，只有协商共识**。

#### 3.2.1 三级修改权限

```yaml
修改权限层级:

  Level 1 — 个人修改（Personal Modification）:
    scope: 仅自己可见
    examples: 
      - 因果视觉残留（看到前世战场残影）
      - 个人洞天内部布局
      - 觉醒后的隐藏信息层
      - 任务物品的个性化描述
    persistence: 存入个人 WorldState
    sync: 不同步给其他玩家
    conflict_risk: ZERO（不可能冲突）

  Level 2 — 群组修改（Group Modification）:
    scope: 小队/宗门成员共享
    examples:
      - 副本内的事件结果
      - 宗门建筑的建设状态
      - 共享资源池的变化
      - 组队任务的进度
    persistence: 存入群组 GroupState
    sync: 实时同步给群组成员
    conflict_resolution: 最后写入者胜出（组内有信任基础）

  Level 3 — 世界修改（World Modification）:
    scope: 该区域所有玩家可见
    examples:
      - Boss 死亡（永久）
      - 地形改变（天劫/法术造成）
      - 城镇兴衰
      - 势力版图变更
      - 新建筑建造（公共）
    persistence: 写入区域 RegionState（持久化）
    sync: 异步广播给区域内所有在线玩家
    conflict_resolution: 见下文"冲突仲裁"
```

#### 3.2.2 冲突仲裁引擎（Conflict Arbitration Engine）

当两个玩家同时试图对同一事物做互斥的世界修改时：

```python
class ConflictArbitrator:
    """
    世界修改冲突仲裁器
    核心原则: "先来后到" + "影响力加权" + "投票否决"
    """
    
    def arbitrate(self, conflicting_changes):
        """
        conflicting_changes: [
            {player_id, change_type, target, proposed_value, influence_score, timestamp},
            ...
        ]
        """
        
        # Step 1: 时间优先（基础规则）
        # 先提交的有优先权——这是最简单也最公平的基础规则
        changes_sorted = sorted(conflicting_changes, key=lambda c: c.timestamp)
        primary = changes_sorted[0]
        challengers = changes_sorted[1:]
        
        # Step 2: 影响力加权修正
        # 如果后来者的影响力远超先来者，有机会覆盖
        for challenger in challengers:
            influence_ratio = challenger.influence_score / primary.influence_score
            
            if influence_ratio > INFLUENCE_THRESHOLD_OVERRID:  # 例: 3.0
                # 后来者影响力压倒性高 → 可以覆盖
                # 但需要支付"天道代价"（见下方）
                override_cost = self.calculate_override_cost(
                    challenger, primary, influence_ratio
                )
                if challenger.can_afford(override_cost):
                    primary = challenger  # 覆盖成功
                # else: 付不起代价 → 保持原状
            
            elif influence_ratio > INFLUENCE_THRESHOLD_CHALLENGE:  # 例: 1.5
                # 影响力接近 → 进入挑战流程
                result = self.initiate_challenge(primary, challenger)
                if result == challenger.wins:
                    primary = challenger
                # else: 挑战失败 → 保持原状
        
        return primary.proposed_value
    
    def calculate_override_cost(self, challenger, original, ratio):
        """
        覆盖他人世界修改的代价
        代价随影响力比例上升而下降（强者的特权）
        但永远不会降到零（防止滥用）
        """
        base_cost = 100  # 基础代价（灵石/业力/声望等）
        ratio_discount = math.log(ratio) * 20  # 影响力越高折扣越大
        cost = max(base_cost - ratio_discount, MINIMUM_COST)  # 最低代价
        return cost
```

#### 3.2.3 影响力分数的计算

```yaml
影响力分数（Influence Score）组成:

  components:
    realm_power:        30%   # 境界带来的自然权重（大乘 >> 筑基）
    regional_fame:      25%   # 在该区域的声望/贡献
    reincarnation_depth:15%   # 周目深度（老玩家有更多"存在感"）
    faction_strength:  20%   # 所属势力在该区域的实力
    karma_balance:      10%   # 业力值（正向业力有小加成）

  计算:
    influence = Σ(component_weight × normalized_component_value)
    
  范围: 0.5 ~ 5.0（新玩家默认 1.0）
  
  设计意图:
    - 高境界玩家确实更有话语权（符合修仙世界观）
    - 但不是绝对的（1 个大乘不能无视 50 个金丹的集体意志）
    - 区域声望很重要（本地人有本地人的优势）
```

### 3.3 跨周目公平性保障

**解决冲突 C1、C2、C7、C9**

这是最敏感的设计——**如何在让老玩家感到"我的努力没白费"的同时，不让新玩家觉得"这游戏没法玩"**。

#### 3.3.1 黄金法则

```yaml
黄金平衡法则:
  老玩家的每一周目投入都应该有回报。
  但回报的形式必须是"更多有趣的选择"，而不是"更大的数字"。
  
  ❌ 错误的老玩家优势:
    - 攻击力 +500%
    - 直接获得神级装备
    - 跳过低等级内容
    - 一招秒杀同级敌人
    
  ✅ 正确的老玩家优势:
    - 解锁新的对话选项（因为见过类似情况）
    - 能感知到隐藏信息（觉醒后看到的因果线）
    - 有更多的 NPC 关系网（前世的因果羁绊）
    - 能创造独特的功法/法宝（传承知识而非继承数值）
    - 遇到独特的事件变体（基于历史的选择）
    - 在悟道事件中有更深的回答角度
```

#### 3.3.2 遗产点投资系统（详细版）

扩展 §08 的遗产点系统，增加**多人场景下的约束**：

```yaml
遗产点分配 —— 多人平衡约束:

  总点数: 100 点（固定不变，不随周目增加）

  类别及其多人效果:
  
  ┌────────────┬──────────┬──────────────────────────────────────┐
  │ 类别       │ 上限    │ 多人场景中的效果                     │
  ├────────────┼──────────┼──────────────────────────────────────┤
  │ 灵根记忆   │ 20点    │ 元素亲和微调（+5%伤害），不影响EP     │
  │ 战斗本能   │ 15点    │ 反应速度+闪避率（PvP弱归一化下有效）  │
  │ 炼丹经验   │ 15点    │ 成功率提升（纯PVE，不影响PvP平衡）    │
  │ 炼器经验   │ 15点    │ 同上                                 │
  │ 阵法造诣   │ 10点    │ 解阵/布阵效率（辅助技能）             │
  │ 功法记忆   │ 15点    │ 回忆创过的功法（需重新修炼，非直接获得）│
  │ 人脉记忆   │ 10点    │ 前世关键NPC的好感度起始值+10~20        │
  └────────────┴──────────┴──────────────────────────────────────┘

  关键约束:
    - 单类别不超过 20 点（防止极端特化）
    - 战斗相关总投入不超过 35 点（防止PvP优势集中）
    - 人脉记忆不保证好感——只是"认识"，对方可能已经转世变了性格
```

#### 3.3.3 渐进式觉醒 × 多人交互

觉醒阶段不仅影响个人体验，还直接影响其他玩家如何看待你：

```yaml
觉醒阶段的多人效果:

  Stage 1 — 完全不知（无觉醒）:
    其他玩家看到: "普通新手"
    你能做的: 正常的新手体验
    匹配: 只匹配到同阶段玩家
    
  Stage 2 — 似曾相识:
    其他玩家看到: "普通玩家"
    你能做的: 偶尔感受到"déjà vu"（纯个人体验，不影响他人）
    匹配: 开始遇到各阶段玩家
    
  Stage 3 — 记忆闪回:
    其他玩家看到: "普通玩家"（偶尔你有异常反应，别人觉得很奇怪）
    你能做的: 在特定地点看到短暂的前世残影
    特殊: 有极小概率触发"跨玩家感应"（见§3.5）
    匹配: 正常
    
  Stage 4 — 意识觉醒:
    其他玩家看到: "此人气质不凡"（UI上显示"???"称号）
    你能做的: 主动搜索前世信息、解读因果线
    特殊: 可以选择向其他玩家展示部分前世信息（社交货币）
    匹配: EP 归一化开始考虑"经验因素"
    
  Stage 5 — 选择性恢复:
    其他玩家看到: "传说中的转世者"（可选是否公开身份）
    你能做的: 完整使用所有前世知识
    特殊: 成为"导师"类角色的候选人
    匹配: 完整 EP 归一化生效，但保留"指导者"功能
```

### 3.4 资源竞争管理

**解决冲突 C5**

#### 3.4.1 资源分层制度

```yaml
资源分层:

  Layer 1 — 无限资源（Unlimited）:
    - 基础材料（矿石/草药的低品阶）
    - 常规怪物掉落
    - 灵石（可通过任务/交易无限获取）
    规则: 不竞争，每人独立刷新
    
  Layer 2 — 区域限量（Regional Limited）:
    - 中高品质的材料节点
    - 秘境入口（每次 N 人）
    - 灵脉泉眼（恢复速度有限）
    规则: 先到先得，但有刷新机制（CD: 游戏内数小时~数天）
    
  Layer 3 — 全服限量（Server Unique）:
    - 极稀有材料（每服务器周期产出 1~N 个）
    - 世界 Boss（击杀后有超长 CD 或永不刷新）
    - 特殊地理位置（如"天地灵气最浓之处"只有一个）
    规则: 竞争 + 协商 + 轮换机制（见下文）
    
  Layer 4 — 个人独占（Personal Exclusive）:
    - 洞天福地（开辟后属于个人/宗门）
    - 本命法宝（绑定不可交易）
    - 剧情关键道具（任务物品）
    规则: 完全不竞争，个人独占
```

#### 3.4.2 稀有资源的获取机制

对于 Layer 3 的全服限量资源，采用 **"竞争 + 协商 + 轮换"三轨并行**：

```yaml
全服限量资源获取方式:

  方式A — 竞争获取（Competition）:
    适用: 世界 Boss、稀有宝箱
    机制: 先到先打 / 竞速赛 / 拍卖
    公平性保障:
      - EP 归一化确保不同等级玩家有竞争力
      - 参与奖确保即使输了也有回报
      - CD 期间无法重复获取
      
  方式B — 协商分配（Negotiation）:
    适用: 灵脉泉眼、特殊矿脉
    机制: 
      - 区域内的玩家可以协商"开采权分配"
      - 支持交易/租借/合采模式
      - 宗门可以垄断某资源并对外收费/收税
    公平性保障:
      - 每个账号单位时间内有获取上限
      - 垄断需要持续维护成本（防守/纳贡）
      
  方式C — 轮换制（Rotation）:
    适用: 极稀有且必争的资源（如"飞升台"）
    机制:
      - 获得资格 → 享有 N 天独家使用权 → 自动轮换给下一个
      - 轮换顺序基于"贡献分"排序（非付费排名！）
      - 贡献分来自: 对社区的帮助/任务完成/公平竞技表现
    公平性保障:
      - 付费不能插队（防止氪金垄断）
      - 贡献分有衰减机制（需要持续活跃）
```

### 3.5 因果互动系统

**解决冲突 C10**

这是最有意思也最复杂的部分——**一个玩家的因果遗产如何成为另一个玩家的游戏内容**。

#### 3.5.1 因果涟漪传播机制

```yaml
因果涟漪（Causality Ripple）传播规则:

  当玩家A做了一个重大选择:
    例: 玩家A 选择毁灭血煞教
    
  涟漪传播路径:
    
    T+0（即时）:
      → 玩家A的个人因果链更新（"灭教者"标记）
      → 血煞教的区域进入"混乱状态"（影响该区域所有玩家）
      
    T+1~7天（游戏内时间）:
      → 血煞教残余势力开始逃散（生成新的随机事件供其他玩家接取）
      → 附近的势力开始重新评估格局（势力 AI 重新规划）
      → 流言系统开始传播（其他玩家通过传闻得知这件事）
      
    T+30天:
      → 血煞教的残党可能在异地重组（变成新的威胁）
      → 或者: 如果没人填补真空 → 其他势力扩张进来
      → 玩家A的名声开始在其他玩家的世界中被引用
      
    T+1年以上 / 轮世后:
      → 血煞教的覆灭成为"历史背景"的一部分
      → 可能出现血煞教余孽的后人寻仇（针对玩家A的轮回体）
      → 或者: 有人发现了血煞教的禁术残卷（新周目的新内容）
```

#### 3.5.2 跨玩家因果感应（Cross-Player Causal Resonance）

这是一个**高风险高回报**的创新机制——当两个转世者在附近时：

```python
class CrossPlayerResonance:
    """
    跨玩家因果感应
    条件极为苛刻——正是因为稀缺所以有意义
    """
    
    TRIGGER_BASE_CHANCE = 0.0001  # 基础概率 0.01%（极低！）
    
    def check_resonance(self, player_a, player_b):
        """检查两个玩家之间是否产生因果感应"""
        
        # 前置条件（必须全部满足）
        if not self.prerequisites_met(player_a, player_b):
            return None
        
        # 计算共振概率（在前置条件满足的情况下）
        probability = self.calc_probability(player_a, player_b)
        
        if random() > probability:
            return None  # 没触发（大多数情况）
        
        # 触发了！生成交互事件
        return self.generate_resonance_event(player_a, player_b)
    
    def prerequisites_met(self, a, b):
        """严格的前置条件"""
        conditions = [
            a.awakening_stage >= STAGE_3,      # 双方都至少到"记忆闪回"
            b.awakening_stage >= STAGE_3,
            a.position.distance_to(b.position) < PROXIMITY_THRESHOLD,  # 物理距离近
            a.reincarnation_count >= 3,        # 双方都至少轮回过3次
            b.reincarnation_count >= 3,
            self.has_shared_history(a, b),     # 两人的前世有交集（极少见）
        ]
        return all(conditions)
    
    def calc_probability(self, a, b):
        """根据历史重叠程度计算概率"""
        base = self.TRIGGER_BASE_CHANCE
        
        modifiers = {
            "shared_faction_history": 5.0,      # 曾经在同一宗门 → ×5
            "was_lovers": 10.0,                 # 曾经是道侣 → ×10（极其罕见！）
            "was_rivals": 3.0,                  # 曾经是死敌 → ×3
            "shared_boss_kill": 2.0,            # 一起杀过同一个Boss → ×2
            "opposite_karma_paths": 8.0,        # 一个正道一个魔道 → ×8
        }
        
        for condition, mult in modifiers.items():
            if getattr(self, f"check_{condition}")(a, b):
                base *= mult
        
        return min(base, 0.05)  # 上限 5%（再高就太频繁了）
    
    def generate_resonance_event(self, a, b):
        """生成交互事件"""
        event_type = self.determine_event_type(a, b)
        
        events = {
            "deja_vu": {
                description: "你们四目相对的瞬间，脑海中同时闪过一段模糊的画面...",
                effect: "双方短暂地看到对方前世的一个片段",
                gameplay: "解锁一段关于对方的隐藏信息（可选是否深究）"
            },
            "inheritance_encounter": {
                description: "对方使用的功法...你似乎在哪里见过。",
                effect: "发现对方的某个技能/功法与你前世创造的有关联",
                gameplay: "开启一条关于'功法传承链'的独特对话分支"
            },
            "karma_debt": {
                description: "一种莫名的感觉涌上心头——你欠这个人的/这个人欠你的。",
                effect: "发现前世两人之间存在未了因果",
                gameplay: "可以选择偿还/追讨/忽略（每种选择有不同的长期影响）"
            },
            "reunion": {
                description: "眼泪不由自主地流了下来。你不知道为什么，但你觉得你们认识了很多很多年。",
                effect: "最高级别的共鸣——前世是至亲之人（道侣/至交/师徒）",
                gameplay: "解锁终极级跨周目关系任务链（可能是整个游戏最感人的内容）"
            }
        }
        
        return ResonanceEvent(**events[event_type])
```

**设计意图**：这种跨玩家感应的概率被刻意压到了极低（0.01% 基础）。正因为几乎不可能发生，一旦发生了就是**值得铭记一生的游戏时刻**。它不应该被"刷出来"——它应该是一个自然的奇迹。

---

## 4. 服务端架构概要

### 4.1 区域服务器划分

```yaml
拓扑架构:

  ┌─────────────────────────────────────────────────────┐
  │                   Gateway Server                     │
  │            (登录/匹配/聊天/全局服务)                   │
  └─────────────────────┬───────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ↓               ↓               ↓
  ┌───────────┐  ┌───────────┐  ┌───────────┐
  │ Region SVR │  │ Region SVR │  │ Region SVR │
  │  东域      │  │  南域      │  │  北域      │
  │  (2000人)  │  │  (2000人)  │  │  (2000人)  │
  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
        │              │              │
        └──────────────┼──────────────┘
                       ↓
              ┌─────────────────┐
              │  Database Cluster│
              │  (WorldState /  │
              │   PlayerState / │
              │   LegacyData)   │
              └─────────────────┘

  区域服务器职责:
    - 维护该区域的世界状态（RegionState）
    - 处理区域内的玩家交互（移动/战斗/交易）
    - 广播区域修改事件
    - 运行区域级的演化引擎
    
  跨区域交互:
    - 通过 Gateway 中转
    - 延迟容忍: 跨区域操作有额外确认时间
    - 最终一致性: 跨区域状态允许短暂不一致
```

### 4.2 WorldState 数据库 Schema 要点

```sql
-- WorldState 表结构要点（简化版）

-- 共享层（所有人相同）
CREATE TABLE shared_state (
    region_id UUID PRIMARY KEY,
    terrain_hash TEXT NOT NULL,           -- 地形版本的 hash
    biome_type VARCHAR(32) NOT NULL,
    global_weather_state JSONB,           -- 全局天气参数
    last_evolution_tick TIMESTAMP         -- 上次演化更新的时间
);

-- 区域修改记录（有序日志）
CREATE TABLE regional_modifications (
    modification_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    region_id UUID REFERENCES shared_state(region_id),
    player_id UUID NOT NULL,
    modification_type VARCHAR(32) NOT NULL, -- BOSS_KILL / TERRAIN_CHANGE / BUILDING_CREATE ...
    target_entity_id TEXT,                 -- 被修改的目标
    before_state JSONB,                    -- 修改前的快照
    after_state JSONB,                     -- 修改后的状态
    influence_score FLOAT NOT NULL,        -- 提交时的影响力分数
    is_dominant BOOLEAN DEFAULT FALSE,     -- 是否成为主导修改
    created_at TIMESTAMP DEFAULT NOW(),
    -- 用于冲突解决的有序索引
    UNIQUE(region_id, created_at, modification_id)
);

-- 群组状态
CREATE TABLE group_states (
    group_id UUID PRIMARY KEY,
    group_type VARCHAR(16) NOT NULL,       -- SQUAD / SECT / ALLIANCE
    shared_data JSONB NOT NULL,            -- 群组共享的状态数据
    member_count INT NOT NULL,
    last_updated TIMESTAMP DEFAULT NOW()
);

-- 个人状态（含轮世数据）
CREATE TABLE player_states (
    account_id UUID PRIMARY KEY,
    character_id UUID NOT NULL,
    current_reincarnation INT NOT NULL DEFAULT 1,
    awakening_stage SMALLINT NOT NULL DEFAULT 0,
    heritage_allocation JSONB NOT NULL,         -- 遗产点分配
    personal_world_state JSONB NOT NULL,         -- 个人世界视图
    effective_power FLOAT NOT NULL DEFAULT 1000, -- 当前 EP
    elo_scores JSONB NOT NULL,                   -- 多维 ELO 分
    causal_links JSONB DEFAULT '[]',             -- 因果链数组
    -- 轮世历史（只读归档）
    past_lives JSONB DEFAULT '[]',
    created_at TIMESTAMP DEFAULT NOW(),
    last_active TIMESTAMP DEFAULT NOW()
);
```

### 4.3 性能预算

```yaml
性能指标:

  区域服务器单机容量:
    concurrent_players: 2000（目标）/ 1500（保守）
    active_entities: ~50000（含NPC/生物）
    tick_rate: 20 Hz（物理/战斗）/ 1 Hz（世界演化）
    
  关键操作延迟:
    玩家移动同步: < 50ms（同区域）
    世界修改提交: < 200ms（本地确认）
    跨区域同步: < 500ms（最终一致）
    WorldState 加载（登录/传送）: < 3s
    轮世初始化: < 10s（一次性，可接受等待）
    
  存储增长预估:
    每玩家每周目: ~5 MB（含完整 WorldState diff）
    10 万玩家 × 平均 5 周目 = ~25 TB（可控）
    压缩后: ~8 TB（diff 压缩比约 70%）
```

---

## 5. 反作弊与公平性

### 5.1 作弊风险矩阵

| 作弊类型 | 风险等级 | 检测手段 | 惩罚 |
|----------|---------|---------|------|
| 速度加速/瞬移 | 🔴 高 | 服务端位置校验 + 行为分析 | 封号 |
| 修改内存/数值 | 🔴 高 | 关键操作服务端校验 + 异常检测 | 封号 |
| 脚本挂机/自动化 | 🟠 中 | 行为模式识别 + CAPTCHA | 警告→封号 |
| 利用 Bug 获取不当优势 | 🟠 中 | 日志审计 + 异常资产追踪 | 回滚+警告 |
| 多开刷资源/自交易 | 🟡 低 | 设备指纹 + IP 关联 + 行为关联 | 资产冻结 |
| 合谋操纵经济 | 🟡 低 | 交易图谱分析 + 异常价格检测 | 资产回滚 |

### 5.2 服务端权威原则

```yaml
权威边界（Server Authority Boundary）:

  客户端自主（不校验）:
    - 纯视觉效果（粒子位置/相机抖动）
    - 音效播放时机
    - UI 动画
    - 本地预览（未提交的操作）
    
  客户端预测 + 服务端确认:
    - 角色移动（客户端即时显示，服务端校验位置）
    - 普通攻击命中判定（客户端预告，服务端算真实伤害）
    - 物品拾取（客户端显示，服务端确认入库）
    
  必须服务端执行（客户端只发请求）:
    - 所有战伤害计算
    - 境界突破判断
    - 物品创建/销毁/属性修改
    - 世界修改提交
    - 轮世操作
    - 交易确认
    - 任务完成判定
```

---

## 6. 社交生态平衡

### 6.1 宗门系统的多人平衡

```yaml
宗门多人平衡:

  宗门实力上限:
    - 单宗门人数上限: 100 人
    - 单宗门同时在线人数建议: ≤ 30（超出后边际收益递减）
    - 宗门总体力值有软上限（超过后维护成本指数上升）
    
  宗门间平衡机制:
    - 弱势宗门保护: 新建宗门 30 天内免于被宣战
    - 领土限制: 单宗门最多控制 3 个区域
    - 人才流动: 弟子可以叛师（有冷却和代价）
    
  防止垄断:
    - 服务器最大宗门数: 动态调整（基于总人口）
    - "天下大势"系统: 当某一势力过强时，其他势力会自动结盟对抗
    - 天劫平衡: 过于强大的宗门/个人会引来更强天劫
```

### 6.2 经济系统平衡

```yaml
多人经济平衡:

  通胀控制:
    - 灵石总量的宏观调控（系统回收/产出比例监控）
    - 高端消耗品的价格浮动（基于全服持有量）
    - 税收系统（宗门/城市收取的交易税）
    
  防止贫富差距过大:
    - 累进交易税（富人多交税）
    - 新手福利包（第一周目专属，不可转移）
    - "劫富济贫"随机事件（低概率但存在）
    
  跨周目财富处理:
    ❌ 不能携带: 灵石/材料/成品道具
    ✅ 可以携带: 遗产点 / 名声 / 人脉记忆 / 功法知识
    → 这从根本上杜绝了"老玩家无限滚雪球"
```

---

## 7. 开发路线图

### Phase 1 — MVP（单人为主 + 有限社交）

```yaml
目标: 验证核心玩法循环 + 基础多人框架

  功能范围:
    ✅ 单人完整体验（全部 GDD 内容可用）
    ✅ 基础异步社交（聊天/交易/好友）
    ✅ 共享经济市场（拍卖行）
    ✅ 简单的观战系统（看别人斗法）
    ❌ 实时协同 PvE
    ❌ 大规模 PvP
    ❌ 跨玩家因果感应
    
  多人平衡措施:
    - EP 归一化（简化版，只用于排行榜显示）
    - 无世界修改冲突（因为还没有实时共享修改）
    - 经济市场基础调控
    
  服务端需求:
    - 最小 viable 的区域服务器（支持 500 并发即可）
    - 基础的 PlayerState 持久化
    - 简单的反作弊
```

### Phase 2 — 联机扩展

```yaml
目标: 真正的多人体验

  新增功能:
    ✅ 2~4 人组队 PvE（副本地城）
    ✅ 正式斗法（1v1 双方同意的 PvP）
    ✅ 宗门基础功能（建设/资源/成员）
    ✅ 共享秘境/副本
    ✅ 实时语音/表情
    
  多人平衡措施:
    - 完整 EP 归一化（五种交互模式各自独立）
    - ELO 匹配系统上线
    - 世界修改冲突仲裁引擎 v1
    - 资源竞争管理（Layer 1~3）
    
  服务端升级:
    - 区域服务器扩容到 2000 并发
    - 完整的 WorldState 管理
    - 跨区域同步协议
```

### Phase 3 — 深度互联

```yaml
目标: 轮回 + 多人的完整融合

  新增功能:
    ✅ 跨玩家因果感应（极低概率事件）
    ✅ 宗门战争（大规模 PvP）
    ✅ 世界修改的全服影响
    ✅ 功法传承链的跨玩家演化
    ✅ "魔灭苍生"式的全服事件
    ✅ 洞天访问（参观其他玩家的洞天）
    
  多人平衡措施:
    - 完整的三级修改权限系统
    - 影响力分数体系成熟运行
    - 跨周目公平性保障全面生效
    - 社交生态平衡系统上线
```

---

## 8. 未决事项与开放问题

| # | 问题 | 当前倾向 | 待决策 |
|---|------|---------|--------|
| O1 | 是否支持跨服务器迁移？（一个玩家的世界状态能否搬到另一个服务器） | 倾向不支持（数据量太大，世界状态绑定太深） | 技术验证后定 |
| O2 | 离线玩家的世界状态怎么处理？（离线期间别人改变了他的区域） | 倾向"离线不受影响"（离线时区域锁定个人修改权） | 需要测试 |
| O3 | 轮世操作能否在服务器繁忙时段进行？（可能占用大量资源） | 倾向排队+预约制 | 需要负载测试 |
| O4 | 是否开放 Mod/UGC 在多人环境中的使用？ | 倾向严格审核+沙盒隔离 | 法律+安全评估 |
| O5 | 是否允许"旁观者模式"（观看任意玩家的实时游戏）？ | 倾向允许但需双方同意 | 隐私政策 |

---

## 9. 设计备忘录

> **[DESIGN DECISION] 为什么不做"全服单一世界"？**
> 
> 技术上可以做（类似 EVE Online 的单 shard），但对于《道途》来说得不偿失。原因是：
> 1. 每个玩家的世界因轮世而异，"单一世界"本身就不成立
> 2. 区域服务器架构更适合"分区差异化"的设计
> 3. 单 shard 的并发压力和复杂度远超 MVP 需求
> 4. 将来如果需要，可以从多 shard 演进到单 shard（架构上不排斥）

> **[DESIGN DECISION] 为什么老玩家不能带装备/货币到下一世？**
> 
> 这是整个多人平衡的基石。如果允许携带：
> - 新玩家永远追不上（雪球效应）
> - 经济系统会被老玩家操控
> - 轮回失去"重新开始"的意义
> 替代方案是遗产点 + 知识传承 + 名声 + 人脉——这些提供"有趣的差异"而不是"数值碾压"

> **[DESIGN DECISION] 跨玩家因果感应的概率为什么设这么低？**
> 
> 因为一旦这种事件变得常见，它就从"奇迹"变成了"日常机制"。0.01% 意味着一个活跃玩家大约每几百个小时游戏时间才可能遇到一次——这正是"一生一次的奇遇"应该有的频率。稀有价值是其情感力量的来源。

---

*文档结束。下一版待定：基于 Prototype 反馈迭代。*
