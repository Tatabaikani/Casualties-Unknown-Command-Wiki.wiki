# 液体 ID 与汉化对照表

> - **用途**：液体 ID 用于控制台指令 `addliquid <液体id> <毫升量>`，向主手所持的液体容器注入液体。
> - **汉化键名（localeName）**：游戏取中文名时用的是 `localeName`，**不一定等于液体 ID**。下表中凡 localeName 与 ID 不同的，已用 **粗体** 标出，做汉化时请以 localeName 为准去 Lang 文件查改。
> - **可注射**：标注的液体可装入注射器/注射类容器，通过 `onHealthUse` 对肢体生效。
> - 备注里标 ⚠️ 的中文名为参考译名，建议用 `loglocale other <localeName>` 在游戏内复核。

## 一、水与饮品

| 液体 ID | 汉化键名 localeName | 中文名 | 可注射 | 备注 |
| --- | --- | --- | --- | --- |
| `water` | **cleanwater** | 过滤水 | | ID 与键名不同 |
| `carbonatedwater` | carbonatedwater | 碳酸水 | | |
| `milk` | milk | 牛奶 | | |
| `soda` | soda | 汽水 | | |
| `energydrink` | energydrink | 能量饮料 | | 对该种族有毒 |
| `sportsdrink` | sportsdrink | 运动饮料 | | |
| `coffee` | coffee | 咖啡 | | 含咖啡因 |
| `applejuice` | applejuice | 苹果汁 | | |
| `orangejuice` | orangejuice | 橘汁 | | |
| `lemonade` | lemonade | 柠檬水 | | |
| `icetea` | **icedtea** | 冰茶 | | ID 与键名不同，⚠️ 待核对 |
| `soup` | soup | 汤 | | |
| `chocolatemilk` | chocolatemilk | 巧克力奶 | | |
| `cereal` | cereal | 麦片（奶） | | |
| `icecream` | icecream | 冰激凌 | | 降体温 |
| `yogurt` | yogurt | 酸奶 | | |
| `powderedmilk` | powderedmilk | 奶粉 | | 需热水溶解 |
| `urine` | urine | 柠檬水* | | *汉化文件里 urine 显示为"柠檬水"（疑似游戏内整蛊文案），实为尿液 |

## 二、调味与杂项食用液

| 液体 ID | 汉化键名 localeName | 中文名 | 可注射 | 备注 |
| --- | --- | --- | --- | --- |
| `ketchup` | ketchup | 番茄酱 | | 调味 |
| `hotsauce` | hotsauce | 辣酱 | | 升体温 |
| `oliveoil` | oliveoil | 橄榄油 | | 脂肪 |
| `fat` | fat | 脂肪 | | ⚠️ 待核对 |
| `producejuice` | producejuice | 果蔬榨汁 | | ⚠️ 待核对 |
| `refinedjuice` | refinedjuice | 精炼果汁 | | ⚠️ 待核对 |
| `sap` | sap | 树液 | | ⚠️ 待核对 |

## 三、阿片类与止痛（多为可注射）

| 液体 ID | 汉化键名 localeName | 中文名 | 可注射 | 备注 |
| --- | --- | --- | --- | --- |
| `morphine` | morphine | 吗啡 | ✅ | |
| `opium` | opium | 鸦片 | ✅ | |
| `heroin` | heroin | 海洛因 | ✅ | |
| `fentanyl` | fentanyl | 芬太尼 | ✅ | 极强阿片 |
| `painkillers` | painkillers | 止痛药 | | |
| `naloxone` | naloxone | 纳洛酮 | ✅ | 阿片拮抗 |
| `naltrexone` | naltrexone | 纳曲酮 | | 阿片拮抗 |

## 四、兴奋剂

| 液体 ID | 汉化键名 localeName | 中文名 | 可注射 | 备注 |
| --- | --- | --- | --- | --- |
| `highgradestimulant` | highgradestimulant | 高级兴奋剂 | ✅ | ⚠️ 待核对 |
| `midgradestimulant` | midgradestimulant | 中级兴奋剂 | ✅ | ⚠️ 待核对 |
| `lowgradestimulant` | lowgradestimulant | 低级兴奋剂 | ✅ | ⚠️ 待核对 |

## 五、医疗 / 急救药剂（多为可注射）

| 液体 ID | 汉化键名 localeName | 中文名 | 可注射 | 备注 |
| --- | --- | --- | --- | --- |
| `lrdserum` | lrdserum | LRD血清 | | LRD 装置专用 |
| `biochem` | biochem | 生化制剂 | ✅ | ⚠️ 待核对 |
| `ceftriaxone` | ceftriaxone | 头孢曲松 | ✅ | 抗生素/消毒 |
| `antibiotics` | antibiotics | 抗生素 | | |
| `antiserum` | antiserum | 抗血清 | ✅ | |
| `antivenom` | antivenom | 抗蛇毒血清 | ✅ | 解血毒 |
| `antirad` | antirad | 抗辐射剂 | | |
| `keratinbooster` | keratinbooster | 角蛋白增强剂 | ✅ | 促爪再生 |
| `procoagulant` | procoagulant | 促凝血剂 | ✅ | ⚠️ 待核对 |
| `epinephrine` | epinephrine | 肾上腺素 | ✅ | ⚠️ 待核对 |
| `oxyline` | oxyline | 氧合剂 | ✅ | ⚠️ 待核对 |
| `sodiumnitroprusside` | sodiumnitroprusside | 硝普纳 | ✅ | 降压 |
| `vasopressin` | vasopressin | 血管加压素 | ✅ | 升压 |
| `amiodarone` | amiodarone | 胺碘酮 | ✅ | 抗心律失常 |
| `streptokinase` | streptokinase | 链激酶 | ✅ | 溶栓 |
| `saline` | saline | 生理盐水 | ✅ | |
| `ringersolution` | ringersolution | 林格氏液 | ✅ | |
| `reliefcream` | reliefcream | 镇痛膏 | | 外用消毒 |
| `woundglue` | woundglue | 伤口粘合胶 | | 外用消毒 |
| `disinfectant` | disinfectant | 消毒剂 | | 外用 |
| `alcohol` | alcohol | 酒精 | | 可消毒 |
| `bleach` | bleach | 漂白剂 | | 消毒/有害，饮用可致命 |

## 六、血液类（可注射）

| 液体 ID | 汉化键名 localeName | 中文名 | 可注射 | 备注 |
| --- | --- | --- | --- | --- |
| `blood` | blood | 血液 | ✅ | ⚠️ 待核对 |
| `redblood` | redblood | 红细胞血 | ✅ | ⚠️ 待核对 |
| `alienblood` | alienblood | 异形血 | ✅ | ⚠️ 待核对 |

## 七、精神 / 神经类

| 液体 ID | 汉化键名 localeName | 中文名 | 可注射 | 备注 |
| --- | --- | --- | --- | --- |
| `braingrow` | braingrow | 增脑剂 | | 增脑/有副作用 |
| `mindwipe` | mindwipe | 精神抹除剂 | | |
| `antidepressants` | antidepressants | 抗抑郁药 | | |
| `sleepingpills` | sleepingpills | 安眠药 | | |
| `chloroform` | chloroform | 三氯甲烷 | ✅ | 致昏迷 |

## 八、有害 / 环境液体

| 液体 ID | 汉化键名 localeName | 中文名 | 可注射 | 备注 |
| --- | --- | --- | --- | --- |
| `radwater` | radwater | 过滤水* | | *汉化显示"过滤水"，实含微量辐射 |
| `mercury` | mercury | 汞 | | 剧毒 |
| `mold` | mold | 霉菌 | | 致病 |
| `groundwater` | groundwater | 地下水 | | ⚠️ 待核对 |
| `dirtywater` | dirtywater | 脏水 | | ⚠️ 待核对 |
| `oil` | oil | 油 | | ⚠️ 待核对 |
| `lumalgae` | **algae** | 发光藻类 | | ID 与键名不同，⚠️ 待核对 |
| `soap` | soap | 肥皂水 | | ⚠️ 待核对 |