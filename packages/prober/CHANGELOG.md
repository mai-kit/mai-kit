# @mai-kit/prober

## 0.3.2

### Patch Changes

- 89dedf0: 升级运行时依赖（`zod` 至 `^4.6.7`、`satori` 至 `^0.67.2`、`react` 至 `^19.3.1`），修复相关安全告警并验证 Node 与 Web 渲染。

## 0.3.1

### Patch Changes

- 4ccd9a2: 标记水鱼 Developer-Token 选项已弃用，说明官方接口停服时间及公开 B50、Import-Token 的不受影响路径；补充 HTTP 410 回归测试。保持既有请求行为与公开 API 不变。

## 0.3.0

### Minor Changes

- 82b2e2e: 按 LXNS 与 Diving-Fish 当前官方接口重整玩家能力：LXNS 开发者查询改为绑定玩家对象，个人端补齐排行、收藏品、导出与年度总结并移除不存在的 Recent；水鱼补充按曲目和按版本成绩查询，并修正宴会场映射及完整 records 的 B50 重算。

### Patch Changes

- 24b251b: 补充各 npm 包的核心搜索关键词。
- 5f83e50: 使用 Zod Mini 校验 LXNS、Diving-Fish 与内置标签快照的外部 JSON，并在 database 缓存命中时复用端点 decoder；同时兼容水鱼的空白曲名与等级文案 `chart_stats.diff`，并将 LXNS 收藏要求中误放在 `fc` 的 FS 码归一到 `fs`。
- Updated dependencies [24b251b]
  - @mai-kit/shared@0.1.2

## 0.2.0

### Minor Changes

- 3a0f621: 收紧适配器缺失字段与异常响应处理，避免伪造默认数据；Draw 批量复用曲目索引并限制素材
  并发；assets 将徽章合并为单一运行时清单，并增加真实浏览器 smoke 门禁。

## 0.1.1

### Patch Changes

- b2eecbc: 精简 npm 发布内容，不再携带不必要的 TypeScript 源码。
- Updated dependencies [b2eecbc]
  - @mai-kit/shared@0.1.1
