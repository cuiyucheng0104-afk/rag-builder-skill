---
name: rag-builder
description: 构建/升级生产级 RAG 知识库的完整方法论——数据价值分层、payload检索契约、上下文头、表格切块、qdrant索引与sparse预埋、快照交付、批处理战役纪律(脚本先行→对抗审计→monitor执行→金标验收)。触发于:搭建RAG/向量库、切向量、入库管线、chunk策略、qdrant集合设计、RAG交付打包、批量重灌/重嵌/迁移向量库、修RAG检索质量(召回差/答错期次/编码检不到)。Use when building or upgrading a production RAG knowledge base, designing chunking/payload/qdrant schema, running large batch (re)ingestion campaigns, or packaging vector DB snapshots for delivery.
---

# RAG Builder · 生产级 RAG 构建方法论

> 源自一场工程造价企业级 RAG 真实战役(674,364 点/18缺陷修复/审计抓P0×2/S06 281巨型零失败),
> 全部模式带实测证据。三份参考按需读:
> - `references/patterns.md` —— 11 条构建模式(每条含新项目落地清单)
> - `references/pitfalls.md` —— 12 坑失败图谱(症状→根因→防御)
> - `references/campaign.md` —— 批处理战役范式(S00-S08 模板+RUNBOOK骨架)

## 核心信念(先读)

1. **杠杆在数据层不在编排层**:chunk 能否被检回/被信任/被引用,几乎全由入库时刻决定。recall<40% 时禁止讨论编排——那是给坏检索器加放大器。
2. **智能不直接改世界**:LLM/多代理只用于「生成脚本+对抗审计+诊断」,变更只由确定性脚本执行,完成只由目标系统的独立计数裁定。
3. **执行者的自我报告不构成证据**:脚本计数器/exit 0/CI绿 只证明"它以为做了";只有目标库 exact count、restore 实测、金标端到端查询构成证据。

## 构建新 RAG 的骨架流程

### ① 语料评估(动手前)
- 每类语料抽 10 个候选 chunk 人读,**自含性三问**:自成一段?语义连贯?直接含答案?
- 全过→主菜全力做;只能当线索→打 doc_category 低配入库留降权开关;全不过→不入
- 经验模型:报告/计算书/合同/清单 >> 图纸/标注类(空间标注拉直=碎片标签堆砌)

### ② schema 一次打对(建集合时)
- 列「建库时锁死」参数清单:**sparse 槽位**(qdrant 不能后加!)、向量维度/distance、命名结构
- 判据:「改它要不要重建集合/重发数据包?要→现在打对」
- embedder 选型=库 schema 决策:烧进每个向量,之后在启动器/脚本/manifest/部署文档**四处断言钉死**(型号+维度)

### ③ 入库管线(批处理铁律)
- standalone 脚本必须:顶部 `os.environ.setdefault` 自设 env + **启动断言具体实现类与维度**(防静默回落内存store/Hash embedder)
- 硬条件(期次/编码/项目/类目)抽成 payload 字段——**payload 即检索契约**(字段/类型/覆盖率/软硬过滤级别写成文档)
- 表格语料切块三律:**行不拆、表头心跳、重复折叠**;每条解析路径设产出合理性闸
- 每块前置上下文头 ≤50 字(【项目】【文件】【期次】)+ 写 head_len 保可逆
- **索引先行**:批量 set_payload 的 filter 字段索引没建齐不开跑;新集合空建索引再灌
- 巨文档分批 embed(≤128/批);ID 用确定性 uuid5(命名空间+稳定键),双 store 的 ID 生成收口单一入口

### ④ 大批量变更 = 战役(读 campaign.md)
纪律链四环缺一不可:**脚本先行 → 多代理对抗审计(修完P0才跑)→ monitor 执行(幂等+断点state+自动续链)→ 金标验收**。
检查点设在「成本×不可逆性跃迁」边界前;无事务系统上先灌后删、中间态设计为"重复"而非"丢失"。

### ⑤ 交付(快照即交付物)
- 出包脚本**内置还原实测**:临时集合 restore → 断言点数精确值 + payload_schema 项数,失败拒绝出包
- WAL 模式 SQLite 禁裸拷,用 backup API + live 行数交叉断言 + 业务底线断言
- 断言值写进 manifest(restore_assert)与客户 README;数据变更→必重打包,旧包显式作废
- 快照携带索引与 schema——旧包 restore 会复现所有性能灾难

### ⑥ 检索质量修复(已有库答不对时)
先诊断层级,再选最便宜的修法:
1. dump 候选集看正确块在不在:**在但答错→生成层**(set_payload 注头,零嵌入);**不在→检索层**(只重嵌被淹没的子集)
2. 硬条件答错(期次/编码)→ payload 字段+integer/keyword filter,一次顶过任何 rerank
3. 慢/503 → payload 索引(在线秒建,千倍加速)
4. 都做完 recall 仍低 → 才谈 over-fetch+门槛+云LLM judge(pointwise 单次调用;listwise 实证无收益)
5. 反思机制三问裁剪:能微调吗(否→Self-RAG原版出局,只取IsSup异步校验)?有外网兜底吗(私域→CRAG的web分支换成改写重试→放宽过滤→诚实no_hit)?需要开放循环吗(QA主链路→永不ReAct,复杂题用步数封顶plan-execute)

## 红线

- 发现毁灭性工具(清理/删除脚本)→ **先物理封印**(自含不变量守卫)再治理
- 断点恢复代码按最危险代码审计:恢复只信显式完成凭证,partial 一律重做
- 客户机密语料:embedding 永远本地;LLM 生成出网需客户书面授权;语料不进公开仓库
