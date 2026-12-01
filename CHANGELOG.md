# 更新日志

## 2026-12-01 · 从 small-trash 拆库独立

把 `skills/method-harvest/` 从 `zzrzsrq/small-trash` 迁到本仓库根目录。原库专注 OcrKit（本地 OCR 工作台：C# 边车 + Rust 壳），本库专注 agent skills。一个库一个主题，独立 README / CHANGELOG / 发布节奏。

迁移内容：method-harvest 全量（SKILL.md、README.md、references×4、scripts×3、LICENSE、.gitignore），内容与原库 HEAD 一致。

本目录此前在 small-trash 的更新记录（保留供追溯）：

- **2026-12-01** — 实战检验后修复三处文档 cache：README 补列 `refine.md`；命令统一 `python3`；补「skill 目录指加载中的实际目录，非 bundled-skills 副本」的路径优先级说明。实战结论：回归 30/30、变异 15/15、账本 11 条 8 条达门槛、3 条既有本能复发各 +1 evidence。
- **2026-11-26** — 从「记账工具」收口成完整沉淀方法：删死代码 `case.py` / `cases.md`，正文 130→83 行，置信度规则收敛到 `references/instinct.md`，新增 `references/refine.md`。
