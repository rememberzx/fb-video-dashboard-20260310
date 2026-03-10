# Eguoo 10-Day Reset：FB 视频素材参考分析报告（2026-03-10）

## 0) 执行说明
- 数据源：Facebook Ad Library（MCP 工具）
- 拉取日期：2026-03-10（Asia/Shanghai）
- 样本条件：
  - `display_format = VIDEO`
  - `is_active = true`（检查时点：2026-03-10）
  - `start_date <= 2026-02-24`（保证存活 >14 天）
  - 不同品牌（10 个不同 page）
- “新品牌阶段”判断口径（推断口径，不是官方标签）：
  - 以小体量 DTC 单品页、强直效文案、UGC/伪 UGC 画风为主
  - 尽量剔除传统大品牌感明显的账号

## 1) 最终 10 条可参考视频（已下载本地）

| # | Brand / Page | Ad ID | Start Date (UTC) | 存活天数* | 时长(秒) | 本地视频 | Ad Library |
|---|---|---:|---|---:|---:|---|---|
| 1 | Serene Herbs | 1826597971330365 | 2026-01-27 | 42 | 86.2 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/1826597971330365/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=1826597971330365 |
| 2 | Herbal Lane | 767182369146146 | 2026-01-21 | 48 | 105.1 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/767182369146146/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=767182369146146 |
| 3 | Nutralis | 802077735886458 | 2025-09-26 | 165 | 144.0 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/802077735886458/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=802077735886458 |
| 4 | True Nutra Plus | 1656158469073111 | 2026-01-12 | 57 | 261.3 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/1656158469073111/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=1656158469073111 |
| 5 | Bloomèa | 2336878200091271 | 2026-01-15 | 54 | 59.2 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/2336878200091271/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=2336878200091271 |
| 6 | SuperBonsai | 3122208654623456 | 2025-11-06 | 124 | 65.3 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/3122208654623456/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=3122208654623456 |
| 7 | ShopToplux | 1471494001275984 | 2026-02-18 | 20 | 82.8 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/1471494001275984/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=1471494001275984 |
| 8 | Organics Nature | 1320110009197238 | 2025-03-25 | 350 | 58.0 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/1320110009197238/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=1320110009197238 |
| 9 | Melissa Collins (Nutrively) | 802291459494158 | 2026-01-22 | 47 | 93.1 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/802291459494158/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=802291459494158 |
| 10 | The Lymphatic Health Journal | 1846893302669046 | 2026-02-23 | 15 | 99.0 | `/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad/1846893302669046/page_ad_2.mp4` | https://www.facebook.com/ads/library?id=1846893302669046 |

\* 存活天数按 2026-03-10 计算。

补充统计：
- 10/10 为竖版 9:16（720x1280）
- 平均时长 105.4s；中位数 89.7s
- 分布：`<75s` 3 条，`75-120s` 5 条，`>=120s` 2 条

## 2) 关键观察（Observation）
- O1：高频开头是“症状点名 + 强冲击词”，例如 bloated、swollen、parasite、toxin。
- O2：视觉常见“伪医学可视化”（器官/体内动画）+ 大字幕，1 秒内给冲突。
- O3：UGC/播客式口播占比高，镜头真实感优先于精修质感。
- O4：文案结构偏长，常见 60-120 秒，靠“症状清单 -> 机制解释 -> 产品引入 -> 保证/优惠”推进。
- O5：Offer 以 `Buy More Save More`、`15% OFF`、`Money Back Guarantee` 为主。
- O6：核心卖点集中在“排空/排毒/减胀/日常能量提升”，而非复杂成分科普。
- O7：评论截图、用户语句、类专家出镜用于快速建立信任。
- O8：平台存活 >14 天的素材，几乎都把 CTA 放在后半段反复出现。

## 3) 对 Eguoo 的可迁移推断（Inference）
- I1：你的产品“10 天周期”是天然脚本骨架，优先做“Day 1-3-7-10”进度叙事会比纯成分讲解更好卖。
- I2：Eguoo 的“Gentle & Cramp-Free + DigeZyme® + Probiotics”可直接对标市场痛点“怕刺激/怕肚痛/怕失控排便”。
- I3：你当前定价锚点（$29.99 vs $34.99）偏温和，建议叠加“周期打包 + 限时门槛”提高 AOV。
- I4：同类在前 3 秒非常激进，Eguoo 可采用“中等冲击 + 高可信画面”，避免过度夸张造成信任损耗。

## 4) Eguoo 视频脚本策略（建议版）

### 4.1 信息层级（固定顺序）
- 层级1：症状识别（你是不是每天胀、沉、排不干净）
- 层级2：机制说明（digestive drag + 菌群/酶支持）
- 层级3：10天协议（每天怎么做，何时有体感）
- 层级4：证据与安全（用户反馈、成分、FDA registered facility、ISO）
- 层级5：行动指令（从 1 盒开始 or 3 盒更稳）

### 4.2 素材矩阵（首轮）
- Track A（症状钩子，30-45s）：4 条
- Track B（10天过程，45-75s）：4 条
- Track C（评价/对比，35-60s）：4 条
- 每条做 2 个开头版本（激进词 / 温和词）=> 首轮共 24 个可投素材单元

### 4.3 可直接拍的 5 个脚本蓝本

#### 脚本 1：症状清单开场（35-45s）
- Hook（0-3s）："如果你饭后胀、早上重、厕所不顺，先别怪自己吃太多。"
- Body（4-20s）：快速列 3 个症状，切实拍腹胀/裤腰紧/精神差场景。
- Mechanism（21-30s）："很多人是消化效率掉了，不是意志力差。"
- Product（31-40s）：展示 10-Day Reset + DigeZyme® + Probiotics。
- CTA（41-45s）："先做 10 天，看 Day 3 和 Day 7 的变化。"

#### 脚本 2：10天日记（45-60s）
- Hook："我只做了 10 天，肚子轻很多。"
- Day beats：
  - Day1-2：排便节奏改善
  - Day3-5：餐后胀感下降
  - Day6-10：起床更轻、精神更稳
- Proof：体重/腰围/主观状态三选二展示。
- CTA："从 1 盒开始，想稳一点直接 3 盒。"

#### 脚本 3：误区反转（40-55s）
- Hook："你不需要更猛的泻剂，你需要更聪明的 reset。"
- 对比："刺激型清空" vs "酶+益生元的温和重建"。
- Product：强调 `Gentle & Cramp-Free`。
- CTA："不追求猛，追求可持续。10 天先验证。"

#### 脚本 4：评论回复体（30-45s）
- Hook：弹出真实评论截图（“有没有肚子疼？”）
- Reply："这是我们最常被问的问题。"
- 解释：温和配方 + 使用建议（早餐后/配水量）。
- CTA："担心刺激的人，先从 Starter 方案开始。"

#### 脚本 5：价格锚点 + 套装（30-40s）
- Hook："每天不到一杯咖啡的钱，做一次系统 reset。"
- Offer：1 盒试用 vs 3 盒推荐（强调连续周期体验更稳定）。
- 风险逆转：可放满意保证（若你后端支持）。
- CTA："今天下单，10 天后对比你的 Day 1 状态。"

## 5) 2 周投放测试节奏
- 第 1-3 天：广泛兴趣 + 低门槛转化事件，优先看 Hook 指标。
- 第 4-7 天：保留前 30% 素材，替换弱 Hook 版本。
- 第 8-10 天：加入评论回复体与 UGC 证据体，扩受众。
- 第 11-14 天：按 CPA/CTR/3s 留存综合评分，留下 3-5 条常青素材。

建议的创意止损线（可按你账户均值再校准）：
- 3 秒视频播放率显著低于账户均值 20%：停
- CTR（link）连续 2 天低于账户均值 25%：停
- 首购 CPA 高于账户目标 30% 且无回落：停

## 6) 合规与风控提醒
- 避免绝对化医疗承诺（如“治愈”“100% 修复器官”）。
- “寄生虫/毒素”类表达建议改为“supports cleansing/digestive comfort”，降低审核与信任风险。
- 使用用户证据时保留可核验来源，避免伪造评价。

## 7) 已产出文件
- 样本索引：`/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/sample_index.csv`
- 分析报告：`/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/analysis_report_zh.md`
- 本地素材目录：`/Users/zuoxiao/Documents/CodexProjects/use case/outputs/fb_reference_20260310/by_ad`
