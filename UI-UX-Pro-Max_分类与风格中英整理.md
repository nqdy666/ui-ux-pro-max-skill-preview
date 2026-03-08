# UI UX Pro Max 分类与风格（中英对照整理）

- 项目来源: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- 解析依据:
  - `README.md`
  - `.claude/skills/ui-ux-pro-max/SKILL.md`
- 说明: 本文按仓库 MD 文档提取并整理分类、风格与描述，附中文翻译。

## 1. 分类总览（Categories）

### 1.1 规则优先级分类（Rule Categories by Priority）

| Priority | Category (EN) | 分类（中文） | Impact | Domain | Description (ZH) |
|---|---|---|---|---|---|
| 1 | Accessibility | 可访问性 | CRITICAL | ux | 确保对比度、焦点、键盘导航、语义与辅助技术可用性。 |
| 2 | Touch & Interaction | 触控与交互 | CRITICAL | ux | 保证点击命中区域、交互反馈、异步状态与操作可预期。 |
| 3 | Performance | 性能 | HIGH | ux | 优化图像、动效与内容稳定性，减少卡顿与跳动。 |
| 4 | Layout & Responsive | 布局与响应式 | HIGH | ux | 确保多设备布局一致、可读、无横向溢出。 |
| 5 | Typography & Color | 排版与配色 | MEDIUM | typography, color | 统一字号、行高、字重与颜色体系，提升可读性与品牌感。 |
| 6 | Animation | 动画 | MEDIUM | ux | 控制动效时长与性能，兼顾流畅与可访问性。 |
| 7 | Style Selection | 风格选择 | MEDIUM | style, product | 根据产品类型匹配视觉风格并保持全局一致。 |
| 8 | Charts & Data | 图表与数据 | LOW | chart | 按数据特征选择图表，兼顾可读性与无障碍替代。 |

### 1.2 行业推理分类（Industry-Specific Reasoning Categories）

| Category (EN) | 分类（中文） | Examples (EN) | 示例（中文） |
|---|---|---|---|
| Tech & SaaS | 科技与 SaaS | SaaS, Micro SaaS, B2B Enterprise, Developer Tools, AI/Chatbot Platform | SaaS、微型 SaaS、企业 B2B、开发者工具、AI/聊天机器人平台 |
| Finance | 金融 | Fintech, Banking, Crypto, Insurance, Trading Dashboard | 金融科技、银行、加密、保险、交易看板 |
| Healthcare | 医疗健康 | Medical Clinic, Pharmacy, Dental, Veterinary, Mental Health | 诊所、药房、牙科、宠物医疗、心理健康 |
| E-commerce | 电商 | General, Luxury, Marketplace, Subscription Box | 综合电商、奢侈品、平台型市场、订阅盒子 |
| Services | 服务业 | Beauty/Spa, Restaurant, Hotel, Legal, Consulting | 美业/水疗、餐饮、酒店、法律、咨询 |
| Creative | 创意行业 | Portfolio, Agency, Photography, Gaming, Music Streaming | 作品集、创意机构、摄影、游戏、音乐流媒体 |
| Emerging Tech | 新兴技术 | Web3/NFT, Spatial Computing, Quantum Computing, Autonomous Systems | Web3/NFT、空间计算、量子计算、自治系统 |

### 1.3 风格大类（Style Families）

| Family (EN) | 大类（中文） | Count | Description (EN) | 描述（中文） |
|---|---:|---:|---|---|
| General Styles | 通用风格 | 49 | Broad visual languages for websites/apps across industries | 适用于多数网站/应用场景的通用视觉语言 |
| Landing Page Styles | 落地页风格 | 8 | Conversion and storytelling patterns for landing pages | 面向转化与叙事的落地页结构风格 |
| BI/Analytics Dashboard Styles | BI/分析看板风格 | 10 | Data-heavy visual strategies for dashboards | 面向数据分析与监控看板的视觉策略 |

## 2. 67 种风格（Styles）中英对照

### 2.1 General Styles (49)

| # | Style (EN) | 风格（中文） | Best For (EN) | 适用场景（中文） |
|---:|---|---|---|---|
| 1 | Minimalism & Swiss Style | 极简与瑞士风 | Enterprise apps, dashboards, documentation | 企业应用、看板、文档站 |
| 2 | Neumorphism | 新拟态 | Health/wellness apps, meditation platforms | 健康/疗愈应用、冥想平台 |
| 3 | Glassmorphism | 玻璃拟态 | Modern SaaS, financial dashboards | 现代 SaaS、金融看板 |
| 4 | Brutalism | 粗野主义 | Design portfolios, artistic projects | 设计作品集、艺术项目 |
| 5 | 3D & Hyperrealism | 3D 与超写实 | Gaming, product showcase, immersive | 游戏、产品展示、沉浸式体验 |
| 6 | Vibrant & Block-based | 高饱和块面风 | Startups, creative agencies, gaming | 初创产品、创意机构、游戏 |
| 7 | Dark Mode (OLED) | 深色模式（OLED） | Night-mode apps, coding platforms | 夜间应用、编程平台 |
| 8 | Accessible & Ethical | 可访问与伦理设计 | Government, healthcare, education | 政务、医疗、教育 |
| 9 | Claymorphism | 黏土拟态 | Educational apps, children's apps, SaaS | 教育应用、儿童应用、SaaS |
| 10 | Aurora UI | 极光 UI | Modern SaaS, creative agencies | 现代 SaaS、创意机构 |
| 11 | Retro-Futurism | 复古未来主义 | Gaming, entertainment, music platforms | 游戏、娱乐、音乐平台 |
| 12 | Flat Design | 扁平化设计 | Web apps, mobile apps, startup MVPs | Web/移动应用、初创 MVP |
| 13 | Skeuomorphism | 拟物化 | Legacy apps, gaming, premium products | 经典应用、游戏、高端产品 |
| 14 | Liquid Glass | 液态玻璃风 | Premium SaaS, high-end e-commerce | 高端 SaaS、高端电商 |
| 15 | Motion-Driven | 动效驱动 | Portfolio sites, storytelling platforms | 作品集站、叙事型网站 |
| 16 | Micro-interactions | 微交互风格 | Mobile apps, touchscreen UIs | 移动应用、触屏界面 |
| 17 | Inclusive Design | 包容性设计 | Public services, education, healthcare | 公共服务、教育、医疗 |
| 18 | Zero Interface | 零界面 | Voice assistants, AI platforms | 语音助手、AI 平台 |
| 19 | Soft UI Evolution | 软性 UI 进化版 | Modern enterprise apps, SaaS | 现代企业应用、SaaS |
| 20 | Neubrutalism | 新粗野主义 | Gen Z brands, startups, Figma-style | Z 世代品牌、初创产品 |
| 21 | Bento Box Grid | 便当盒网格 | Dashboards, product pages, portfolios | 看板、产品页、作品集 |
| 22 | Y2K Aesthetic | 千禧年美学 | Fashion brands, music, Gen Z | 时尚品牌、音乐、Z 世代 |
| 23 | Cyberpunk UI | 赛博朋克 UI | Gaming, tech products, crypto apps | 游戏、科技产品、加密应用 |
| 24 | Organic Biophilic | 有机亲生物风 | Wellness apps, sustainability brands | 健康应用、可持续品牌 |
| 25 | AI-Native UI | AI 原生 UI | AI products, chatbots, copilots | AI 产品、聊天机器人、副驾工具 |
| 26 | Memphis Design | 孟菲斯风格 | Creative agencies, music, youth brands | 创意机构、音乐、年轻品牌 |
| 27 | Vaporwave | 蒸汽波风格 | Music platforms, gaming, portfolios | 音乐平台、游戏、作品集 |
| 28 | Dimensional Layering | 层次维度叠加 | Dashboards, card layouts, modals | 看板、卡片布局、弹窗 |
| 29 | Exaggerated Minimalism | 强化极简主义 | Fashion, architecture, portfolios | 时尚、建筑、作品集 |
| 30 | Kinetic Typography | 动态字体设计 | Hero sections, marketing sites | 首屏视觉、营销站点 |
| 31 | Parallax Storytelling | 视差叙事 | Brand storytelling, product launches | 品牌叙事、产品发布 |
| 32 | Swiss Modernism 2.0 | 瑞士现代主义 2.0 | Corporate sites, architecture, editorial | 企业站、建筑、编辑内容 |
| 33 | HUD / Sci-Fi FUI | HUD/科幻未来界面 | Sci-fi games, space tech, cybersecurity | 科幻游戏、航天科技、网络安全 |
| 34 | Pixel Art | 像素艺术风 | Indie games, retro tools, creative | 独立游戏、复古工具、创意项目 |
| 35 | Bento Grids | 便当网格 | Product features, dashboards, personal | 产品特性页、看板、个人站 |
| 36 | Spatial UI (VisionOS) | 空间界面（VisionOS） | Spatial computing apps, VR/AR | 空间计算应用、VR/AR |
| 37 | E-Ink / Paper | 墨水屏/纸感风 | Reading apps, digital newspapers | 阅读应用、数字报刊 |
| 38 | Gen Z Chaos / Maximalism | Z 世代混沌/极繁 | Gen Z lifestyle, music artists | Z 世代生活方式、音乐人品牌 |
| 39 | Biomimetic / Organic 2.0 | 仿生有机 2.0 | Sustainability tech, biotech, health | 可持续科技、生物科技、健康 |
| 40 | Anti-Polish / Raw Aesthetic | 去精修原生美学 | Creative portfolios, artist sites | 创意作品集、艺术家网站 |
| 41 | Tactile Digital / Deformable UI | 触感数字/可变形 UI | Modern mobile apps, playful brands | 现代移动应用、活力品牌 |
| 42 | Nature Distilled | 自然提炼风 | Wellness brands, sustainable products | 健康品牌、可持续产品 |
| 43 | Interactive Cursor Design | 交互光标设计 | Creative portfolios, interactive | 创意作品集、交互型网站 |
| 44 | Voice-First Multimodal | 语音优先多模态 | Voice assistants, accessibility apps | 语音助手、无障碍应用 |
| 45 | 3D Product Preview | 3D 产品预览 | E-commerce, furniture, fashion | 电商、家居、时尚 |
| 46 | Gradient Mesh / Aurora Evolved | 渐变网格/进化极光 | Hero sections, backgrounds, creative | 首屏、背景、创意页面 |
| 47 | Editorial Grid / Magazine | 编辑网格/杂志风 | News sites, blogs, magazines | 新闻站、博客、杂志 |
| 48 | Chromatic Aberration / RGB Split | 色差/RGB 分离 | Music platforms, gaming, tech | 音乐平台、游戏、科技产品 |
| 49 | Vintage Analog / Retro Film | 复古模拟/胶片风 | Photography, music/vinyl brands | 摄影、音乐/黑胶品牌 |

### 2.2 Landing Page Styles (8)

| # | Style (EN) | 风格（中文） | Best For (EN) | 适用场景（中文） |
|---:|---|---|---|---|
| 1 | Hero-Centric Design | 首屏主导设计 | Products with strong visual identity | 强视觉识别产品 |
| 2 | Conversion-Optimized | 转化优化型 | Lead generation, sales pages | 获客页面、销售页 |
| 3 | Feature-Rich Showcase | 功能展示型 | SaaS, complex products | SaaS、复杂产品 |
| 4 | Minimal & Direct | 极简直达型 | Simple products, apps | 简单产品、轻应用 |
| 5 | Social Proof-Focused | 社会证明型 | Services, B2C products | 服务类、B2C 产品 |
| 6 | Interactive Product Demo | 交互演示型 | Software, tools | 软件、工具型产品 |
| 7 | Trust & Authority | 信任与权威型 | B2B, enterprise, consulting | B2B、企业、咨询 |
| 8 | Storytelling-Driven | 叙事驱动型 | Brands, agencies, nonprofits | 品牌站、机构站、公益组织 |

### 2.3 BI/Analytics Dashboard Styles (10)

| # | Style (EN) | 风格（中文） | Best For (EN) | 适用场景（中文） |
|---:|---|---|---|---|
| 1 | Data-Dense Dashboard | 高密度数据看板 | Complex data analysis | 复杂数据分析 |
| 2 | Heat Map & Heatmap Style | 热力图风格 | Geographic/behavior data | 地理分布/行为数据 |
| 3 | Executive Dashboard | 高管仪表盘 | C-suite summaries | 管理层汇总视图 |
| 4 | Real-Time Monitoring | 实时监控看板 | Operations, DevOps | 运营监控、DevOps |
| 5 | Drill-Down Analytics | 下钻分析看板 | Detailed exploration | 深度分析探索 |
| 6 | Comparative Analysis Dashboard | 对比分析看板 | Side-by-side comparisons | 并列对比分析 |
| 7 | Predictive Analytics | 预测分析看板 | Forecasting, ML insights | 预测场景、机器学习洞察 |
| 8 | User Behavior Analytics | 用户行为分析看板 | UX research, product analytics | UX 研究、产品分析 |
| 9 | Financial Dashboard | 金融财务看板 | Finance, accounting | 金融与会计分析 |
| 10 | Sales Intelligence Dashboard | 销售智能看板 | Sales teams, CRM | 销售团队、CRM |

## 3. 技能描述（Skill Description）中英对照

### 3.1 仓库 README 核心描述

- EN: `An AI skill that provides design intelligence for building professional UI/UX across multiple platforms and frameworks.`
- ZH: 一个 AI 技能，为多平台、多框架的专业 UI/UX 构建提供设计智能支持。

### 3.2 SKILL.md 描述（Frontmatter）

- EN: `UI/UX design intelligence... Actions: plan, build, create, design, implement, review, fix, improve, optimize...`
- ZH: UI/UX 设计智能能力，覆盖多风格、多配色、多字体与多技术栈，支持规划、构建、设计、实现、评审、修复与优化 UI/UX 任务。

## 4. 补充说明

- 本文“分类”包含三层: 规则分类、行业分类、风格大类。
- 本文“风格”来自 README 的 `Available Styles (67)` 全量条目。
- 如需，我可以继续生成下一版：把每个风格再补充「关键词」「反模式」「推荐组件」三列。
