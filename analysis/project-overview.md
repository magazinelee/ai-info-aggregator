# AI Info Aggregator - 项目分析报告

## 一、项目概述

这是一个 **AI 信息聚合器**，自动从多个数据源采集 AI 相关内容，通过 DeepSeek AI 打分筛选后生成每日摘要（Markdown 格式，适配 Obsidian）。

## 二、项目结构

```
ai-info-aggregator/
├── main.py              # 入口脚本
├── feeds.toml           # 数据源配置（43 个 RSS 源）
├── requirements.txt     # Python 依赖
├── .env.example         # 环境变量模板
├── src/                 # 核心源码
│   ├── feeds.py         # RSS 抓取
│   ├── scorer.py        # AI 打分与筛选
│   ├── writer.py        # Markdown 生成
│   └── history.py       # 历史去重管理
├── output/              # 生成的每日摘要（40+ 份）
├── data/
│   └── pushed.json      # 已处理文章记录
├── tests/               # 单元测试
├── .github/workflows/   # CI/CD 配置
└── docs/                # 文档
```

## 三、数据源总览（43 个）

项目通过 `feeds.toml` 配置了 **43 个 RSS 数据源**，分为 8 大类：

| 分类 | 数量 | 来源 |
|------|------|------|
| OPC/AI 赚钱案例 | 4 | Indie Hackers, Reddit r/SideProject, r/Entrepreneur, Reddit r/SideHustle |
| AI Newsletter | 8 | Ben's Bites, The Rundown AI, One Useful Thing, Zara's Newsletter, TLDR AI, The Batch, Latent Space, Lenny's Newsletter |
| AI 技术/模型 | 5 | Simon Willison's Blog, HuggingFace Blog, Hacker News Show HN, Reddit r/LocalLLaMA, GitHub Trending |
| 科技媒体（英文） | 3 | VentureBeat AI, TechCrunch AI, MIT Technology Review AI |
| 商业趋势 | 2 | Trends.vc, Product Hunt |
| AI + 电商 | 6 | Practical Ecommerce, Shopify Blog, Marketing AI Institute, SEJ Ecommerce, eCommerceFuel, eCommerceBytes |
| 中文 AI 媒体 | 7 | 量子位, 机器之心, 36氪, 少数派, 爱范儿, 极客公园, 晚点 LatePost |
| 微信公众号 | 8 | 数字生命卡兹克, 卡尔的AI沃茨, 饼干哥哥AGI, 刘小排r, 沃垠AI, AGI Hunt, 一泽Eze, 赛博禅心, 第二曲线增长 |

### 3.1 国际数据源（23 个）

#### OPC/AI 赚钱案例（4 个）
- **Indie Hackers** - 独立开发者社区
- **Reddit r/SideProject** - 副业项目分享
- **Reddit r/Entrepreneur** - 创业者社区
- **Reddit r/SideHustle** - 副业赚钱讨论

#### AI Newsletter（8 个）
- **Ben's Bites** - AI 行业日报
- **The Rundown AI** - AI 新闻速递
- **One Useful Thing** - Ethan Mollick 的 AI 实践博客
- **Zara's Newsletter** - AI 商业洞察
- **TLDR AI** - AI 技术日报
- **The Batch** - Andrew Ng 的 AI 周刊
- **Latent Space** - AI 工程深度分析
- **Lenny's Newsletter** - 产品与增长

#### AI 技术/模型（5 个）
- **Simon Willison's Blog** - AI 开发实践
- **HuggingFace Blog** - 开源模型动态
- **Hacker News Show HN** - 技术社区新项目
- **Reddit r/LocalLLaMA** - 本地大模型社区
- **GitHub Trending** - 热门开源项目

#### 科技媒体（英文）（3 个）
- **VentureBeat AI** - AI 商业新闻
- **TechCrunch AI** - 科技创业新闻
- **MIT Technology Review AI** - AI 深度报道

#### 商业趋势（2 个）
- **Trends.vc** - 创业趋势分析
- **Product Hunt** - 新产品发布

#### AI + 电商（6 个）
- **Practical Ecommerce** - 电商实务
- **Shopify Blog** - 电商平台动态
- **Marketing AI Institute** - AI 营销
- **SEJ Ecommerce** - 搜索引擎与电商
- **eCommerceFuel** - 电商社区
- **eCommerceBytes** - 电商行业资讯

### 3.2 中文数据源（20 个）

#### 中文 AI 媒体（7 个）
- **量子位** - AI 前沿报道
- **机器之心** - AI 技术深度
- **36氪** - 科技商业资讯
- **少数派** - 效率与工具
- **爱范儿** - 科技生活方式
- **极客公园** - 科技创新
- **晚点 LatePost** - 商业深度报道

#### 微信公众号（8+ 个，通过 WeWe RSS 桥接）
- 数字生命卡兹克
- 卡尔的AI沃茨
- 饼干哥哥AGI
- 刘小排r
- 沃垠AI
- AGI Hunt
- 一泽Eze
- 赛博禅心
- 第二曲线增长

> 微信公众号通过第三方 WeWe RSS 服务（部署在 Railway 上）将公众号内容转为 RSS 订阅。

## 四、数据处理流程

```
GitHub Actions (每日 07:00 北京时间触发)
        ↓
feeds.py → 抓取 43 个 RSS 源
        ↓
history.py → 排除 90 天内已处理的文章
        ↓
scorer.py → DeepSeek AI 打分（信息密度 × 实用性，0-10 分）
        ↓
scorer.py → AI 去重（保留同一事件最高分版本）
        ↓
writer.py → 生成每日摘要 Markdown（得分 ≥ 7 入选）
        ↓
Git 提交 → output/ 目录
```

## 五、关键技术细节

| 项目 | 说明 |
|------|------|
| AI 模型 | `deepseek-v4-flash`（代码实际调用，非 README 所述的 OpenRouter） |
| 筛选阈值 | 文章得分 ≥ 7 分入选；GitHub Trending ≥ 6 即可 |
| 内容分类 | OPC/AI 赚钱案例、AI+电商、AI 工具实操/Agent 工作流、AI 新技术/新模型、AI 投融资动态、AI 对行业的冲击 |
| 历史去重 | 维护 `data/pushed.json`，90 天滑动窗口避免重复推送 |
| 微信公众号 | 通过 WeWe RSS 服务（Railway 部署）将公众号转为 RSS |
| 成本优化 | 定时任务设置在 DeepSeek 折扣时段运行 |

## 六、自动化与运维

- **每日摘要**：`daily.yml` 工作流每日 23:00 UTC（07:00 北京时间）自动执行
- **WeWe RSS 保活**：`keepalive.yml` 每 2 小时 ping WeWe RSS 服务，防止休眠
- **运行记录**：自 2026 年 4 月起持续运行，`output/` 目录已有 40+ 份每日摘要
- **最新状态**：最新提交为 `daily digest 2026-05-11`，分支状态干净

## 七、技术栈

- **语言**：Python 3.11+
- **依赖库**：feedparser, openai, requests, python-dateutil
- **AI 服务**：DeepSeek API
- **CI/CD**：GitHub Actions
- **输出格式**：Markdown（含 YAML frontmatter，适配 Obsidian）
