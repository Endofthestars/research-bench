<!-- 模块:discovery | 吸收段:§12 方向发现(外部 PaperCompass)与导入桥接
     依赖它的 skill/agent:import-direction(把 PaperCompass 会话产物导入方向 dossier)。
     依赖模块:core 必需;directions 必需(导入的落点是方向 dossier 与注册表)。
     方向发现本身由外部插件 PaperCompass(hotspot-to-rq)承担:
     /plugin marketplace add Endofthestars/PaperCompass && /plugin install hotspot-to-rq@personal。 -->

## 12. 方向发现(外部 PaperCompass)与导入桥接(import-direction 用)

### 12.1 PaperCompass 会话产物目录
- 会话根目录:`<例:reports/research-direction/——hotspot-to-rq 的 session 目录约定
  (每会话一个 <session-id>/ 子目录,含 session-state.json、rq-brief.md 等)>`
- 可导入判据(**不可自动削弱**):`session-state.json` 满足 `schema_version: 1.3`(或校验器
  接受的 legacy 1.1/1.2)、`status: COMPLETE`、`mode` ∈ discover|refine|rq-only,且
  `gate_receipts` 含形如 `{"gate":"RQ_CONFIRMATION","action":"CONFIRM",
  "values":[<候选 id>, <RQ packet id>]}` 的 receipt、其 `values[0]` 等于顶层
  `selected_candidate_id`;缺任一项即拒绝导入。
- 可选强校验:本机能定位 hotspot-to-rq 安装目录时,导入前运行其
  `scripts/validate_session.py <session-dir>` 通过后再导入;定位不到则降级为上行判据的结构检查。

### 12.2 导入映射约定
- RQ 正文来源:`<例:rq-brief.md(用户 CONFIRM 后生成的最终 RQ)>`;支撑材料按需读
  `decision-packet.md` / `candidate-directions.md` / `external-evidence.md`。
- dossier 缺维补齐:PaperCompass 产物没有 flag / baseline_group / access_level 维度,
  由 import-direction 在主流程逐维问答补齐(取值域见 §10),**不得代填**。
- 关卡记录:导入成功后在方向 dossier 的 gates.jsonl 追加一行
  `{"gate":"papercompass","verdict":"pass","score":null,"ts":"<ISO8601>",
  "evidence_ptr":"<会话目录相对路径>","reason":""}`;evidence_ptr 指向的会话目录不得删改
  (它是该方向进入注册表的审计凭证)。
- 状态映射:导入的新方向 frontmatter `status` 默认 `surveyed`(经历过辩论与外部检索验证),
  经用户确认可改;后续 pilot 关卡照常(见 §12.3)。

### 12.3 pilot 预算(env;由项目训练封装读取)
- 预算 env 名:`<例:PILOT_MAX_HOURS=2 / MAX_TOTAL_GPU_HOURS=24>`——plugin 只带接口约定,
  预算裁决在项目训练封装中完成(读 env、超预算自停);启用 exec 时把该封装登记进 §7.2 对应 op 行。
- pilot 结果只进方向 dossier 的 pilot.md + gates.jsonl,**不进论文级消融表**;
  tracking 记录加 `pilot` 标记:`<例:MLflow tag stage=pilot>`,防止混入正式结果。

### 12.4 关卡规则
- **保护条款(不可自动削弱)**:§12.1 的可导入判据属于检查标准,修改必须显式说明并经用户确认,
  任何 skill/agent 不得代改。
- **关卡与档位正交**:关卡制(证据够不够)与档位(每步谁确认)是两个轴——`auto` / `loop(n)` 档下
  关卡照过;跳过任一关卡(如未经 PaperCompass 会话直接立项、跳过 pilot)必须在该方向 gates.jsonl
  留 `"verdict":"skip"` 记录(含理由)并计入下轮审计,不允许静默跳关。
