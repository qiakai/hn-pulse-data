# hn-pulse-data

HN Pulse 的独立历史数据仓库（纯数据，不包含采集代码与前端代码）。

- 数据布局与索引规范见主仓库 `docs/storage-audit-and-migration-plan.md` 及 `config/data-policy.json`。
- 所有 JSON 数据文件带 `schema_version: 2`，按年/月/日分片。
- 索引入口：`manifest/index.json`（按日期范围与月份索引定位文件，无需扫描整个仓库）。
- 保留策略：评论原文 30 天、快照 180 天、每日排行榜 180 天；每日统计、文章基础信息与评论覆盖统计长期保留。
- 数据仅供 HN Pulse 前端通过 `HistoryDataProvider` 按需读取，不做任何付费或认证要求。
