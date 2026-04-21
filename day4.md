Day4 实施清单（可直接分派）
目标：完成“复现模式”，让 replay 运行在同一组 fixture 下稳定、确定（deterministic），为后续 Day5 workflow 瘦身与更强门禁提供可靠回归基线。
定义完成标准：replay 不触发任何外部依赖；同样输入 + 同样 fixture 下输出与评分稳定；至少 2 个 case 可重复跑出一致结论。

1) 运行模式开关（Day4 要做完）
新增/统一以下运行控制（建议 env + CLI 兼容）：
- `EVAL_MODE`：live|replay（CLI `--mode` 优先）
- `EVAL_DETERMINISTIC=1`：开启确定性（固定随机/时间源/latency 口径）

2) 确定性基础设施（Day4 要做完）
在 eval runner 内实现：
- 固定随机种子（`random.seed(0)`；若后续引入 numpy，可选也固定）
- 固定 trace 时间戳（`_utc_now_iso()` 返回固定值或可控值）
- replay 模式 latency 口径固定（建议直接 `latency_ms = 0`，避免受机器波动）
目标：同一 fixture 下，不因机器/时间不同导致结果文件 diff 过大。

3) replay 保证（必须）
确保 replay 模式：
- 只读取 `tests/fixtures/<case_id>/tools.json`
- fixture 缺失时给出结构化错误（写入 output.json + metrics.json），并将该 case 标记为 fail
- 不允许“悄悄 fallback 到 live”

补充：replay case 若缺少 `fixtures.recorded_tools`，应直接 fail 并给出明确错误（不要回退到 stub）。

4) 结果产物稳定性（Day4 要做完）
建议稳定项：
- `trace.jsonl` 中事件顺序稳定（case_start -> case_end）
- `metrics.json` 的 `status/metrics/fail_reasons` 稳定
可变项（允许）：
- `run_id` 仍可按时间生成（用于区分不同 run），但内容应稳定
（可选增强）支持 `--run-id <id>` 以便重复覆盖到固定目录做对比。

补充建议：
- 在确定性模式下允许 timestamp 固定（用于 diff），但 run_id 可以保持时间戳以区分 runs。

5) 验收命令（Day4 完成判据）
至少重复运行 2 次，结果结论一致：
- EVAL_DETERMINISTIC=1 python3 scripts/eval_runner.py --case wiki_concept_001 --mode replay
- EVAL_DETERMINISTIC=1 python3 scripts/eval_runner.py --suite workflow-smoke --mode replay
验收要点：
- 两次运行输出的 `status` 一致、`metrics` 一致（latency 在 replay 下固定）
- fixture 缺失时能给出明确 fail_reason（可手动改一个路径验证）

建议额外验收（可选）：
- EVAL_MODE=replay python3 scripts/eval_runner.py --suite workflow-smoke（不传 --mode，走 env 默认）

6) Day4 结束时应看到的产物
- runner 支持确定性 replay（env 开关生效）
- 至少 2 个 case 在 replay 下可稳定复现（建议 1 个 wiki + 1 个 workflow）
- 回归对比噪声降低（trace/metrics 不因时间/机器差异抖动）

7) 扩展：报告 meta 的“文件化契约”（建议 Day4~Day5 之间做）
- 设计并落地最小 `report_meta` 契约（字段/必填/含义/生成方式）
- report 阶段输出 `report_meta_file_path`，并由 scorer 优先从文件读取 report_meta 再做门禁

