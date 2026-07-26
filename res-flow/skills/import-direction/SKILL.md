---
name: import-direction
description: 将 PaperCompass(hotspot-to-rq)已确认的研究方向会话导入为方向 dossier 与注册表条目。校验会话产物、交互补齐 flag / baseline_group / access_level 等缺维,产出可交给 update-workflow 的「方向落地块」。适用于 PaperCompass 辩论产出 RQ 之后的立项落档。
---

# 导入 PaperCompass 方向(会话产物 → 方向 dossier)

> **宿主兼容（必读）**：开始前读取 `../../references/host-compatibility.md`，先解析
> `<PLUGIN_ROOT>`，再按当前宿主选择提问方式；校验与缺维补齐的确认要求不因宿主而降低。

**定位:** 方向发现由外部插件 PaperCompass(`hotspot-to-rq`)承担——热点扫描、多代理辩论、外部检索验证、
RQ 确认都在那边完成;本 skill 是唯一的导入桥接:把一个**已确认**的 PaperCompass 会话转换为本项目的
方向 dossier + 注册表行,使 `run-experiment` 可按 slug 选它。
本 skill 只读、只产出文本,**不修改任何代码或文档**;写入文件交由 `update-workflow`。

> **所属模块**:discovery;必需 `core`、`directions`、`discovery`;可选 无。
> **执行方式**:主流程执行(校验 + 逐维问答,不委托服务)。
> **开场三步**:① 读项目 `.claude/research-bench.config.md` 顶部 frontmatter manifest,确认 `modules`;
> ② 无 config → 停止,提示先运行 `rf:init` 初始化(Claude Code 中为 `/rf:init`);
> ③ `modules` 不含 `directions` 或 `discovery` → 停止,提示先用 init 启用。
> 确认后读 §10(方向注册表、教训库、slug 约定、方向轴取值)、§12(会话根目录、可导入判据、导入映射约定)、
> §2–3(架构地图文档、指标;用于核心诊断锚定)。下文用 `<占位>` 指代这些值。

## 输入定位

1. 用户带会话 id 或路径调用 → 直接用;未带 → 扫描 §12.1 会话根目录,列出各 `<session-id>/` 及其
   `session-state.json` 的 `mode` / `status` / `updated_at`,让用户选一个。
2. 只接受**方向类会话**(`mode` ∈ `discover|refine|rq-only`)。`evaluate` 会话(实验去留评估)不在
   本 skill 范围:其决策作用于已有方向,提示用户按决策去改对应 dossier 的状态或结论(经 update-workflow)。

## 可导入校验(fail-closed,判据见 config §12.1,不可自动削弱)

按序核验 `session-state.json`,任一不满足 → 停止并说明缺什么,**不产出落地块**:
1. `schema_version` 为 `1.3`(或 1.1 / 1.2 legacy);
2. `status` 为 `COMPLETE`;
3. `gate_receipts` 含 `{"gate":"RQ_CONFIRMATION","action":"CONFIRM","values":[<候选 id>, <RQ packet id>]}`
   形态的 receipt,且其 `values[0]` 等于顶层 `selected_candidate_id`;
4. `rq-brief.md` 存在(用户确认后才会生成)。
可选强校验:能定位 hotspot-to-rq 安装目录时,先跑其 `scripts/validate_session.py <会话目录>`,
非零退出即拒绝;定位不到则降级为上述结构检查(说明一句"降级为结构检查")。
强校验只有真实走完协议的会话能通过(状态机每次转移都与 control-input 快照逐字节绑定),
手工拼装的"会话"必被拒——这是审计凭证不可伪造的设计意图,不得为通过校验而绕开。

## 素材读取(只读会话目录)

- `rq-brief.md` —— 最终 RQ 正文,导入的「目标」与「核心诊断」主要来源;
- `decision-packet.md` / `candidate-directions.md` —— 选中候选的动机、与落选候选的差异;
- `external-evidence.md` —— source ledger,填 dossier「文献与外部证据」节(只取已验证级别的条目,
  验证分级按 PaperCompass 的 ledger 字段照录,不升级)。

## 冲突检查(与 refine 时代同规则)

- **注册表冲突**:拟定 slug 不得与 §10 注册表已有 slug 重复;
- **教训库比对**:RQ 触及教训库硬约束时当场提示用户——要么避开,要么显式论证为何能突破,
  否则不继续。

## 缺维补齐(逐维问答,每维一轮,用宿主提问机制给选项 + 推荐)

PaperCompass 产物没有以下维度,须在主流程逐维确认(**不得代填**,见 config §12.2):
1. **slug** —— 从 RQ 提炼 kebab 候选;贯穿 config 名 / tracking tag / commit 前缀 / 文件名。
2. **flag 设计** —— `<slug>_<param>`(>1 knob 时),**默认 off**,`flags:{}` 必须数值复现基线。
3. **baseline_group** —— §10 取值之一(新方向选默认那个)。
4. **access_level** —— §10 取值之一;碰输出头/backbone(高危)须标注"先过 architect 评权重兼容"。
5. **核心诊断对齐** —— 把 RQ 的问题陈述映射为「现状瓶颈(引架构地图文档)/ 改动假设 / 可证伪预测
   (只用 §3 已有指标)」;rq-brief 信息不足的项向用户确认补齐。

## 产出:方向落地块(校验+补齐完成后产 1 份)

**字段与格式以 `<PLUGIN_ROOT>/templates/project/directions/_TEMPLATE/direction.md` 为唯一模板**:
按模板字段逐项填出——frontmatter `status`(默认 `surveyed`,见 config §12.2,经用户确认可改)、
注册表行、「文献与外部证据」节(PaperCompass 会话指针 + 关键引用)、首批子任务表——并附带一行
gates.jsonl 导入记录(格式见 config §12.2,`evidence_ptr` 指向会话目录)。
落地块可由 `update-workflow` 直接粘成新方向 dossier + 登记注册表 + 追加 gates.jsonl。

## 与上下游对接
```
[PaperCompass hotspot-to-rq:research-direction-debate 辩论 → 用户 CONFIRM RQ]
   → import-direction(本 skill:校验会话 → 冲突检查 → 缺维补齐)→ 方向落地块
   → update-workflow(落方向 dossier + 登记注册表 + gates.jsonl)
   → [modify-architecture(若需改源码)]
   → run-experiment(新 config 必填 direction:<slug>)
```

## 约束
- **只读、只产文本**:不改任何源码、配置或 docs 文档;写入文件统一走 `update-workflow`。
- **不重开辩论**:不复核 PaperCompass 的科学判断,只校验产物完整性与本项目约定的兼容性;
  对方向价值有疑议 → 回 PaperCompass 跑 REFINE / EVALUATE,不在导入环节改 RQ。
- **不替用户确认**:缺维每项给选项 + 推荐,最终取值由用户定;校验不过不得"先导入再补"。
- **不创造指标**:可证伪预测只用配置 §3 已有指标。
- **审计凭证不可动**:导入后不得删改 `evidence_ptr` 指向的会话目录(config §12.2)。
