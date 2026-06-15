# References: PNG to HTML Fidelity Tips

> 提升 PNG → HTML 还原度的关键技术参考

## 多模态模型的局限与补偿

| 局限 | 补偿方法 |
|------|----------|
| 颜色估算误差 ±10% | .pen token 优先，PNG 仅校验 |
| 小字(<10px)识别不稳定 | 用 Vision Extract 抄录文案，不依赖模型推断 |
| 复杂布局理解偏差 | 逐区域描述，避免一次生成整页 |
| 阴影值难以精确 | Visual Spec 明确指定 box-shadow 值 |
| 字体无法识别 | .pen 变量提供精确字体族名 |

## Token 优先级规则

```
.pen 变量值 > PNG 视觉估算 > 用户确认 > 合理默认值
```

具体：
- 颜色: .pen 变量精确 → PNG 视觉校验（差值 < 5% 接受）
- 字号: .pen 变量精确 → PNG 视觉估算（±1px 接受）
- 间距: .pen 属性 → PNG 视觉估算（±2px 接受）
- 圆角: .pen 变量 → 默认 6px

## HTML 单文件技巧

### 图标处理（不引用外部服务）

```html
<!-- Lucide 图标内联 SVG -->
<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" 
     fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
  <!-- Search icon -->
  <circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/>
</svg>
```

### 图片占位（不引用外部 CDN）

```html
<div style="width:200px;height:150px;background:#e5e7eb;border-radius:4px;
            display:flex;align-items:center;justify-content:center;
            color:#9ca3af;font-size:12px;">
  200 × 150
</div>
```

### 中文字体栈

```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", 
             "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", 
             Helvetica, Arial, sans-serif;
```

### Tab 切换

```html
<style>
.tab-content { display: none; }
.tab-content.active { display: block; }
.tab-btn.active { /* 选中样式 */ }
</style>

<script>
function switchTab(tabId) {
  document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
  document.getElementById(tabId).classList.add('active');
  event.target.classList.add('active');
}
</script>
```

### Modal 弹窗

```html
<style>
.modal-overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,.45); z-index:1000; }
.modal-overlay.show { display:flex; align-items:center; justify-content:center; }
</style>

<script>
function openModal(id) { document.getElementById(id).classList.add('show'); }
function closeModal(id) { document.getElementById(id).classList.remove('show'); }
</script>
```

## 常见还原问题与修复

| 问题 | 原因 | 修复 |
|------|------|------|
| 按钮颜色偏差 | 模型估色不准 | 直接写 .pen token hex 值 |
| 表格间距不对 | 默认 padding 影响 | 显式设置 padding, border-spacing: 0 |
| 字体渲染差异 | Windows/Mac 渲染不同 | font-family 写完整中文栈 |
| 弹窗背后内容滚动 | 未锁定 body | 弹窗打开时 body.style.overflow='hidden' |
| 表单项对齐问题 | inline vs block | 用 flex 布局 + gap 统一 |
| 阴影太重 | 默认值偏大 | 用 Visual Spec 中精确 box-shadow |
| 图标大小不对 | 未设 stroke-width | SVG 图标 stroke-width="2" |
| 中文行高过窄 | 未设 line-height | 正文 line-height: 1.6 |
