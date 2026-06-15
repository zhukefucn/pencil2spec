# Visual Spec Sheet

> 精确视觉参数表 — Phase 5 PNG→HTML 的**唯一参照源**
>
> 数据来源: .pen 变量 (优先) + PNG 视觉校验

---

## 项目信息

| 字段 | 内容 |
|------|------|
| 项目名 | {project_name} |
| 设计文件 | {.pen path} |
| 生成时间 | {datetime} |
| 来源 | .pen: {解析时间} / PNG: {Vision Extract 时间} |

---

## 1. CSS 全局变量定义

```css
:root {
  /* ===== 主色调 ===== */
  --color-primary: {#hex};
  --color-primary-hover: {#hex};
  --color-primary-active: {#hex};
  --color-primary-light: {#hex};

  /* ===== 功能色 ===== */
  --color-success: {#hex};
  --color-warning: {#hex};
  --color-error: {#hex};
  --color-info: {#hex};

  /* ===== 中性色 ===== */
  --color-text-primary: {#hex};
  --color-text-secondary: {#hex};
  --color-text-disabled: {#hex};
  --color-bg-page: {#hex};
  --color-bg-container: {#hex};
  --color-bg-elevated: {#hex};
  --color-border: {#hex};
  --color-divider: {#hex};

  /* ===== 圆角 ===== */
  --radius-sm: {N}px;
  --radius-md: {N}px;
  --radius-lg: {N}px;
  --radius-full: 9999px;

  /* ===== 间距 ===== */
  --spacing-xs: {N}px;
  --spacing-sm: {N}px;
  --spacing-md: {N}px;
  --spacing-lg: {N}px;
  --spacing-xl: {N}px;
  --spacing-page: {N}px;
  --spacing-card: {N}px;

  /* ===== 阴影 ===== */
  --shadow-sm: {value};
  --shadow-md: {value};
  --shadow-lg: {value};

  /* ===== 字体 ===== */
  --font-family-base: "{family}";
  --font-family-mono: "{mono family}";

  /* ===== 字号 ===== */
  --text-xs: {N}px;
  --text-sm: {N}px;
  --text-base: {N}px;
  --text-lg: {N}px;
  --text-xl: {N}px;
  --text-2xl: {N}px;

  /* ===== 行高 ===== */
  --leading-tight: {value};
  --leading-normal: {value};
  --leading-relaxed: {value};

  /* ===== 字重 ===== */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;

  /* ===== 过渡 ===== */
  --transition-fast: 150ms ease;
  --transition-normal: 250ms ease;
}
```

---

## 2. 颜色规范

### 2.1 主色调

| Token 名 | HEX | HSL | 用途 | CSS 变量 |
|-----------|-----|-----|------|----------|
| primary | #3b82f6 | -- | 主按钮背景、链接色 | --color-primary |
| primary-hover | #2563eb | -- | 主按钮 hover | --color-primary-hover |
| primary-light | #dbeafe | -- | 选中背景、浅色状态 | --color-primary-light |

### 2.2 功能色

| Token 名 | HEX | 用途 |
|-----------|-----|------|
| success | #10b981 | 成功状态、成功 toast |
| warning | #f59e0b | 警告状态 |
| error | #ef4444 | 错误提示、危险按钮 |
| info | #3b82f6 | 信息提示 |

### 2.3 中性色

| Token 名 | HEX | 用途 |
|-----------|-----|------|
| text-primary | #1f2937 | 主文字 |
| text-secondary | #6b7280 | 辅助文字、描述 |
| text-disabled | #d1d5db | 禁用文字 |
| bg-page | #f5f5f5 | 页面背景 |
| bg-container | #ffffff | 卡片/容器背景 |
| bg-elevated | #ffffff | 弹窗/下拉背景 |
| border | #e5e7eb | 边框 |
| divider | #f3f4f6 | 分割线 |

### 2.4 颜色冲突记录

| 冲突 ID | Token | .pen 值 | PNG 估值 | ΔE | 决策 | 决策人 |
|----------|-------|---------|----------|-----|------|--------|
| COLOR-01 | primary | #3b82f6 | #4a90d9 | 3.2 | 以.pen为准 | - |

---

## 3. 排版规范

### 3.1 字体族

| Token 名 | 值 | 用途 |
|-----------|-----|------|
| font-base | -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif | 正文 |
| font-mono | "SF Mono", "Fira Code", monospace | 代码/数据 |

### 3.2 字号层级

| Token 名 | 字号 | 行高 | 字重 | 用途 | Tailwind |
|-----------|------|------|------|------|----------|
| text-2xl | 24px | 32px | 700 | 页面标题 | text-2xl font-bold |
| text-xl | 20px | 28px | 600 | 区块标题 | text-xl font-semibold |
| text-lg | 18px | 26px | 600 | 卡片标题 | text-lg font-semibold |
| text-base | 16px | 24px | 500 | 表格行列 | text-base font-medium |
| text-sm | 14px | 22px | 400 | 正文 | text-sm |
| text-xs | 12px | 18px | 400 | 辅助/标签 | text-xs |

### 3.3 排版冲突记录

| 冲突 ID | Token | .pen 值 | PNG 估值 | 决策 |
|----------|-------|---------|----------|------|

---

## 4. 间距规范

### 4.1 全局间距

| Token 名 | 值 (px) | 用途 | CSS |
|-----------|---------|------|-----|
| spacing-page | 24 | 页面内边距 | padding: var(--spacing-page) |
| spacing-card | 16 | 卡片内边距 | padding: var(--spacing-card) |
| spacing-item | 12 | 列表项间距 | gap: var(--spacing-item) |
| spacing-field | 8 | 表单项垂直间距 | gap: var(--spacing-field) |
| spacing-tight | 4 | 紧凑间距 | gap: var(--spacing-tight) |

### 4.2 组件间距

| 组件 | 内间距 | 外间距 | 元素间距 |
|------|--------|--------|----------|
| Button | 8px 16px | - | icon 与文字: 6px |
| Input | 8px 12px | - | prefix 与输入: 4px |
| Card | 16px | 12px (卡片间) | - |
| Table Cell | 12px 16px | - | - |
| Modal | 24px | - | 标题与内容: 16px |

---

## 5. 圆角规范

| Token 名 | 值 | 用途 |
|-----------|-----|------|
| radius-sm | 4px | 输入框、标签 |
| radius-md | 6px | 按钮、卡片 |
| radius-lg | 8px | 弹窗 |
| radius-full | 9999px | 圆形头像、药丸标签 |

---

## 6. 阴影规范

| Token 名 | 值 | 用途 |
|-----------|-----|------|
| shadow-sm | 0 1px 2px rgba(0,0,0,0.05) | 卡片 |
| shadow-md | 0 4px 6px rgba(0,0,0,0.07) | 下拉 |
| shadow-lg | 0 10px 25px rgba(0,0,0,0.1) | 弹窗 |

---

## 7. 组件视觉规格

### 7.1 ButtonPrimary

| 属性 | 值 |
|------|-----|
| 背景色 | var(--color-primary) |
| 文字色 | #ffffff |
| 圆角 | var(--radius-md) |
| 内边距 | 8px 16px |
| 字号 | var(--text-sm) |
| 字重 | var(--font-medium) |
| 行高 | 1.5 |
| Hover | 背景色 → var(--color-primary-hover) |
| Active | 背景色 → var(--color-primary-active) |
| Focus | outline: 2px solid var(--color-primary-light) |
| Disabled | opacity: 0.5; cursor: not-allowed |
| Loading | spinner 替换文字, 禁止点击 |
| 图标间距 | icon 右侧 6px |
| 来源 | .pen: {组件ID} |

### 7.2 ButtonSecondary

| 属性 | 值 |
|------|-----|
| 背景色 | transparent / #ffffff |
| 文字色 | var(--color-text-primary) |
| 边框 | 1px solid var(--color-border) |
| 圆角 | var(--radius-md) |
| 内边距 | 8px 16px |
| Hover | 背景色 #f9fafb |
| ... | ... |

### 7.3 Input

| 属性 | 值 |
|------|-----|
| 背景色 | var(--color-bg-container) |
| 边框 | 1px solid var(--color-border) |
| 圆角 | var(--radius-sm) |
| 内边距 | 8px 12px |
| 字号 | var(--text-sm) |
| Placeholder 色 | var(--color-text-disabled) |
| Focus | 边框色 → var(--color-primary); outline: none; box-shadow: 0 0 0 2px var(--color-primary-light) |
| Error | 边框色 → var(--color-error); 下方红色文字提示 |
| Disabled | 背景色 → #f9fafb; 文字色 → var(--color-text-disabled) |
| 来源 | .pen: {组件ID} |

### 7.4 Card

| 属性 | 值 |
|------|-----|
| 背景色 | var(--color-bg-container) |
| 边框 | 1px solid var(--color-border) |
| 圆角 | var(--radius-md) |
| 内边距 | var(--spacing-card) |
| 阴影 | var(--shadow-sm) |
| 来源 | .pen: {组件ID} |

### 7.5 Table

| 属性 | 值 |
|------|-----|
| 表头背景 | #f9fafb |
| 表头文字 | var(--color-text-secondary); var(--text-xs); var(--font-medium) |
| 表头高 | 40px |
| 行高 | 48px |
| 单元格内边距 | 12px 16px |
| 分割线 | 1px solid var(--color-divider) |
| 行 Hover | 背景色 #fafafa |
| 行选中 | 背景色 var(--color-primary-light) |
| 来源 | .pen: {组件ID} |

### 7.6 Modal

| 属性 | 值 |
|------|-----|
| 宽度 | {N}px (固定) / {N}% (自适应) |
| 最大宽度 | {N}px |
| 内边距 | 24px |
| 遮罩色 | rgba(0,0,0,0.45) |
| 圆角 | var(--radius-lg) |
| 关闭按钮 | 右上角 ×; hover 变深 |
| Header 高度 | 56px (含关闭按钮) |
| Footer 内边距 | 16px 24px |
| 来源 | .pen: {组件ID} |

### 7.7 Pagination

| 属性 | 值 |
|------|-----|
| 位置 | 表格下方右对齐 |
| 按钮样式 | 同 ButtonSecondary; 当前页用 ButtonPrimary |
| 尺寸 | 32px × 32px |
| 间距 | 8px |
| 总条数 | 左侧 "共 N 条" |

---

## 8. 图标规范

| 图标 | 用途 | SVG/Lucide 映射 | 尺寸 |
|------|------|-----------------|------|
| 搜索 | 搜索按钮前缀 | Search | 16px |
| 编辑 | 编辑按钮 | Pencil | 16px |
| 删除 | 删除按钮 | Trash2 | 16px |
| 新增 | 新建按钮 | Plus | 16px |
| 箭头 | 后退/前进 | ChevronLeft/Right | 16px |
| ... | ... | ... | ... |

---

## 9. 响应式断点 (TBD)

| 断点 | 宽度 | 布局变化 |
|------|------|----------|
| lg | ≥1280px | 默认布局，侧边栏可见 |
| md | 768–1279px | 侧边栏折叠 (TBD) |
| sm | <768px | 移动端适配 (TBD) |

---

## 10. 逐页视觉差异记录

| 页面 | 差异类型 | 描述 | 是否修复 |
|------|----------|------|----------|
| UI-01 | SpacingDrift | 表格与筛选栏间距 PNG 为 20px，.pen 为 16px | 以.pen为准 |
| ... | ... | ... | ... |
