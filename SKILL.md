---
name: pencil-spec-designer
agent_created: true
description: >
  从 Pencil 设计稿（.pen 文件 + PNG 截图）出发，完成需求规格说明书编制，
  并用多模态大模型完成 PNG → HTML 高保真还原（解决开发工具不识别 PNG 的问题）。
  支持指定画面风格参考，确保风格统一。
---

# Pencil Spec Designer

从 Pencil 设计稿（.pen 文件 + 导出的 PNG 页面截图）出发，
经过需求规格说明书编制、视觉规格提取、交互确认，
最终用多模态大模型完成 **PNG → HTML 高保真还原**。

> **为什么先转 HTML？**
> 开发工具（IDE、低代码平台等）通常不支持多模态，无法直接"看懂"PNG。
> 提前将 PNG 转为高保真 HTML，开发者可以在任何编辑器中直接查看、修改和集成。
> HTML 中的 CSS 变量和交互逻辑也直接可供复用。

---

## 触发条件

- 用户提供 .pen 文件路径 + PNG 页面截图
- 用户说"从设计稿出需求"、"Pencil 转需求文档"、"设计稿转 HTML"
- 用户提到"需求规格说明书"且输入包含设计稿/PNG
- 用户提到"画面风格参考"、"参照 XX 系统的风格"

## 前置依赖

| 依赖 | 用途 |
|------|------|
| pencil-design skill（必须先加载） | 解析 .pen 文件、提取 token、组件结构 |
| 多模态模型（当前会话即支持） | PNG 视觉分析、布局推断、HTML 生成 |
| 用户参与 | 需求确认、TBD 解答、视觉验收、风格确认 |

## 核心原则

1. **Spec 先行，HTML 后行** — 未确认 Spec v1 不写代码
2. **双源交叉验证** — .pen 精确 token + PNG 视觉保真度，互为校验
3. **TBD 必须标记** — 不确定项标 TBD，禁止用"合理默认值"代替
4. **每次确认一个阶段** — 不可跨阶段推进
5. **.pen 值 > PNG 估算** — 颜色/字号/间距以 .pen 变量为精确源
6. **保真度目标 >= 95%** — HTML 与 PNG 差异 < 3px / ΔE < 3

---

## 画面风格参考

如果用户提供了 **画面风格参考**（如某现有系统的截图、设计稿、或品牌规范），流程如下：

### 如何工作

1. **收集参考素材** — 用户提供参考截图（如 WorkBuddy 系统截图）或描述风格关键词
2. **风格分析** — 用多模态模型分析参考截图的视觉特征
3. **风格映射表** — 将参考风格映射到本设计的 Visual Spec
4. **一致性检查** — HTML 生成后，对照参考风格检查一致性

### 分析维度

| 维度 | 说明 |
|------|------|
| 主色调 / 辅色调 / 功能色 | 按钮、链接、标签、状态 |
| 字体家族 / 字号层级 / 字重 | 标题、正文、辅助文字 |
| 圆角风格 | 尖锐 / 柔和 / 混合 |
| 阴影风格 | 轻 / 中 / 重 |
| 间距 / 留白习惯 | 页边距、卡片内边距、元素间距 |
| 图标风格 | 线性 / 面性 / 品牌定制 |
| 卡片风格 | 白底描边 / 灰底无描边 / 投影 |

### 风格参考示例（WorkBuddy）

```yaml
参考系统：WorkBuddy 工作台
风格特征：
- 主色：蓝色系 #1677FF（Arco Design 风格）
- 背景：浅灰 #F1F1F1（侧栏）/ #FAFBFC（内容区）/ #FFFFFF（卡片）
- 卡片：白底 + 1px 描边 + 轻微投影 (0,1,4,#00000014)
- 圆角：小控件 6px / 卡片 8-10px / 场景卡片 29px / 头像 999px
- 字体：Inter / PingFang SC，标题 800 weight，正文 500-600 weight
- 图标：Lucide 线性图标，16-22px
- 间距：页面 18-40px，卡片内 14-16px，元素间 6-12px
- 阴影层级：卡片 (0,1,4) / 输入框 (0,2,10) / 搜索框 (0,6,18)
```

### 无参考时的默认行为

如果用户未提供参考，则直接从 .pen 文件提取风格作为唯一来源，跳过 Phase 0。

---

## 完整工作流（6 阶段）

```mermaid
flowchart LR
    subgraph Phase0["Phase 0: 风格参考（可选）"]
        A0[参考截图] --> A1[风格分析] --> A2[Style Mapping]
    end
    subgraph Phase1["Phase 1: 设计稿解析"]
        B1[.pen → token + 组件树] --> B2[PNG → Vision Extract]
        B2 --> B3[UI Inventory]
    end
    subgraph Phase2["Phase 2: 交互梳理"]
        C1[页面跳转图] --> C2[7维度缺口分析]
    end
    subgraph Phase3["Phase 3: 规格说明书"]
        D1[FR / IF Button Card / NFR] --> D2[TBD List + PM Question Pack]
    end
    subgraph Phase4["Phase 4: 视觉规格"]
        E1[精确配色/字体/间距] --> E2[叠加风格参考]
    end
    subgraph Phase5["Phase 5: PNG→HTML 核心"]
        F1[逐页高保真转换] --> F2[视觉验收 ≥95%]
    end
    subgraph Phase6["Phase 6: 集成交付"]
        G1[导航联调] --> G2[CSS 一致性] --> G3[打包]
    end
    Phase0 --> Phase1
    Phase1 --> Phase2 --> Phase3 --> Phase4 --> Phase5 --> Phase6
```

## 阶段详解

### Phase 0: 风格参考收集（可选）

仅当用户提供了参考设计/系统截图时执行。

**步骤：**
1. 请求用户提供参考截图或风格描述
2. 用多模态模型分析参考截图 → 输出 Style Reference Table
3. 用户确认风格映射

**产出：** style-reference.md

**确认话术：**
```
我已分析参考截图，识别到以下风格特征：
- 主色: #1677FF
- 字体: Inter 14px 正文 / 20px 标题（800 weight）
- 圆角: 6px 按钮 / 10px 卡片

请确认风格分析是否准确？
```

### Phase 1: 设计稿收集与解析

**必须操作：**
1. **加载 pencil-design skill** → 读取其 SKILL.md，了解所有 MCP 工具
2. **调用 pencil_get_editor_state** → 获取 .pen 文件状态
3. **调用 pencil_batch_get** → 获取全部页面结构 / 可复用组件
4. **调用 pencil_get_variables** → 提取设计 token
5. 对每张 PNG 执行 Vision Extract（多模态模型分析）

**产出：**
- ui-inventory.md — 页面清单 + 组件清单
- design-token.md — 从 .pen 提取的精确 token

### Phase 2: 页面流与交互梳理

1. 从 .pen 的页面布局推断页面跳转关系
2. 绘制 Mermaid 流程图（实线=Confirmed, 虚线=TBD）
3. 执行 7 维度缺口分析：空态/加载态/错误态/权限受限态/批量操作态/确认弹窗/键盘操作

**产出：** flow-diagram.md + gap-analysis.md

### Phase 3: 需求规格说明书 v0.1

基于模板生成 FR / IF（含 Button Spec Card）/ NFR / TBD List / PM Question Pack。

**关键：此阶段不允许产出任何 HTML/代码。**

### Phase 4: 视觉规格提取

1. 从 .pen 变量中提取精确的颜色/字号/间距/圆角/阴影值
2. 用 PNG 视觉校验（标记偏差 > 3px 或 ΔE > 3 的冲突项）
3. **如提供风格参考，叠加风格一致化检查**
4. 输出完整的 CSS 变量定义（:root）

### Phase 5: PNG → HTML 高保真转换（核心）

> **为什么这一步如此关键？**
> 开发工具不是多模态的，不认得 PNG。
> PNG → HTML 的保真度直接决定了开发者上手后需要返工的多少。
> 目标是 **视觉还原度 >= 95%**，让开发者可以直接基于 HTML 开发，
> 无需反复对照 PNG 猜测样式值。

**生成规范：**
- 单文件 HTML，内联 CSS + JS，可直接在浏览器打开
- CSS 变量定义在 :root，与 Visual Spec 精确映射
- 语义化 HTML（header, main, nav, section）
- 文案严格从 PNG 抄录，不得意译或改写
- 交互元素可操作（Tab 切换、弹窗、表单校验）
- 图标内联 SVG（Lucide），不引用外部服务
- 图片占位块，不引用外部图片 CDN
- 字体栈含中文字体（PingFang SC / Microsoft YaHei）
- 如提供风格参考，HTML 应体现参考风格的一致性

**视觉验收标准：**
- 颜色差异 ΔE < 3
- 间距偏差 < 3px
- 布局结构一致
- 文案一致
- 交互元素功能完整

### Phase 6: HTML 集成与交付

1. 页面间导航链接联调（a href="02-xxx.html"）
2. 多页 CSS 变量一致性检查
3. 打包交付物

---

## 交付物结构

```
output/
├── spec/
│   ├── spec-v1.md
│   ├── visual-spec-sheet.md
│   ├── ui-inventory.md
│   ├── style-reference.md（如有）
│   └── flow-diagram.md
├── html/
│   ├── 01-home.html
│   ├── 02-create-task.html
│   ├── ...
│   └── index.html（页面导航索引）
├── assets/
│   └── icons/
└── README.md（含保真度声明）
```

---

## 确认门规范

使用 request_user_input 或直接与用户确认，按以下级别：

| 级别 | 时机 | 阻塞范围 |
|------|------|----------|
| P0-阻塞 | Phase 1/2/3 确认门 | 不可进入下一阶段 |
| P1-重要 | Phase 4/5 确认门 | 可继续但标记风险 |
| P2-建议 | Phase 6 集成阶段 | 不阻塞交付 |

### 超时/未回复降级

| 确认门 | 等待超时 | 降级策略 |
|--------|----------|----------|
| Phase 1 | 24h | 标记 Assumed，继续 |
| Phase 3 | 48h | 标记 TBD/risk-accepted，HTML 对应元素标注释 |
| Phase 4 | 24h | 以 .pen 值为准 |
| Phase 5 | 24h | 标记未验收页，先交付已验收页 |

---

## 多模态模型使用规范

### 数据优先级

```
.pen 变量值 > 风格参考值 > PNG 视觉估算 > 用户确认 > 合理默认值
```

| 属性 | 优先来源 | 校验来源 | 接受偏差 |
|------|---------|---------|----------|
| 颜色 | .pen token | PNG 估色 | ΔE < 3 |
| 字号 | .pen 属性 | PNG 估算 | +/- 1px |
| 间距 | .pen 属性 | PNG 估算 | +/- 2px |
| 圆角 | .pen 属性 | — | — |
| 阴影 | .pen 效果 | — | — |
| 字体族 | .pen + 风格参考 | — | — |
| 文案 | PNG 抄录 | — | 逐字不差 |

### 多模态 Prompt 模板

**PNG 分析 Prompt：**
```
分析这张 UI 设计截图，严格按以下 Vision Extract Block 格式输出。

重要规则：
- 推断项标注 [Inferred]
- 确认项（从 .pen 已知的）标注 [Confirmed]
- 不确定项标注 [TBD]
- 所有文案逐字抄录，不意译不改写
- 颜色值用占位符 {From .pen} 替代实际估算
```

**HTML 生成 Prompt：**
```
请根据以下设计规格生成高保真 HTML，要求视觉还原度 >= 95%。

为什么需要高保真？
开发工具不识别 PNG，HTML 是开发者的直接参考源。
HTML 与 PNG 的差异就是开发者需要返工的工作量。
颜色偏差 ΔE 必须 < 3，间距偏差必须 < 3px。

【1. PNG 设计稿】（此处附图）
【2. Visual Spec（精确参数，.pen 源优先）】
【3. 风格参考（如有）】
【4. 交互需求（IF-xxx）】
【5. 生成规范：单文件 HTML / CSS 变量 / 语义标签 / 文案抄录 / Lucide SVG 内联 / 中文字体栈】

输出：完整 HTML 文件代码，不加额外解释文字。
```

---

## 轻量模式

当用户需求明确为"快速将 PNG 转为 HTML，不做完整 Spec"时，使用轻量模式：

```
轻量模式流程：
Phase 0（如有风格参考）→ 跳至 Phase 4 → Phase 5 → Phase 6

跳过：Phase 1（完整 UI Inventory）/ Phase 2（流程图）/ Phase 3（Spec v0.1）

注意事项：
- 轻量模式生成的 HTML 不带交互规格标注
- 建议输出中注明 "快速原型 — 交互行为待补充"
```

---

## 异常处理

| 异常 | 处理 |
|------|------|
| .pen 文件无法打开 | 提示用户检查文件，可降级为纯 PNG 流程 |
| PNG 质量不足（模糊/截断） | 提示重新导出，建议宽度 >= 1200px |
| .pen token 与 PNG 严重不一致 | 标记冲突，请用户确认 |
| 缺少关键页面 PNG | 列出缺失页，要求补充后继续 |
| 用户未提供风格参考 | 跳过 Phase 0，以 .pen 为唯一风格源 |
| PM Question Pack 长期未回复 | 标记 TBD/risk-accepted，可降级进入 Phase 4 |
| HTML 与设计稿差异 > 5% | 重新分析 PNG + Visual Spec，修复后重验 |
| 用户只想转 HTML 不做 Spec | 使用轻量模式 |

---

## 保真度声明模板

在每个 HTML 文件头部加入：

```html
<!--
  保真度声明
  来源: {PNG 文件名}
  生成方式: 多模态大模型 PNG → HTML
  视觉偏差: 颜色 ΔE < 3 / 间距偏差 < 3px / 文案逐字抄录
  风格参考: {WorkBuddy / 无}
  状态: {已验收 / 待验收}
  验收日期: {日期}
-->
```

---

## 快速清单

### 完整模式

Phase 1 完成前：
- [ ] pencil-design skill 已加载并调用
- [ ] .pen 文件已解析，token 已提取
- [ ] 所有 PNG 已执行 Vision Extract
- [ ] UI Inventory 无遗漏页面

Phase 3 完成前：
- [ ] FR / IF / NFR 齐全
- [ ] 每个 IF 有按钮卡片
- [ ] TBD List 非空
- [ ] PM Question Pack 已生成
- [ ] 无 HTML/代码产出

Phase 5 完成前：
- [ ] 每页 HTML 已验收（偏差 < 3px / ΔE < 3）
- [ ] Visual Spec 精确映射到 CSS 变量
- [ ] 风格参考已一致化（如提供）

Phase 6 完成前：
- [ ] 页面间导航链接有效
- [ ] CSS 变量跨文件一致
- [ ] 交付物结构完整
- [ ] README 含保真度声明
