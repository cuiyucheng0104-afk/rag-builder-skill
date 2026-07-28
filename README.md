# rag-builder — 生产级 RAG 构建方法论 Skill

> A Claude Code skill distilling a real production campaign: upgrading a 670K-point
> qdrant knowledge base for a construction-cost AI (18 defects → structural fixes →
> single-snapshot delivery), with every pattern backed by measured evidence.

一个 [Claude Code Skill](https://docs.claude.com/en/docs/claude-code)。内容蒸馏自一场真实的企业级 RAG 战役:

- **674,364 点** qdrant 知识库,18 条评审缺陷 → 结构性修复(检索 1.7s→毫秒级、期次张冠李戴归零、编码毫秒直达)
- **281 个巨型表格文档**重切重嵌零失败(过夜无人值守)
- 多代理对抗审计抓获 **2 个 P0**(崩溃恢复丢数据、WAL 裸拷丢行)——全部转化为可复用防御
- 单快照交付,含还原实测断言

## 这个 skill 教什么

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 骨架流程:语料评估 → schema 一次打对 → 入库铁律 → 批处理战役纪律 → 快照交付 → 检索质量修复分层 |
| `references/patterns.md` | **11 条构建模式**(数据价值分层 / payload检索契约 / 上下文头 / 表格切块三律 / sparse预埋 / 索引先行 / 快照交付 / 双模型分工 / 地基>编排 / 身份契约 / 战役工程学),每条带落地清单 |
| `references/pitfalls.md` | **12 坑失败图谱**(症状→根因→防御):静默回落、ID双命名空间、WAL裸拷、partial当完整、SIGALRM×multiprocessing、CJK正则、编码回落链赌博、在线迁移三重杀…… |
| `references/campaign.md` | **批处理战役范式**:脚本先行→多代理对抗审计→monitor执行→金标验收;RUNBOOK 骨架、脚本工程规范、验收双标准 |

## 核心信念

1. **杠杆在数据层不在编排层** —— chunk 能否被检回/被信任/被引用,几乎全由入库时刻决定;recall<40% 时禁谈编排。
2. **智能不直接改世界** —— LLM/多代理只用于生成脚本、对抗审计、诊断;变更只由确定性脚本执行。
3. **执行者的自我报告不构成证据** —— 只有目标系统的独立计数(exact count / restore 实测 / 金标端到端)构成证据。

## 安装

```bash
git clone https://github.com/cuiyucheng0104-afk/rag-builder-skill.git
mkdir -p ~/.claude/skills
cp -r rag-builder-skill ~/.claude/skills/rag-builder
```

之后在 Claude Code 中,凡涉及「搭 RAG / 切向量 / chunk 策略 / qdrant 设计 / 批量重灌重嵌 / RAG 交付打包 / 修检索质量」的任务会自动触发本 skill。

## 适用栈

以 qdrant + bge(FlagEmbedding)+ SQLite 为实证载体,但 11 条模式与 12 坑中的绝大多数是**存储无关**的批处理数据工程通则(ES/PG/对象存储同构),每条均标注了迁移条件与不适用场景。

## License

MIT
