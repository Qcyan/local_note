# 笔记首页导航设计文档

**日期：** 2026-04-16  
**项目：** cyan/note 静态站点（部署至 Vercel）

---

## 概述

为 `D:\qiushiqing\cyan\note` 目录下的静态 HTML/Markdown 文件构建一个统一导航首页，手机端优先，风格极简，与现有 `note.html` 视觉保持一致。

---

## 文件结构

```
/
├── index.html      ← 首页导航（自动读取 pages.json 渲染）
├── pages.json      ← 页面配置，唯一需要手动维护的文件
├── viewer.html     ← 通用 Markdown 渲染页
├── note.html       ← 现有页面（美背瘦腿训练计划）
└── ...             ← 其他 HTML / Markdown 文件
```

---

## pages.json 格式

```json
[
  { "category": "运动", "icon": "💪", "title": "美背瘦腿训练计划", "file": "note.html" },
  { "category": "基金", "icon": "📈", "title": "沪深300指数基金操作建议", "file": "fund-hs300.html" },
  { "category": "基金", "icon": "📈", "title": "纳指100定投策略", "file": "fund-nasdaq.md" }
]
```

字段说明：
- `category`：分类名称，相同名称自动归组
- `icon`：分类图标 emoji，同一分类的所有条目保持相同图标，首页取该分类第一条的图标展示
- `title`：页面显示名称
- `file`：文件路径（相对根目录）

---

## index.html 行为

### 第一级：分类列表
- 读取 `pages.json`，按 `category` 分组
- 每个分类显示为一张卡片：图标 + 分类名 + 页面数量 + 右箭头
- 点击分类 → 切换到该分类的子页面列表（无页面跳转，JS 切换视图）

### 第二级：子页面列表
- 顶部显示「← 返回」+ 分类名
- 每个页面显示：标题 + 文件类型标签（HTML / MD）+ 右箭头
- 点击页面：
  - `.html` 文件 → 直接 `window.location.href` 跳转
  - `.md` 文件 → 跳转至 `viewer.html?file=xxx.md`

---

## viewer.html 行为

- 从 URL 参数 `?file=` 读取 Markdown 文件路径
- 使用 CDN 引入 `marked.js` 渲染 Markdown 内容
- 样式与整体风格一致（同 CSS 变量）
- 顶部显示「← 返回」按钮（`history.back()`）

---

## 视觉规范

- 与 `note.html` 保持一致的 CSS 变量体系：
  - 背景：`#fafaf8`，卡片：`#ffffff`
  - 主色：`#1a1a18`，次色：`#6b6b68`
  - 强调色：`#185FA5`（蓝），边框：`rgba(0,0,0,0.12)`
  - 圆角：`10px`，字体：`-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`
- 布局：`max-width: 480px`，水平居中，`padding: 1.5rem`
- 手机端优先，无需响应式断点

---

## 添加新页面的工作流

1. 将 `.html` 或 `.md` 文件放入项目根目录
2. 在 `pages.json` 末尾添加一条记录
3. 推送到 Vercel，自动部署完成

---

## 不在范围内

- 搜索功能
- 页面排序 / 拖拽
- 用户登录 / 权限控制
- 自动扫描目录（需构建工具，增加复杂度）
