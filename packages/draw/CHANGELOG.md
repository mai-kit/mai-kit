# @mai-kit/draw

## 0.2.2

### Patch Changes

- 89dedf0: 升级运行时依赖（`zod` 至 `^4.6.7`、`satori` 至 `^0.67.2`、`react` 至 `^19.3.1`），修复相关安全告警并验证 Node 与 Web 渲染。
- Updated dependencies [89dedf0]
  - @mai-kit/prober@0.3.2

## 0.2.1

### Patch Changes

- Updated dependencies [4ccd9a2]
  - @mai-kit/prober@0.3.1

## 0.2.0

### Minor Changes

- 8d04db8: 允许通过 `RenderOptions.header` 自定义各类图的左上品牌页眉，未传时不绘制品牌文字。

## 0.1.3

### Patch Changes

- 24b251b: 补充各 npm 包的核心搜索关键词。
- 375f0de: 升级 Satori 渲染依赖至 0.26.0，并验证 Node 与 Web 各版式输出。
- Updated dependencies [24b251b]
- Updated dependencies [5f83e50]
- Updated dependencies [82b2e2e]
  - @mai-kit/assets@0.1.3
  - @mai-kit/prober@0.3.0
  - @mai-kit/shared@0.1.2
  - @mai-kit/utils@0.1.2

## 0.1.2

### Patch Changes

- 3a0f621: 收紧适配器缺失字段与异常响应处理，避免伪造默认数据；Draw 批量复用曲目索引并限制素材
  并发；assets 将徽章合并为单一运行时清单，并增加真实浏览器 smoke 门禁。
- Updated dependencies [3a0f621]
  - @mai-kit/assets@0.1.2
  - @mai-kit/prober@0.2.0

## 0.1.1

### Patch Changes

- Updated dependencies [b2eecbc]
  - @mai-kit/prober@0.1.1
  - @mai-kit/shared@0.1.1
  - @mai-kit/utils@0.1.1
  - @mai-kit/assets@0.1.1
