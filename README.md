# KerbalAtomics Methane Propellant Modes

为 KerbalAtomics 的核发动机增加一个仅限编辑器的 B9PartSwitch 工质切换：
**液态氢（默认，原厂配置）** 与 **液态甲烷**。

## 依赖 / Requirements

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| Kerbal Space Program | 1.12.x |  |
| [KerbalAtomics](https://github.com/post-kerbin-mining-corporation/KerbalAtomics) | 1.3.4 | 必需 |
| [B9PartSwitch](https://github.com/blowfishpro/B9PartSwitch) | 2.20.0 | 必需 |
| [CommunityResourcePack](https://github.com/BobPalmer/CommunityResourcePack) | 1.4.2 | 必需（提供 `LqdMethane`） |
| [Waterfall](https://github.com/post-kerbin-mining-corporation/Waterfall) | 0.10.2 | 可选，甲烷模式尾焰 |
| [ReStockPlus](https://github.com/post-kerbin-mining-corporation/ReStockPlus) | 最新版 | 可选，Cherenkov 双模式尾焰 |

## 安装 / Installation

将 `KerbalAtomicsMethaneModes` 文件夹放入 `GameData/`。

## 使用 / Usage

在 VAB/SPH 中选择任意 KerbalAtomics 核发动机，在 PAW（部件操作窗口）中
使用 **工质 / Propellant** 切换器：

- 液态氢：浅蓝色按钮（原厂配置，默认）；
- 液态甲烷：青绿色按钮；
- 带补燃模式的发动机使用双色按钮（燃料色 + 氧化剂蓝）。

切换仅在编辑器内可用；飞行中不可切换。已有飞船默认保持液态氢模式。

## 平衡 / Balance

| 项目 | 甲烷模式 |
| --- | --- |
| 干质量 | 不变（+0%） |
| 价格 | +5% |
| 主模式推力 | 液氢模式的 135.7% |
| 主模式比冲 | 液氢模式的 75.7%（整条 `atmosphereCurve` 同比缩放） |
| 补燃模式推力 | 液氢补燃模式的 150% |
| 补燃模式比冲 | 液氢补燃模式的 80% |
| 补燃混合比 | `LqdMethane` : `Oxidizer` = 3 : 1 |

- `ntr-gc-25-2`（开式气芯）甲烷模式保留 `EnrichedUranium` 消耗，ratio 由 0.0001
  调整为 0.0006，以保持与液氢模式相同的铀质量分数。
- 数据层数值保留 3 位小数；游戏内 tooltip 的推力/比冲显示值截断小数。

## Waterfall 尾焰 / Plumes

安装 Waterfall 后，甲烷模式会自动使用专用尾焰：

| 发动机 | 甲烷模式尾焰 |
| --- | --- |
| 固态堆芯钟形喷管 | 明亮白炽核心 + 橙黄色外焰 |
| 固态堆芯气尖（`sc-375-1`） | 明亮白炽核心 + 橙黄色外焰 |
| 甲烷补燃模式 | 蓝紫/蓝白/粉紫 methalox |
| 闭式气芯（`gc-25-1`、`gc-25-3`） | 明亮白炽核心 + 橙黄色主焰 |
| 开式气芯（`gc-25-2`） | 白热核心 + 极亮橙黄色外焰 |
| 涡轮泵排气（vernier） | 暖白/琥珀色小尾焰 |

**ReStockPlus Cherenkov**：安装 Waterfall、ReStockPlus、KerbalAtomics 与
KerbalAtomicsLH2NTRModSupport 后，Cherenkov 的 LF / LH2 模式会自动使用与 NERV
相同的尾焰。

## 注意 / Notes

- 仅支持 KSP 1.12.x 与 B9PartSwitch 2.x。
- 飞行中不可切换。
- 如果其他 mod 也修改这些发动机的 `ModuleEnginesFX` 数据，请只保留一个工质切换补丁。
- Waterfall 未安装时，甲烷模式使用原液氢尾焰。
- Cherenkov 尾焰补丁需要 KerbalAtomicsLH2NTRModSupport 提供的双模式支持。

## 数值表 / Numbers

| 发动机 | 模式 | 推力 kN（真空） | 比冲 s（真空 / 海平面） | 干质量 t | 价格 |
| --- | --- | --- | --- | --- | --- |
| ntr-sc-0625-1 | 液态氢 | 12 | 935 / 180 | 0.35 | 12000 |
| ntr-sc-0625-1 | 液态甲烷 | 16.284 | 707.795 / 136.26 | 0.35 | 12600 |
| ntr-sc-125-1 | 液态氢 | 67 | 950 / 190 | 2.3 | 19000 |
| ntr-sc-125-1 | 液态甲烷 | 90.919 | 719.15 / 143.83 | 2.3 | 19950 |
| ntr-sc-125-1 | 液氢补燃 | 160 | 530 / 145 | 2.3 | 19000 |
| ntr-sc-125-1 | 甲烷补燃 | 240 | 424 / 116 | 2.3 | 19950 |
| ntr-sc-125-2 | 液态氢 | 80 | 750 / 340 | 1.8 | 17000 |
| ntr-sc-125-2 | 液态甲烷 | 108.56 | 567.75 / 257.38 | 1.8 | 17850 |
| ntr-sc-125-2 | 液氢补燃 | 180 | 500 / 290 | 1.8 | 17000 |
| ntr-sc-125-2 | 甲烷补燃 | 270 | 400 / 232 | 1.8 | 17850 |
| ntr-sc-25-1 | 液态氢 | 310 | 925 / 320 | 10.5 | 50000 |
| ntr-sc-25-1 | 液态甲烷 | 420.67 | 700.225 / 242.24 | 10.5 | 52500 |
| ntr-sc-25-1 | 液氢补燃 | 775 | 540 / 300 | 10.5 | 50000 |
| ntr-sc-25-1 | 甲烷补燃 | 1162.5 | 432 / 240 | 10.5 | 52500 |
| ntr-sc-375-1 | 液态氢 | 1450 | 875 / 800 | 25 | 120000 |
| ntr-sc-375-1 | 液态甲烷 | 1967.65 | 662.375 / 605.6 | 25 | 126000 |
| ntr-sc-375-1 | 液氢补燃 | 4350 | 500 / 465 | 25 | 120000 |
| ntr-sc-375-1 | 甲烷补燃 | 6525 | 400 / 372 | 25 | 126000 |
| ntr-gc-25-1 | 液态氢 | 820 | 1625 / 560 | 11 | 115000 |
| ntr-gc-25-1 | 液态甲烷 | 1112.74 | 1230.125 / 423.92 | 11 | 120750 |
| ntr-gc-25-2 | 液态氢 | 1540 | 2850 / 1150 | 16 | 152000 |
| ntr-gc-25-2 | 液态甲烷 | 2089.78 | 2157.45 / 870.55 | 16 | 159600 |
| ntr-gc-25-3 | 液态氢 | 1950 | 1250 / 1170 | 12 | 155000 |
| ntr-gc-25-3 | 液态甲烷 | 2646.15 | 946.25 / 885.69 | 12 | 162750 |

> 液氢数据来自 KerbalAtomics 1.3.4；甲烷数据为本补丁计算值。

## 文件结构 / Layout

```
KerbalAtomicsMethaneModes/
├── Patches/
│   ├── KerbalAtomicsMethaneModes.cfg
│   └── Waterfall/
│       ├── KerbalAtomicsMethaneWaterfall.cfg
│       ├── ReStockPlusCherenkovWaterfall.cfg
│       └── Templates/waterfall-ka-ntr-ch4-*.cfg
├── Localization/
│   ├── en-us.cfg
│   └── zh-cn.cfg
├── Versioning/
│   └── KerbalAtomicsMethaneModes.version
└── README.md
```

## English

Editor-only B9PartSwitch propellant switch for all KerbalAtomics nuclear engines:
liquid hydrogen (stock) or liquid methane. Methane mode keeps dry mass unchanged,
costs +5% and provides 135.7% thrust at 75.7% Isp (150% / 80% for the LOx-augmented
mode, with a 3:1 LqdMethane/Oxidizer mixture). Optional Waterfall plumes are included
for all methane modes, plus a NERV-style Cherenkov plume patch for ReStockPlus.

## 许可与致谢 / License & Credits

本模组的配置文件以 **CC BY-NC-SA 4.0** 发布，完整许可文本见根目录 `LICENSE`。

- 包含/派生自 **KerbalAtomics**（© 2019 Chris Adderley）的非美术配置；KerbalAtomics 的美术资源（`.mu/.dds/.png`）为 All Rights Reserved，本包未包含。
- 引用 **ReStockPlus** 的模型/效果与 **Waterfall** 的模板/着色器；它们由对应模组提供，遵循各自许可，本包不包含其资源。
- 开发过程中使用 **DeepSeek-V4.1-Flash** 辅助生成和校验配置。
