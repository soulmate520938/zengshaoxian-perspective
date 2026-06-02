---
name: zsxq_cognitive_knowledge
title: 曾少贤成长社群·认知精华库
description: "知识星球「曾少贤的成长社群」精华帖子知识库，涵盖认知升级、财务思维、AI应用、亲密关系、自我成长等主题。提取自2025年11月至2026年6月的社群实录。"
when_to_use: "当用户需要查询曾少贤的认知观点、理财建议、AI工具使用方法、人际关系思考、自我成长方法论时触发。也适用于需要引用社群精华内容、做知识整理、写复盘总结的场景。"
---

# 曾少贤成长社群·认知精华库

从知识星球「曾少贤的成长社群」中结构化提取的精华认知帖子，覆盖 **2025-11 至 2026-06** 时间范围。

## When to use

- 查询曾少贤在特定主题（认知/金钱/AI/关系/成长）上的核心观点
- 需要引用社群中的金句、方法论或实践案例
- 做个人复盘、写作素材收集、知识管理
- 了解社群中讨论的热门话题和标签体系

## Runtime requirements

- Browser login required: no（数据已离线提取）
- Sandbox required: yes（读取知识库文件）
- MCP required: no
- Page script required: no
- User local folder required: optional

## Capability routing

1. **知识查询** → 用 `search_in_file` 在 `references/posts_database.md` 中按关键词搜索
2. **主题浏览** → 用 `read_file` 阅读 `references/topics_index.md` 获取主题分类
3. **金句速查** → 用 `search_in_file` 在 `references/golden_quotes.md` 中搜索
4. **元数据查看** → 用 `read_file` 阅读 `references/metadata.json` 了解数据范围和统计

## Workflow

1. 明确用户需求：查观点 / 找金句 / 看某主题 / 做整理
2. 根据需求选择对应的 reference 文件
3. 用 `search_in_file` 按关键词定位相关内容
4. 必要时用 `read_file` 读取上下文
5. 整理输出，标注来源日期和标签

## Files in this skill

| 文件 | 说明 |
|------|------|
| `references/posts_database.md` | 完整帖子数据库（作者/日期/正文/标签） |
| `references/topics_index.md` | 主题分类索引（认知/金钱/AI/关系/成长等） |
| `references/golden_quotes.md` | 精选金句合集（高赞/高价值短内容） |
| `references/metadata.json` | 数据元信息（时间范围/统计/标签列表） |

## Output contract

- 查询结果需包含：原文内容、发布日期、相关标签
- 多条结果按时间倒序排列
- 引用需标注来源：「曾少贤的成长社群·知识星球」

## 数据范围

- **时间跨度**: 2025-11-25 ~ 2026-06-02
- **主要作者**: 曾少贤（星主）、冰韶華、prayer、后生仔、林小辜 等
- **帖子总量**: 200+ 条精华帖
- **主要标签**: #认知 #亲密关系 #社群朋友圈 #每天攒下30块钱！ #不喝饮料 #写作&自媒体 #运动打卡

## Failure handling

- 如搜索无结果，尝试同义词/相关关键词
- 如文件读取失败，检查文件路径是否正确
- 数据截止到 2026-06-02，此后内容不包含在内
