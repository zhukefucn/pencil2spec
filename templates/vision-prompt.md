# Vision Prompt Template

> 在多模态模型中分析 PNG 时使用此提示词

---

## 单页分析 Prompt

```
分析这张 UI 设计截图，严格按以下 Vision Extract Block 格式输出。

**重要规则：**
- 推断项（从视觉猜测的）标注 [Inferred]
- 确认项（从设计文件已知的）标注 [Confirmed]
- 不确定项标注 [TBD]
- 所有文案逐字抄录，不意译不改写

---

## Vision Extract: UI-NN ({filename})

**Page type:** 列表页 / 表单 / 详情 / Dashboard / 登录 / 弹窗 / 其他

**Modules:**
（列举所有可识别的功能区域，如 header, sidebar, filter-bar, table, pagination, action-bar, card-grid, form 等）

**Controls:**

| Label | Type | 所在模块 | 视觉标记 |
|-------|------|---------|---------|
| （每个可点击/输入的元素一行，包括按钮、链接、输入框、下拉、Tab、复选框、开关等） |

**Form fields:** （如有表单）
| 字段名 | 类型 | 是否显示必填 | 占位文案 |
|--------|------|-------------|---------|

**Table columns:** （如有表格）
| 列标题 | 数据类型 | 是否有操作列 |

**Visible copy:** （逐字抄录所有可见中文文案）
- 页面标题: "xxx"
- 按钮: "新建", "搜索", "导出", ...
- 表头: "名称", "创建时间", ...
- 提示文案: ...

**Color observations:**
- 主色调 (主按钮/链接): 估算 HEX 或描述
- 页面背景色: 估算 HEX 或描述
- 文字主色: 估算 HEX
- 边框/分割线色: 估算 HEX

**Typography observations:**
- 页面标题字号: 估算 px
- 正文字号: 估算 px
- 辅助文字字号: 估算 px

**Spacing observations:**
- 页面边距: 估算 px
- 卡片/区域内边距: 估算 px
- 表格行高: 估算 px

**States shown:** （勾选所见状态）
- [ ] 默认态
- [ ] 空态
- [ ] 加载态
- [ ] 错误态
- [ ] 选中态

**Inferred navigation:**
（从按钮文案推断可能的跳转，格式："{按钮文案}" → (TBD 目标页)）

**Conflicts with .pen analysis:**
（如果已有 .pen 解析数据，列出与 PNG 视觉不一致的地方）
```

---

## HTML 生成 Prompt

```
请根据以下设计规格生成高保真 HTML，要求单文件可直接在浏览器打开。

**输入资料：**

【1. PNG 设计稿】
（此处附图）

【2. Visual Spec（精确参数）】
颜色：
- 主色: {hex}
- 背景色: {hex}
- 文字主色: {hex}
- 边框色: {hex}

字体：
- 字体族: {family}
- 标题: {size}/{weight}
- 正文: {size}/{weight}

间距：
- 页边距: {N}px
- 卡片内边距: {N}px

圆角：
- 按钮/卡片: {N}px

【3. 交互需求（Spec v1 中 IF-xxx）】
IF-001: {按钮名} — {操作流程}
IF-002: ...

【4. 生成规范】
1. 文件结构: 单 HTML，所有 CSS 在 <style> 标签内，JS 在 </body> 前
2. CSS 变量: 所有设计 token 定义在 :root，与 Visual Spec 精确映射
3. HTML 语义: 使用 <header>, <main>, <section>, <nav> 等语义标签
4. 文案: 严格从 PNG/Vision Extract 抄录，不得随意更改
5. 交互: Tab 切换、弹窗显示/隐藏、简单表单校验用纯 JS 实现
6. 尺寸: 默认 1280px 宽度布局
7. 图标: 用 Lucide SVG 图标或 Unicode 符号替代，不引用外部字体
8. 图片占位: 用带尺寸的灰色占位块（不引用外部图片服务）
9. 保真度: 视觉还原度目标 ≥ 90%，重点保证颜色/字体/间距/圆角

输出: 完整 HTML 文件代码，不加解释文字。
```

---

## 视觉验收 Prompt

```
请对比以下两张图，找出 HTML 实现与设计稿之间的差异。

【图1: 设计稿 PNG】
（附原始 PNG）

【图2: HTML 截图】
（附 HTML 截图）

请列出：
1. 颜色差异（标注位置 + 估算色差）
2. 字号/字重差异
3. 间距差异（padding/margin/gap，估算 px 偏差）
4. 圆角差异
5. 布局结构差异（元素位置/对齐）
6. 缺失的元素
7. 额外多余的元素

输出格式：
| 差异类型 | 位置 | 设计稿 | HTML | 建议修复 |
|----------|------|--------|------|----------|

严重度评级：
- Critical (影响整体布局): ...
- Major (视觉偏差明显): ...
- Minor (细节偏差 < 3px 或 < 5% 色差): ...
```
