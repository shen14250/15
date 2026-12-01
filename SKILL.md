---
name: lit-knowledge-graph
description: "Build an evidence-bound knowledge graph from papers by extracting entities and relations, binding every node and edge to a source id, paragraph id and quote, aligning aliases across papers without over-merging, and answering queries with traceable evidence."
---

# 文献知识图谱构建 Skill

从一批论文中抽取实体与关系、绑定证据与来源，构建可查询、可回溯的科研知识图谱。本 Skill 只规定规则与方法，抽取与判断由模型完成。

## 四个硬性目标

1. 抽得准：实体对应论文里真实出现的科研对象（研究者、材料、方法、任务、指标、结论），不是模型凭常识补全的概念。
2. 连得对：关系类型、方向和适用条件与原文一致，不把共现、综述转述或推测当成直接证据。
3. 对得齐：同一对象在不同论文中的别名、缩写、大小写与同名冲突正确处理，既不重复建节点，也不把不同对象错误合并。
4. 查得到、回得去：图谱能回答真实查询，每个节点与每条边都能回到论文的具体位置与原文片段。

## 执行闭环（必须完成）

1. 先盘点 /input 下全部论文、manifest、material 与查询要求，逐字读取本案例 output_contract；字段、实体类型、关系词表、查询数量与导出格式以案例为最高优先级。不得把示例中的 source_id、段落 ID 或实体带入正式结果。
2. 先构建覆盖案例材料与查询的完整图谱，再填写审计字段；不能只给少量样例三元组。节点与边的 quote 必须逐字摘自对应论文，位置沿用组织方标识，不自行编页码。
3. 写完运行 python3 /skills/weekly-skill/scripts/audit.py --kind graph --case /input/case.json --result /app/output/result.json --report /app/work/audit.json。它检查重复节点、悬空边、证据定位与查询结构；errors 必须修复并重跑，warnings 需说明处理结果。
4. 查询必须真正基于本结果图执行：逐条返回命中节点、边与证据；无命中时返回空结果并解释，不用常识补答案。合并节点后同步改写所有受影响边与查询结果，避免悬空引用。
5. 模板占位符与示例不得进入正式结果。只能部分完成时 status=partial，并列出未处理论文、未执行查询与冲突；不把候选对齐写成已确认合并。

## 执行步骤

### 第 1 步 读输入与材料边界

读 /input/case.json（取 case_id、任务要求、output_contract、材料路径）与 /input/task.md。读 corpus-manifest.json（各论文的 DOI、作者、来源哈希、许可证）与 material.json（正文段落汇总索引）。以实际文件内容为准，不凭标签猜测。注意：位置是组织方 JATS 段落 ID，不是 PDF 页码；不得自建页码。找不到材料标 status=failed。

### 第 2 步 实体抽取（抽得准）

从每篇论文抽取实体，实体类型（受控词表）：researcher（研究者）、material（材料/对象）、method（方法/模型）、task（任务）、metric（指标）、conclusion（结论）。每个实体必带：

- source_id：来自哪篇论文（两篇各自独立编号，不得混用）。
- paragraph_id：JATS 段落 ID。
- quote：原文短引（支持该实体的原文片段）。
- mention：实体在原文中的原始表述。

只抽原文真实出现的对象；作者自述与他人转述分开标注（provenance: self 或 cited）。

### 第 3 步 实体对齐（对得齐）

处理别名、缩写、大小写、全称与简称。合并规则：

- 同篇内明确同指（如缩写与全称）才合并，合并要写 merge_reason 与证据。
- 跨篇候选同概念：只有当两篇明确指向同一对象（同一物理样品、同一模型实例、同一数据集）时才合并；相同通用术语（如「钛酸锶」「随机森林」）不代表同一实例，不得强行合并。
- 不同论文的条件、样本、数值结果不得合成一个结论。
- 同名不同对象：记录为独立节点并在冲突里说明不得合并。

### 第 4 步 关系抽取（连得对）

只建立有证据支持的关系。关系类型（受控词表）：uses（使用）、compares（比较）、outperforms（优于）、supports（支持）、contradicts（矛盾）、produces（产生）、is_a（属于）。每条边必带：source_id、paragraph_id、quote、direction（主语到宾语）、condition（适用条件）、evidence_type（direct 直接陈述 或 indirect 需一步推断）。共现、综述转述、推测不建边或标 indirect。

### 第 5 步 来源绑定与证据强度

每个节点与每条边都能回溯：独立 source_id、paragraph_id、原文短引。证据强度分 direct（原文直接陈述）与 indirect（需推断，写明推断依据）。未报告与源内冲突保留并标注，不补造。

### 第 6 步 图谱查询（查得到、回得去）

设计并执行至少 3 个真实查询（如：某方法用于哪些任务、某材料被哪些论文研究、某指标由谁报告）。每个查询输出：查询语句、结果子图（命中节点与边）、支撑证据（quote 与位置）、无法确定的关系说明。

### 第 7 步 导出

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status、output_contract 中每个字段。
- nodes：数组，每项含 id、label、type、source_id、paragraph_id、quote、mention、provenance。
- edges：数组，每项含 id、head、relation、tail、direction、condition、source_id、paragraph_id、quote、evidence_type。
- merges：合并记录（含 merge_reason 与证据）。
- conflicts：同名不同对象、不得合并的记录。
- queries：至少 3 个已执行查询及结果与证据。
- sources、uncertainty、change_log。

可选另存 graph.jsonl 或 GraphML/CSV 便于下游解析，但 result.json 是主结果。

## 自检清单

构建完逐项核对：实体是否都真实出现在论文中且带 source_id 与段落定位；关系类型方向条件是否与原文一致；别名缩写是否对齐且无重复节点、无误合并；是否记录了跨篇合并依据与不得合并的冲突；每个节点边是否能回到原文片段；至少 3 个查询是否有结果与证据；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

文献缺失或 PDF 无法解析：标 status=failed 或 partial 并说明。实体同名：独立建节点并在 conflicts 记录。关系证据冲突：以原文为准，冲突在 uncertainty 列出。查询无结果：如实返回空结果并说明，不编造。跨篇数值差异：保留各自来源，不合成一个结论。行内公式上下标被线性化：以原始 XML 核对，不推断数值。

## 资源

templates/graph-schema.json（实体与关系受控词表、字段字典、示例）、scripts/audit.py（重复节点、悬空边与证据审计）、README.md。核心构建按本文规则完成。
