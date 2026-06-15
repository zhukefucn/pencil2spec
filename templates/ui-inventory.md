# UI Inventory Template

> 来自 .pen 解析 + PNG Vision Extract 合并后的统一 UI 清单

## 项目信息

| 字段 | 内容 |
|------|------|
| 项目名 | {project_name} |
| 设计文件 | {path/to/file.pen} |
| 生成时间 | {datetime} |
| 页面总数 | {N} |

## 页面清单

### UI-01: {页面名称}

| 属性 | 内容 |
|------|------|
| 文件名 | 01-xxx.png |
| 页面类型 | 列表页 / 表单 / 详情 / Dashboard / 登录 / … |
| 所属模块 | {模块名} |
| 角色可见性 | 角色A(全部), 角色B(部分), … |

**模块分区：**
| 模块 | 描述 | 来源 |
|------|------|------|
| Header | 顶部导航栏 | Vision |
| FilterBar | 筛选条件区 | Vision |
| Table | 数据表格 | Vision |
| Pagination | 分页器 | Vision |
| ActionBar | 操作栏 | Vision |

**可交互元素：**
| ID | Label | Type | 位置 | 状态 | Vision tag |
|----|-------|------|------|------|------------|
| UI-01-B01 | 搜索 | button | FilterBar | Inferred | Inferred |
| UI-01-B02 | 新建 | button | ActionBar | Inferred | Inferred |
| UI-01-B03 | 编辑 | link | Table行 | TBD | TBD |

**表单字段 (如有):**
| 字段名 | Type | 必填 | 校验规则 | 来源 | 状态 |
|--------|------|------|----------|------|------|
| {name} | text/select/date/... | Y/N | {rule} | Vision/PM | Confirmed/TBD |

**表格列 (如有):**
| 列标题 | 数据类型 | 排序 | 筛选 | 来源 |
|--------|----------|------|------|------|
| {header} | text/number/date/... | Y/N | Y/N | Vision |

**可见文案：**
- Header 标题: "xxx管理"
- 新建按钮: "新建记录"
- 空态提示: "暂无数据" (TBD)

**状态覆盖：**
- [x] 默认态
- [ ] 空态
- [ ] 加载态
- [ ] 错误态
- [ ] 权限受限态
- [ ] 批量操作态

**推断导航：**
- → 点击"新建" → (TBD 目标页)
- → 点击行 → (TBD 详情页)

### UI-02: {页面名称}
{同上结构}

### UI-03: ...

## 全局组件清单

| 组件名 | .pen 组件 ID | 使用页面 | 视觉规格 |
|--------|-------------|----------|----------|
| ButtonPrimary | comp_xxx | UI-01,02,03 | 见 Visual Spec |
| DataTable | comp_yyy | UI-01 | 见 Visual Spec |
| Modal | comp_zzz | UI-03,04 | 见 Visual Spec |
| ... | ... | ... | ... |

## Token 冲突标记

| 页面 | Token | .pen 值 | PNG 估值 | 差值 | 决策 |
|------|-------|---------|----------|------|------|
| UI-01 | primary | #3b82f6 | #4a90d9 | ΔE = 3.2 | TBD-用户确认 |
| ... | ... | ... | ... | ... | ... |

## 缺失标记

| 类型 | 描述 | 影响 |
|------|------|------|
| Missing-PNG | 未提供审批页截图 | 审批页 FR/IF 全为 TBD |
| Missing-Component | .pen 无 Modal 组件 | 弹窗视觉规格需手写 |
| ... | ... | ... |
