Day3 实施清单（可直接分派）
目标：完成“评分器 MVP”，让 runner 输出稳定的 pass/fail/warning 与可解释失败原因；为 Day4 replay 强化与 Day5 workflow 瘦身提供质量门禁。
定义完成标准：replay 套件可稳定打分；评分逻辑从 runner 抽离；产物结构不变但更可读/可对比。

1) 目录规范（先定标准）
tests/evals/scorers/：评分器模块目录（新建）
tests/evals/scorers/core.py：基础指标计算（traceability / relevance / structure / latency）
（可选）tests/evals/scorers/rules.py：pass/fail/warning 聚合规则（硬/软门槛）。若不拆分，可先放在 core.py。
tests/evals/scorers/__init__.py：导出 scorer API（可选）

2) 统一评分 API（Day3 要做完）
定义最小接口（建议）：
- compute_metrics(case, output, latency_ms) -> metrics(dict)
- evaluate_case(case, output, latency_ms) -> (status, metrics, fail_reasons)
要求：
- 兼容 wiki 输出（answer/sources）
- 兼容 workflow replay 输出（status/stage/metrics/artifacts）
- `required_fields` 缺失必须给出明确 fail_reason

3) 指标口径落地（MVP）
至少实现并写入 case-level `metrics.json`：
- structure_completeness（按 expectations.required_fields）
- traceability_score（基于 sources.snippet / title 的证据命中）
- relevance_score（query 与 answer 的关键词重叠，先做软指标）
- latency_ms（硬指标，按 expectations.max_latency_ms 或 thresholds.latency_ms）
注意：
- relevance_score 默认不作为 blocker（先 warning，不 fail）
- traceability_score/structure/latency 作为 hard gate（低于阈值即 fail）

4) 规则：pass / warning / fail（Day3 要做完）
建议规则：
- fail：任一 hard 指标不达标；或 required_fields 缺失
- warning：仅 soft 指标不达标（如 relevance_score 低）
- pass：无 fail/warning
输出字段：
- status: pass|warning|fail
- fail_reasons: string[]

5) runner 集成（把逻辑从 runner 抽离）
在 tests/evals/runner.py：
- 删除/弱化 `_evaluate_metrics` 内部实现，改调用 scorers
- 保持现有 artifacts 写盘路径不变（output.json / trace.jsonl / context.json / metrics.json）
- summary.json 结构保持兼容（新增 warning 计数可选）

6) 验收命令（Day3 完成判据）
至少跑通并观察输出：
- python3 scripts/eval_runner.py --suite basic --mode replay
- python3 scripts/eval_runner.py --suite workflow-smoke --mode replay
验收要点：
- wiki 3 个 case 有 pass 或 warning（取决于 relevance 阈值配置），但结构必须 pass
- workflow 2 个 case 必须 pass（结构完整率 1.0）
- `eval_results/<run_id>/<case_id>/metrics.json` 内有 status/metrics/fail_reasons 且可解释

7) Day3 结束时应看到的产物
- tests/evals/scorers/ 目录已落地（core + rules）
- runner 只负责“执行/回放 + 调评分 + 写盘”，不再内嵌评分细节
- replay 套件输出稳定，可用于 Day4 复现与 Day5 回归门禁

8) 舆情领域适配（建议 Day3 追加任务）
把“你认为重要的标准”写进 case expectations，并在 scorer 里做硬/软门禁：
- wiki：min_sources / min_unique_source_titles / required_source_fields
- wiki_compare：compare.min_dimensions（最少对比维度）
- wiki_case：case_example.must_contain_any（例如/案例等标志）
- workflow_report：required_artifact_fields + report_meta 的结构/深度信号（可先 fixture/回放）

9) 备注（策略建议）
- expectations 可以“先严后松 / 先松后严”，关键是把标准显式化；当前 fixture 太简时可先把部分指标降为 warning，避免阻塞回归。

