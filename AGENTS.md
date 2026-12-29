# Repository Instructions

## Algorithm Problem Summaries

- Store new algorithm problem summaries under `算法总结/12_好题总结/<category>/`.
- Assign each problem to exactly one primary category using an algorithm-family-first rule.
- Classify ordinary DP, tree DP, bitmask/state-compressed DP, digit DP, and similar state-transition solutions under `02_动态规划`. Treat bitmask and state compression as tags or implementation details, not peer-level categories.
- Use `10_枚举与搜索` only when enumeration, search, or state deduplication is genuinely the primary method rather than an auxiliary approach to a DP solution.
- Reuse an existing category when it fits. Add a new numbered category only when necessary, and update `算法总结/README.md` in the same change.
- Mention secondary techniques in the document tags or body rather than duplicating the file across categories.
- Every good-problem summary must include a dedicated problem-statement section near the top, not only a one-line solution summary.
- Preserve the user's submitted C++ style in the summary: keep their names, loop/brace style, type choices, comments, and structure unless a correctness fix is required. Do not rewrite their solution into a generic modern style. For auxiliary implementations added by Codex, follow the same surrounding style.
