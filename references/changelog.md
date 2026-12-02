# 更新说明

## 1.0.0

- 首发：小红书公开数据按次查询（微信支付 0.20 元/次）。
- 四个命令：笔记搜索、博主作品、笔记详情、笔记评论。
- X402 履约：`POST /skillpay/invoke` → 支付 → 同 Body + `X-Out-Trade-No` → `GET /skillpay/xiaohongshu/task`。
- 条数上限：搜索 40、作品 30、评论 20；作品默认 `limit=10`（只要博主数据时传 `0`）。
- CLI：`--version` / `-V`；帮助首行提示单价与耗时；`--dry-run` 免费验参。
- 文档：能力边界、当次快照表述、样例信封、四动作 request schema；裸 24 位 id 拒绝。
