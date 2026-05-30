# 其他 ID 与汉化对照表

> 本表收录除"物品"和"液体"之外的各类 ID / 键，用于 `spawn`（建筑）、`spawncategory`（分类）、`loglocale`（本地化区段）、`setbodyfield` / `setlimbfield` / `amputate`（字段与肢体）、`playsound`（音效）等指令。
>
> **数据来源说明**：
> - 建筑 / 状态 / 层级 / 地形 等中文名来自汉化文件，可直接使用
> - **Body 字段 / Limb 字段 / 肢体名 / 音效 ID** 这四类由游戏运行时动态生成，下文给出获取方式与已知部分，完整清单可以在游戏内用 **Tab 补全** 获取

---

## 一、战利品分类 ID（`spawncategory` / `starterkit` 用）

| 分类 ID | 含义 |
| --- | --- |
| `medical` | 医疗用品 |
| `drug` | 药品 / 毒品 |
| `food` | 食物 |
| `water` | 饮品 / 液体容器 |
| `tool` | 工具 |
| `utility` | 实用 / 装备 / 照明等 |
| `container` | 容器 / 背包 |
| `custom` | 自定义（采集物 / 合成材料等） |
| `trash` | 垃圾 / 废料 |

> 注：`unobtainable`（不可正常获取）也是一个 category，但不用于正常生成。

---

## 二、本地化区段（`loglocale <区段> <key>` 用）

| 区段 ID | 对应内容 | key 形式 |
| --- | --- | --- |
| `item` | 物品名/描述 | 物品 ID |
| `building` | 建筑名/描述 | 建筑 ID |
| `moodle` | 状态图标名/描述 | 状态 ID |
| `other` | 其他杂项（含液体、地形、技能等） | 对应键名 |
| `character` | 角色台词 | 角色键（随机取一条） |
| `note` | 剧情笔记 | 整数索引 |

---

## 三、建筑 ID（`spawn <建筑id>` 用，buildings 区段）

| 建筑 ID | 中文名 |
| --- | --- |
| `animalcorpse` | 动物尸体 |
| `fungalibungali` | 真菌丛 |
| `mushroomplatform` | 蘑菇平台 |
| `bouncecap` | 弹跳菇 |
| `climbingropeextended` | 攀爬绳 |
| `glowshroom` | 荧光菇 |
| `mushroomtree` | 蘑菇树 |
| `drillpod` | 钻探舱 |
| `drillpodbroken` | 损毁的钻探舱 |
| `frigiant` | 寒晶草 |
| `snowstrider` | 雪地漫游者 |
| `spaceheater` | 离子加热器 |
| `xaloris` | 萨洛里斯蕨 |
| `lifepodheater` | 维生舱加热器 |
| `tutorialcraftingbutton` | 重置按钮 |
| `barbedwirefence` | 铁丝网围栏 |
| `beartrap` | 老旧机械（捕兽夹） |
| `bioterminal` | 生物终端 |
| `lifepodshower` | 维生舱淋浴 |
| `lifepodpump` | 维生舱泵 |
| `BloodCrystal` | 血晶 |
| `cactus` | 仙人掌 |
| `coil` | 线圈 |
| `containercrate` | 物资箱 |
| `corpse` | ？/ 尸体 |
| `glassshards` | 玻璃碎片 |
| `sandvine` | 沙藤 |
| `ladder` | 梯子 |
| `shadecrawler` | 暗影爬行者 |
| `wallbiter` | 巨噬爬墙兽 |
| `thornbackyoung` | 幼年棘背兽 |
| `thornbackelder` | 棘背兽长老 |
| `cavetick` | 洞穴蜱虫 |
| `overgrowntick` | 巨型蜱虫 |
| `DigestionCrystal` | 消化晶 |
| `dropcapsule` | 空投舱 |
| `chipcapsule` | 芯片舱 |
| `lifepodbuttonheat` | 温度开关 |
| `lifepodbuttonshower` | 清洁开关 |
| `EmissiveCrystal` | 放射晶 |
| `foodbox` | 食物箱 |
| `geotree` | 地生树 |
| `glowplant` | 发光草 |
| `jumppad` | 老旧机械（跳板） |
| `landmine` | 地雷 |
| `leadbush` | 铅灌丛 |
| `lifepodchest` | 维生舱箱子 |
| `LifePodLight` | 照明灯 |
| `medcrate` | 医疗箱 |
| `rechargingstation` | 充电站 |
| `mushplant` | 蘑菇植株 |
| `OxygenCrystal` | 氧晶 |
| `reinforceddoor` | 加固门 |
| `ReliefCrystal` | 镇痛晶 |
| `sandrose` | 沙玫瑰 |
| `scrapeater` | 废料吞噬者 |
| `shuttledoor` | 穿梭舱门 |
| `shuttleelevator` | 穿梭舱电梯 |
| `SoothingCrystal` | 宁神晶 |
| `spikestabber` | 老旧机械（尖刺杀手） |
| `stoneplant` | 石生花 |
| `TurbulentCrystal` | 激荡晶 |
| `turret` | 自动炮塔 |
| `stalagmite` | 石笋 |
| `icestalagmite` | 冰笋 |
| `stalactite` | 钟乳石 |
| `icestalactite` | 冰锥 |
| `drybush` | 枯灌木 |
| `brownshroom` | 棕蘑菇 |
| `spentfuel` | 衰变燃料 |
| `radbarrel` | 桶 |
| `soundcannon` | 音波炮 |
| `trader` | 幸存者 |
| `bananaplant` | 香蕉丛 |
| `geyser` | 间歇泉 |
| `oilpipe` | 废料管 |
| `plantiation` | 垂浆草 |
| `mushroomdropper` | 坠孢菇 |
| `mushroomdropperpayload` | 坠孢菇盖 |
| `mushroomrope` | 菌丝绳 |
| `sidestabber` | 侧袭者 |
| `skullcrusher` | 碎颅者 |
| `gunmine` | 枪械地雷 |
| `sawblade` | 锯刃 |
| `LoreNote` | 手写笔记 |
| `ceilingrye` | 天花板黑麦 |
| `grabberplant` | 触手植物 |
| `grabbershroom` | 抓取菇 |
| `terminal` | 终端 |

---

## 四、状态 ID（moodle，`loglocale moodle <id>` 用）

> 状态图标系统，名称带数字后缀表示等级（1 最轻 → 4 最重）。以下为完整键名与中文。

### 脑 / 神经
`braindamage1` 认知障碍 ｜ `braindamage2` 神经损伤 ｜ `braindamage3` 严重的神经生理恶化 ｜ `braindamage4` 昏迷 ｜ `stroke` 中风 ｜ `concussion` 脑震荡 ｜ `rnrs` 神经元快速再生症

### 呼吸 / 心脏 / 血压
`cantbreathe` 呼吸停止 ｜ `thoraxdestroyed` 肺衰竭 ｜ `pulmonaryembolism` 肺栓塞 ｜ `hemothorax` 血胸 ｜ `oxygen1~4` 低氧血症（轻→致命）｜ `hypoventilation1~2` 通气不足 ｜ `fibrillation1~3` 心律失常/室速/室颤 ｜ `palpitations` 心悸 ｜ `cardiacarrest` 心跳骤停 ｜ `tachycardia` 心动过速 ｜ `bradycardia` 心动过缓 ｜ `hypotension1~4` 低血压 ｜ `hypertension1~4` 高血压

### 出血 / 血量 / 中毒
`bleeding1~4` 出血（轻微→灾难性）｜ `internalBleed` 内出血 ｜ `highbloodvolume1~4` 高血容量 ｜ `venom1~4` 中毒（轻→致命）

### 疼痛 / 休克 / 药物
`pain1~4` 不适/疼痛/剧烈疼痛/极度痛苦 ｜ `shock` 休克 ｜ `overdose1~4` 阿片类药物影响（轻→致命过量）｜ `withdrawal1~4` 戒断反应 ｜ `stimulated` 亢奋 ｜ `drugoverdose` 药物过量

### 骨骼 / 关节 / 截肢
`brokenbone` 骨折 ｜ `dislocation` 关节脱位 ｜ `brokenneck` 颈部骨折 ｜ `brokenribs` 肋骨骨折 ｜ `dislocatedjaw` 下颌脱位 ｜ `dislocatedspine` 脊柱脱位 ｜ `amputation` 截肢状态 ｜ `rippedjaw` 面部毁容 ｜ `rippedeye` 单眼失明 ｜ `rippedeyes` 双目失明

### 感染 / 免疫
`infected1~4` 感染（轻→危及生命）｜ `sepsis1~3` 败血症→感染性休克 ｜ `lowimmunity` 免疫力低下 ｜ `highimmunity` 免疫强化

### 意识 / 睡眠
`unconscious` 昏迷 ｜ `incapacitated` 丧失行动能力 ｜ `asleep` 睡眠中 ｜ `confused1~3` 困惑→昏厥 ｜ `tired1~4` 困倦（昏昏欲睡→半睡半醒）｜ `badsleep` 睡眠不佳

### 饥渴 / 体温 / 潮湿
`hunger1~6` 饥饿→饱腹/吃饱 ｜ `thirst1~4` 口渴→极度脱水 ｜ `overhydrated1~3` 水分过量→水中毒 ｜ `hot1~4` 温暖→中暑 ｜ `cold1~4` 寒冷→冻死 ｜ `wet1~4` 潮湿→水浸透

### 体重 / 情绪 / 其它
`underweight1~4` 体重不足→极度消瘦 ｜ `overweight1~4` 微胖→极度肥胖 ｜ `depression1~4` 情绪低落→极度痛苦 ｜ `trauma1~4` 焦虑→精神崩溃 ｜ `happy1~4` 满意→极度快乐 ｜ `sick1~4` 恶心→严重生病 ｜ `irradiated1~4` 不适→切尔诺贝利模仿者 ｜ `impairedspeech` 语言障碍 ｜ `deaf2~4` 听力受损→严重听力丧失 ｜ `encumbered1~4` 负重→行动受限 ｜ `dirty1~2` 污垢→极度肮脏 ｜ `energized` 充满能量 ｜ `adrenaline` 肾上腺素激增 ｜ `hollow` 空洞 ｜ `laststand` 背水一战 ｜ `clawdamage1~2` 钝化/断裂的爪子 ｜ `keratinbooster` 加速再生 ｜ `impendingdoom` 末日将至的预感 ｜ `horrified` 恐惧 ｜ `focused` 专注

---

## 五、层级 / 环境（other 区段）

### 层级标题（layertitle）
| 键 | 中文 | 键 | 中文 |
| --- | --- | --- | --- |
| `layertitletutorial` | 地球·训练实验室 | `layertitle7` | 真菌沼泽 |
| `layertitle1` | 砾石荒原 | `layertitle8` | 晶化空腔 |
| `layertitle2` | 深层砾石带 | `layertitle9` | 地热喷口 |
| `layertitle3` | 干涸沙漠 | `layertitle10` | 我们必须抵达之地 |
| `layertitle4` | 辐射废土 | `layertitle11` | 归途 |
| `layertitle5` | 深林丛渊 | `layertitle12` | 地表 |
| `layertitle6` | 冰封裂谷 | `layertitle13` | 自由之路 |

### 层级修饰（layermodifier）
`0` 多雾 ｜ `1` 炎热 ｜ `2` 灼热 ｜ `3` 寒冷 ｜ `4` 冷冽 ｜ `5` 洪水 ｜ `6` 干燥 ｜ `7` 多雨 ｜ `8` 虫害 ｜ `9` 电离 ｜ `10` 阳光灼伤

### 地形 / 材质（other 区段）
`air` 空气 ｜ `lightrock` 轻质岩 ｜ `gravel` 砾石 ｜ `scrappile` 废料堆 ｜ `trashpile` 垃圾堆 ｜ `concretetile` 混凝土板 ｜ `steeltile` 钢制地板 ｜ `glass` 玻璃 ｜ `rubber` 橡胶 ｜ `plastic` 塑料 ｜ `heatresistantalloy` 耐热合金 ｜ `wood` 木材 ｜ `sand` 沙粒 ｜ `sandstone` 砂岩 ｜ `infinirock` 无限岩 ｜ `clay` 黏土 ｜ `soil` 土壤 ｜ `granite` 花岗岩 ｜ `marble` 大理石 ｜ `limestone` 石灰岩 ｜ `bricks` 砖块 ｜ `scaffolding` 脚手架 ｜ `toxirock` 毒蚀岩 ｜ `grass` 青翠植被 ｜ `log` 原木 ｜ `leaves` 树叶 ｜ `snow` 积雪 ｜ `ice` 冰层 ｜ `thinice` 薄冰 ｜ `powdersnow` 粉雪 ｜ `heavyrock` 重质岩 ｜ `fungus` 菌丝体 ｜ `mushroomcap` 蘑菇伞盖 ｜ `mushroombody` 蘑菇菌柄 ｜ `copper` 铜 ｜ `ilmenite` 钛铁矿

### 技能（other 区段）
`strength` 力量 ｜ `resilience` 韧性 ｜ `intelligence` 智力

---

## 六、Body 字段（`setbodyfield <field> <value>` 用）

> `setbodyfield` 通过反射取 `Body` 类所有**公开基础类型字段**（float/int/bool 等），运行时注册为 Tab 补全

### 血液 / 循环 / 心肺
| 字段 | 类型 | 含义（默认值） |
| --- | --- | --- |
| `bloodOxygen` | float | 血氧（100） |
| `bloodVolume` | float | 血量（100） |
| `heartRate` | float | 心率（70） |
| `respiratoryRate` | float | 呼吸频率（100） |
| `bloodPressure` | float | 血压（120） |
| `bloodVesselSize` | float | 血管尺寸（1） |
| `fibrillationProgress` | float | 纤颤进度 |
| `bloodViscosity` | float | 血液粘稠度 |
| `heartRatePressureOffset` | float | 心率-血压偏移 |
| `hemothorax` | float | 血胸 |
| `internalBleeding` | float | 内出血 |

### 大脑 / 意识 / 神经
| 字段 | 类型 | 含义（默认值） |
| --- | --- | --- |
| `brainHealth` | float | 脑健康（100，≤0 死亡） |
| `consciousness` | float | 意识（100） |
| `shock` | float | 休克值 |
| `brainGrowSickness` | float | 增脑剂副作用 |
| `usedNeuralBooster` | bool | 是否用过神经增强剂 |
| `painShock` | float | 疼痛性休克 |
| `traumaAmount` | float | 创伤值 |

### 代谢 / 需求
| 字段 | 类型 | 含义（默认值） |
| --- | --- | --- |
| `hunger` | float | 饥饿（100） |
| `thirst` | float | 口渴（100） |
| `stamina` | float | 耐力（100） |
| `energy` | float | 精力（100） |
| `temperature` | float | 体温 |
| `weightOffset` | float | 体重偏移 |
| `caffeinated` | float | 咖啡因量 |

### 病症 / 免疫 / 辐射
| 字段 | 类型 | 含义（默认值） |
| --- | --- | --- |
| `sicknessAmount` | float | 患病程度 |
| `septicShock` | float | 败血症休克 |
| `radiationSickness` | float | 辐射病 |
| `immunity` | float | 免疫值 |
| `antibioticImmunityTime` | float | 抗生素免疫时间 |

### 情绪 / 药物
| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `happiness` | float | 情绪 |
| `adrenaline` | float | 肾上腺素 |
| `curAdrenaline` | float | 当前肾上腺素 |
| `antidepressantHappiness` | float | 抗抑郁愉悦值 |
| `desensitizedMult` | float | 脱敏倍率（1） |

### 外观 / 损伤 / 其它
| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `disfigured` | bool | 是否毁容 |
| `eyeGone` | bool | 单眼失明 |
| `bothEyesGone` | bool | 双目失明 |
| `dirtyness` | float | 污垢 |
| `wetness` | float | 潮湿 |
| `snowAmount` | float | 积雪量 |
| `hearingLoss` | float | 听力损失 |
| `clawHealth` | float | 爪健康（100） |
| `clawRegrowTime` | float | 爪再生时间 |
| `corpsesSeen` | range | 见过的尸体数 |
| `badSleepAmount` | float | 睡眠不佳值 |
| `goodSleepTime` | float | 良好睡眠时间 |

### 移动 / 物理
| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `maxSpeed` | float | 最大移速 |
| `jumpSpeed` | float | 跳跃速度 |
| `moveForce` | float | 移动力 |
| `temporarySlowdown` | float | 临时减速 |
| `slowdownAmount` | float | 减速量 |
| `forceWalk` | bool | 强制步行 |

### 末日 / 背水一战相关
| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `triedRollingLastStand` | bool | 是否已判定背水一战 |
| `succesfullyRolledLastStand` | bool | 是否成功背水一战 |
| `lastStandTime` | float | 背水一战计时 |

> 注：以上为可序列化字段。`Body` 还有少量非存档公开字段也可能被 Tab 补全识别，完整清单以游戏内 `setbodyfield ` + **Tab** 为准

---

## 七、肢体名称（`amputate` / `setlimbfield` / `setbodyfield`(部位) 第一参数）

> 肢体名取自 `body.limbs` 数组（运行时），通过 `LimbByName()` 按 GameObject 名称匹配，汉化名由 `Locale.GetOther(肢体名)` 取得（即 other 区段里以肢体名为键的项），短名为 `肢体名+Short`。
>
> 代码中可确认的**关键索引含义**：

| 索引 | 代码中的作用 | 推断部位 |
| --- | --- | --- |
| `limbs[0]` | 受 `RemoveEye`/`Disfigure` 影响，承受脑部撞击 | 头部 |
| `limbs[1]` | 攻击挥动基准、骨折影响呼吸、内出血核心 | 躯干/胸部 |
| `limbs[2]` | 站立角度基准、昏迷掉落物生成点 | 下躯干/骨盆 |
| `limbs[5]` / `limbs[8]` | `bothHandsUnusable` 判定 | 左右手 |
| 腿部 | `legLimbs` 数组、`isLegLimb` | 双腿 |

> ⚠️ 实际可用的**英文肢体名**（如 `head`、`UpTorso`、`LowTorso`、各臂腿段）需在游戏内 `amputate ` 后按 **Tab** 获取，因角色类型不同而异。Limb 上的布尔属性 `isHead` / `isVital` / `isAbdomen` / `isArm` / `isLegLimb` 决定其判定类别。

---

## 八、Limb 字段（`setlimbfield <limb> <field> <value>` 用）

> 取自 `Limb` 类所有公开基础类型字段，运行时 Tab 补全。下表为从 `Limb.cs` 底部字段声明区**完整提取**的可用字段。类型 F=float、I=int、B=bool。

### 健康 / 损伤
| 字段 | 类型 | 含义（默认值） |
| --- | --- | --- |
| `skinHealth` | float | 皮肤健康（100） |
| `muscleHealth` | float | 肌肉健康（100） |
| `bleedAmount` | float | 出血量 |
| `pain` | float | 疼痛 |
| `infectionAmount` | float | 感染量 |
| `disinfectionTime` | float | 消毒持续时间 |
| `skinHealAmount` | float | 皮肤治疗量 |
| `bandageSlowAmount` | float | 绷带减缓出血量 |
| `furBloodAmount` | float | 毛发沾血量 |
| `shrapnel` | range | 弹片数量 |

### 状态布尔
| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `dislocated` | bool | 是否脱臼 |
| `broken` | bool | 是否骨折 |
| `splinted` | bool | 是否上夹板 |
| `infected` | bool | 是否感染 |
| `dismembered` | bool | 是否已截除 |
| `blockedBleeding` | bool | 是否止血（止血带阻断） |

### 计时 / 倍率
| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `dislocationTimer` | float | 脱臼恢复计时 |
| `boneHealTimer` | float | 骨折愈合计时 |
| `infectionSpeedMult` | float | 感染速度倍率（1） |
| `brokenPainMultiplier` | float | 骨折疼痛倍率 |
| `starvationHealthLossMult` | float | 饥饿掉血倍率（1） |
| `bandageMinigameSpeedMult` | float | 包扎小游戏速度倍率（1） |
| `horizontalTemporaryScale` | float | 临时横向缩放（1） |
| `weightVisualScaleMult` | float | 体重视觉缩放倍率 |

### 其它（结构属性，谨慎修改）
| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `baseMass` | float | 基础质量 |
| `distanceToHeart` | range | 到心脏距离 |
| `isVital` | bool | 是否要害部位 |
| `isHead` | bool | 是否头部 |
| `isAbdomen` | bool | 是否腹部 |
| `isArm` | bool | 是否手臂 |
| `isLegLimb` | bool | 是否腿部 |
| `generateHeat` | bool | 是否产热 |
| `strokeAffected` | bool | 是否受中风影响 |

> 注：`fullName` / `shortName` 为字符串名，由汉化取得，一般不手动改。

---

## 九、音效 ID（`playsound <id>` 用）

> 音效运行时从 `Resources/Sounds/` 扫描所有 AudioClip 生成，请在游戏内 `playsound ` 后按 **Tab** 获取全部。
>
> 下表为调用中**确认存在**的音效 ID（带数字后缀的为系列音效，N 表示编号）：

### 身体 / 动作
`switch` 切换手持 ｜ `combine` 合并物品 ｜ `waterpour` 倒水 ｜ `stretch` 伸展 ｜ `dogshake` 抖水 ｜ `burp` 打嗝 ｜ `exert1~4` 用力 ｜ `BSSwing1~4` 挥动 ｜ `BSFootstep1~4` 脚步 ｜ `bodyFall1~5` 身体坠地 ｜ `BoneBreak1~3` 骨折 ｜ `dislocation` 脱臼

### 战斗 / 创伤
`gore` / `gore1~5` 血腥 ｜ `disfigure` 毁容 ｜ `headhit` 头部撞击 ｜ `heartthump` 心跳 ｜ `heartthump-heavy` 重心跳 ｜ `heartthump-heavy-monitor` 监护仪心跳

### 医疗 / 使用
`splint` 夹板 ｜ `goo` 黏液 ｜ `boneweld` 骨焊 ｜ `syringe` 注射 ｜ `cream` 涂抹 ｜ `pills` 服药 ｜ `drink` 饮用 ｜ `combine` 合成

### 物品 / 环境
`drop` 掉落 ｜ `explosion` 爆炸 ｜ `BSFootstep`（含 Water 变体由 `RandomStepSound` 动态拼接）

> ⚠️ 以上为脚本可确认的部分。脚步、攻击挥击等还会按地形/武器从 AudioClip 数组随机取（如 `impactLarge`/`impactMedium`/`impactSmall`、`swingSounds`），这些是资源数组而非固定字符串 ID。完整可 `playsound` 的 ID 列表请以游戏内 Tab 为准
