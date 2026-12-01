# 文献知识图谱构建 Skill（lit-knowledge-graph）

从一批论文抽取实体与关系、绑定证据与来源，构建可查询、可回溯的知识图谱。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 抽得准 | 实体类型受控词表（researcher/material/method/task/metric/conclusion）+ 原文短引与段落定位 |
| 连得对 | 关系类型受控词表 + 方向 + 条件 + evidence_type（direct/indirect） |
| 对得齐 | 同篇明确同指才合并（写 merge_reason）；跨篇同名不同对象不强行合并 |
| 查得到回得去 | 每个节点/边带 source_id + paragraph_id + quote，至少 3 个真实查询及结果 |

## 目录

```
SKILL.md                      Skill 本体（规则、工作流、异常处理）
templates/graph-schema.json   实体/关系受控词表 + 字段字典 + 示例
README.md                     本文档
```

## 使用流程

1. 读 /input/case.json、/input/task.md、corpus-manifest.json、material.json（及 primary/secondary-material.json）。
2. 逐篇抽取实体（带 source_id + paragraph_id + quote + mention + provenance）。
3. 实体对齐（别名/缩写合并写理由，同名不同对象记录冲突）。
4. 关系抽取（仅证据支持，带方向/条件/证据强度）。
5. 来源绑定（每个节点边回溯到原文片段）。
6. 执行至少 3 个真实查询并输出结果子图与证据。
7. 写 /app/output/result.json（nodes[] + edges[] + merges[] + conflicts[] + queries[]）。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、nodes、edges、merges、conflicts、queries（≥3）、sources、uncertainty、change_log。可选 graph.jsonl / GraphML / CSV。

## 结果自检

写完运行 `python3 /skills/weekly-skill/scripts/audit.py --kind graph --case /input/case.json --result /app/output/result.json --report /app/work/audit.json`。修复重复节点、悬空边和缺证据等 errors 后重跑；再核对合并与查询是否忠实于两篇原文。

## 限制

- 位置用组织方 JATS 段落 ID，不是 PDF 页码，不自建页码。
- 相同通用术语不等于同一实例；不同论文的条件/样本/数值不合成一个结论。
- 只存在同篇多种文件格式不算跨篇证据。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
