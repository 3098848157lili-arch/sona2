Day2 实施清单（可直接分派）
目标：完成“样本与 fixture”这一日，给后续 Day3 评分器和 Day4 replay 打基础。
定义完成标准：可新增/维护多个 case，不改 runner 核心也能批量跑。

1) 目录规范（先定标准）
tests/evals/cases/：存 case 文件（JSON）
tests/fixtures/<case_id>/tools.json：每个 case 一个回放 payload（replay 输出）
tests/fixtures/README.md：说明 fixture 录制规范（建议新增）
2) 补齐首批 5 个 case（Day2 要做完）
在 tests/evals/cases/ 新增：

wiki_case_002.json
wiki_compare_003.json
workflow_sentiment_004.json
workflow_report_005.json （wiki_concept_001.json 已有）
每个 case 至少包含：

id
target
input
suite（建议：basic / workflow-smoke）
fixtures.mode
fixtures.recorded_tools
expectations.required_fields
expectations.thresholds（先可宽松）
3) 对应 fixture 文件（至少先有 replay 可跑）
在 tests/fixtures/ 新增对应目录与 tools.json：

tests/fixtures/wiki_case_002/tools.json
tests/fixtures/wiki_compare_003/tools.json
tests/fixtures/workflow_sentiment_004/tools.json
tests/fixtures/workflow_report_005/tools.json
先用“结构正确”的最小样本即可，Day3 再收紧分数阈值。

4) suite 最小落地（建议 Day2 顺手做）
让 runner 支持最小 --suite 过滤（比如按 case 前缀或 case 文件内 suite 字段），先跑通：

basic（wiki 三个）
workflow-smoke（两个 workflow case）
5) 验收命令（Day2 完成判据）
至少跑通这三条：

python3 scripts/eval_runner.py --case wiki_case_002 --mode replay
python3 scripts/eval_runner.py --target wiki --mode replay
python3 scripts/eval_runner.py --target workflow --mode replay
（workflow 可先 warning/pass-through，但结构和 artifacts 要完整）
6) Day2 结束时应看到的产物
tests/evals/cases/ >= 5 个 case
tests/fixtures/ 有对应 5 组 fixture
eval_results/<run_id>/summary.json 可汇总多 case
plan 中 Day2 三项可打勾

7) 备注（给助教/学生）
- Day2 的 fixture 允许“结构正确但内容很简”的最小样本；Day3/Day4 会逐步把质量标准写进 expectations + scorer。
- replay 的意义是回归稳定，不等价于真实 live 质量；后续可加 record/live 再升级 fixture 的真实性。