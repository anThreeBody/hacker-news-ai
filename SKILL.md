---
name: hacker-news-ai
description: 从 Hacker News 筛选 AI 相关的热门新闻，点击获取详细内容，高效获取英文 AI 技术动态
---

# Hacker News AI Fetcher - Hacker News AI新闻获取工具

## 简介

从Hacker News筛选AI相关的热门新闻，点击获取详细内容，高效获取英文AI技术动态。

## 何时使用

- 需要获取英文AI技术新闻时
- 作为AI新闻聚合的来源之一
- 用户询问"今天有什么AI新闻？"

## 核心页面

**Hacker News**：
```
https://news.ycombinator.com/
```

**筛选AI新闻的方法**：
1. 从首页快照中筛选包含AI关键词的热门新闻
2. 搜索AI相关关键词
3. 访问Hacker News的AI分页

## 执行流程

### Step 1: 访问Hacker News首页

```bash
browser:
  action: open
  url: https://news.ycombinator.com/
```

### Step 2: 获取页面快照

```bash
browser:
  action: snapshot
```

### Step 3: 筛选AI相关热门新闻

从快照中筛选包含以下关键词的新闻：

| 关键词 | 说明 |
|--------|------|
| AI | 人工智能 |
| LLM | 大语言模型 |
| GPT | OpenAI GPT系列 |
| Claude | Anthropic Claude |
| Gemini | Google Gemini |
| OpenAI | OpenAI相关 |
| Anthropic | Anthropic相关 |
| machine learning | 机器学习 |
| deep learning | 深度学习 |
| agent | AI Agent |
| model | 模型发布 |

### Step 4: 评估热度

根据Hacker News的排名和得分判断热度：

| 排名 | 热度 | 说明 |
|:---:|:---:|------|
| 前5 | ⭐⭐⭐⭐⭐ | 超级热门 |
| 6-15 | ⭐⭐⭐⭐ | 非常热门 |
| 16-30 | ⭐⭐⭐ | 比较热门 |
| 30+ | ⭐⭐ | 一般 |

### Step 5: 点击获取详细内容（关键步骤）

对每条热门AI新闻，点击链接获取原文详情：

```bash
browser:
  action: click
  ref: [新闻链接的ref]
```

然后获取页面内容：

```bash
browser:
  action: snapshot
```

### Step 6: 提取关键信息

从原文页面提取：

| 字段 | 说明 |
|------|------|
| 标题 | title |
| 链接 | url |
| 来源网站 | source |
| 内容摘要 | content |
| HN讨论数 | comments |

### Step 7: 返回HN列表继续

获取详情后，返回HN列表继续处理其他新闻：

```bash
browser:
  action: navigate_back
```

或者打开新页面：

```bash
browser:
  action: open
  url: https://news.ycombinator.com/
```

## 搜索Hacker News（备选方案）

当需要特定主题时，使用百度搜索：

```
百度搜索: site:news.ycombinator.com AI
百度搜索: Hacker News OpenAI GPT
百度搜索: news.ycombinator.com Claude
百度搜索: "Hacker News" AI agent
```

## 输出格式

### Hacker News AI新闻

```markdown
## 🇺🇸 Hacker News AI热门（YYYY-MM-DD）

### 🔥 超级热门（排名1-5）

1. **[新闻标题]**
   - 来源：xxx.com | HN排名：第X名 | 讨论：X条
   - 摘要：...
   - 🔗 [HN讨论](https://news.ycombinator.com/item?id=xxx) | [原文](url)

### ⭐ 高热度（排名6-15）

2. **[新闻标题]**
   - 来源：xxx.com | HN排名：第X名
   - 摘要：...
   - 🔗 [HN讨论](url)

...
```

## 常用Hacker News相关页面

| 页面 | URL | 说明 |
|------|-----|------|
| 首页 | https://news.ycombinator.com/ | 综合热门 |
| 科技 | https://news.ycombinator.com/?tab=tech | 科技 |
| Ask HN | https://ask.hackernews.com/ | 问答 |
| Show HN | https://show.hackernews.com/ | 展示 |
| 新鲜 | https://news.ycombinator.com/newest | 最新 |

## 注意事项

- ⭐ HN排名是关键热度指标，前15名几乎都是当天科技热门
- 🔗 点击链接获取原文是关键步骤，不能只读快照
- 💡 HN讨论经常有深入的技术分析
- 📝 一条新闻可能有多层HN回复，值得深入

## 集成到主流程

在AI新闻聚合中，Hacker News作为重要英文来源：

1. 打开HN首页
2. 筛选AI相关热门新闻（10-15条）
3. 按热度排序
4. 对前5条热门新闻点击获取原文详情
5. 整合到最终AI新闻周报中