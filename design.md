# 灵创Ai Design System

> 京东萤火虫 AI 内容供给 · 灵创Ai 产品设计规范 · 灵动紫 #A468FF · Claude-style 大圆角

---

## 1. 品牌基因与设计理念

### 1.1 品牌定位

**灵创Ai** — 京东内部开发的一款差异化 AI 内容生成工具，属于萤火虫 AI 内容供给下的产品。其工作流作为生产中心，提供涵盖广泛商品品类及电商场景的通用与垂直工作流工具。灵创产品致力于构建从内容生产、发布到数据回收的闭环系统，并通过数据验证与迭代优化生产策略。

### 1.2 品牌个性

| 关键词 | 释义 |
|--------|------|
| **智慧** | AI 驱动的专业能力，值得信赖 |
| **灵动** | 轻盈流畅的交互体验，而非沉重笨拙 |
| **温暖** | 紫色的亲和力 + 大圆角的柔和感，降低 AI 的距离感 |
| **专业** | 京东内容生态的品质要求，信息密度与留白的平衡 |

### 1.3 设计理念

灵创Ai 的设计语言围绕四个核心视觉特征展开：

- **灵动紫** 作为品牌主色，传递 AI 智能与创造力
- **大圆角** 风格，营造亲和、现代的交互感受
- **冷紫灰** 中性色体系，确保内容可读性与视觉层次
- **紫调阴影** 统一的光影语言，增强品牌一致性

---

## 2. 设计语言要求

### 2.1 核心原则

#### P1 — 内容优先 (Content First)

- AI 生成的内容是产品核心价值，设计服务于内容的呈现与可读性
- 界面元素（导航、工具栏、边栏）保持克制，不与内容区域争夺注意力
- 留白即呼吸：内容区域至少保留 60% 以上的视觉占比

#### P2 — 渐进呈现 (Progressive Disclosure)

- AI 流式输出天然具有时间维度，设计应顺应这一节奏
- 信息分层：核心结果 → 辅助选项 → 高级设置，逐层展开
- 避免一次性堆砌所有功能入口，按场景按需显露

#### P3 — 轻量感知 (Lightweight Perception)

- 减少视觉噪声：边框尽量使用 1px，优先用留白和背景色区分层级
- 状态反馈轻而明确：hover 用 `translateY(-1px~-4px)` + 阴影加深，而非颜色突变
- 动效时长控制在 `150ms~300ms`，缓动函数偏好 `ease-out`

#### P4 — AI 拟人化 (AI Personality)

- AI 输出内容使用品牌紫背景气泡（`surface/ai-bubble`），与用户灰色气泡区分
- AI 的"存在感"通过紫色调暗示，而非拟人头像或过度动画
- 代码块、生成结果等 AI 输出区域使用深色背景（`surface/code-block`），形成视觉焦点

### 2.2 色彩使用规范

#### 紫色使用克制原则

- 品牌紫 `#A468FF` 仅用于 **主操作按钮、Focus 态、品牌标识、AI 气泡**
- 同一视窗内，紫色面积占比不超过 **15%**，避免视觉疲劳
- 非交互元素禁止使用 Primary 500~600，改用 50~200 的浅紫做装饰

#### 功能色语义严格绑定

| 颜色 | 唯一语义 | 禁止用于 |
|------|----------|----------|
| 创意红 `#FE7485` | 错误、危险、删除 | 普通强调、装饰 |
| 萤火黄 `#FFD269` | 警告、待处理 | 成功、品牌元素 |
| 成功绿 `#3DB88C` | 成功、运行中、完成 | 品牌元素、普通链接 |

#### 深浅配对规则

- Tag/Badge：浅底 + 深文（如 Success Tag = `#EEFBF5` 底 + `#186548` 字）
- 确保浅色背景与深色文本的对比度 ≥ **4.5:1**（WCAG AA 标准）

### 2.3 排版规范

#### 字号使用纪律

- **页面内最多同时出现 4 级字号**，避免层级混乱
- 标题与正文的字号比不低于 **1.2x**
- 正文默认使用 `body-md`（14px），仅在大段 AI 输出时使用 `body-lg`（15px）

#### 中英混排

- 中文使用 `PingFang SC` / `Noto Sans SC`，英文优先 `Inter`
- 等宽场景（代码、Token、Hex 值）统一使用 `JetBrains Mono`
- 中英文之间自动加入半角空格（可通过 CSS `text-autospace` 或前端处理）

#### 行高与段间距

- 所有正文行高固定 `1.6`，不随字号变化
- 段落间距使用 `space-4`（16px），标题与内容间距使用 `space-6`（24px）

### 2.4 圆角体系规范

#### 层级匹配原则

圆角大小与元素层级正相关 — 越大的容器，圆角越大：

```
页面级容器   →  无圆角或 xs (0~4px)
卡片/面板     →  lg (16px)
按钮/输入框   →  sm~md (8~12px)
内联元素      →  xs (4px)
胶囊/Pill     →  full (9999px)
```

#### 不对称圆角 (Squircle Corners)

- 对话气泡使用不对称圆角标识发言方向：
  - AI 气泡：左下角 4px，其余 20px → 视觉指向左侧（AI 位置）
  - 用户气泡：右下角 4px，其余 20px → 视觉指向右侧（用户位置）
- 不对称圆角仅限对话场景，其他组件保持四角统一

### 2.5 阴影使用规范

#### 紫调阴影原则

- 所有阴影必须带品牌紫色调（`rgba(164,104,255, α)`），禁止使用纯黑阴影
- 阴影等级与交互层级对应：

| 层级 | 阴影 | 场景 |
|------|------|------|
| 静止 | `shadow-xs` ~ `shadow-sm` | 卡片默认状态 |
| 悬浮 | `shadow-md` | Hover 反馈 |
| 浮层 | `shadow-lg` | Toast、Dropdown、Popover |
| 模态 | `shadow-xl` | Modal、Dialog |
| 聚焦 | `primary-glow` | Input Focus、Prompt Bar Focus |

#### 阴影禁止项

- 不使用 `inset` 内阴影（与大圆角风格冲突）
- 不叠加超过 2 层阴影（保持轻量感）

### 2.6 动效与交互规范

#### 时长分级

| 类型 | 时长 | 缓动 | 示例 |
|------|------|------|------|
| 微交互 | 150ms | `ease-out` | 按钮 hover、颜色变化 |
| 元素过渡 | 200ms | `ease-out` | 卡片升起、阴影变化 |
| 面板展开 | 300ms | `ease-in-out` | 侧边栏、Drawer |
| 页面切换 | 400ms | `ease-in-out` | 路由过渡 |

#### 交互反馈模式

- **Hover 上浮**：`translateY(-1px)` ~ `translateY(-4px)` + 阴影升级，暗示可点击
- **Focus 光晕**：使用 `primary-glow` 而非仅改边框色，增强可见性
- **点击回弹**：可选 `scale(0.98)` 持续 100ms，提供点击确认感
- **加载态**：使用品牌紫渐变脉冲动画，避免传统灰色 skeleton 的廉价感

#### AI 流式输出动效

- 文本逐字/逐句出现，无需额外动画修饰
- 气泡容器高度使用 `auto` + `transition: height 200ms`，平滑扩展
- 输出完成后无跳动收尾动画，保持内容稳定

### 2.7 布局与栅格

#### 页面结构

```
┌─────────────────────────────────────┐
│  Nav Bar (fixed, blur backdrop)     │  高度 48px
├──────────┬──────────────────────────┤
│ Sidebar  │                          │
│ 240px    │     Content Area         │
│ (可折叠)  │     max-width: 1200px    │
│          │     padding: 0 32px      │
│          │                          │
└──────────┴──────────────────────────┘
```

- 页面最大宽度 `1200px`，居中对齐
- 侧边栏固定 `240px`，支持折叠至图标模式（56px）
- 导航栏使用 `backdrop-filter: blur(12px)` 毛玻璃效果
- 内容区左右 padding `32px`，移动端降为 `16px`

#### 响应式断点

| 断点 | 宽度 | 调整 |
|------|------|------|
| Mobile | ≤ 768px | 侧边栏隐藏，padding 收窄至 16px，色块缩小 |
| Tablet | 769px ~ 1024px | 侧边栏折叠为图标模式 |
| Desktop | ≥ 1025px | 完整布局 |

### 2.8 无障碍 (Accessibility)

- 所有文本与背景色对比度满足 **WCAG AA** 标准（正文 ≥ 4.5:1，大标题 ≥ 3:1）
- Focus 态使用 `primary-glow` 光晕，确保键盘导航可见
- 功能色不作为唯一区分手段 — 错误状态同时具备红色 + 图标 + 文案三重提示
- 交互元素最小点击区域 `36px x 36px`（Button SM 高度 28px 需加 padding 补齐）
- 动效提供 `prefers-reduced-motion` 降级方案

### 2.9 暗色模式指引 (Dark Mode Guidelines)

当前设计系统以亮色模式为基础，暗色模式遵循以下映射原则：

| 亮色 Token | 暗色映射 | 说明 |
|------------|----------|------|
| `surface/page` #FAFAFB | → `#12111F` (gray-950) | 页面底色反转 |
| `surface/card` #FFFFFF | → `#1E1C30` (gray-900) | 卡片用深灰 |
| `text/primary` #1E1C30 | → `#EAE8EE` (gray-200) | 文本反转 |
| `border/default` #EAE8EE | → `#34314A` (gray-800) | 边框降低对比 |
| Primary 500 `#A468FF` | → 保持不变 | 品牌色亮暗通用 |
| `surface/ai-bubble` | → `#2A1F40` (自定义深紫) | AI 气泡暗色版 |
| `surface/code-block` | → 保持不变 | 已经是深色 |

- 阴影在暗色模式下降低透明度 50%，避免过重
- `primary-glow` 在暗色模式下适当增加发光强度以保持可见

### 2.10 设计语言 DO's & DON'Ts

#### DO (推荐)

- 使用语义化 Token（`surface/card`）而非硬编码 Hex 值
- 保持组件间距对齐 4px 网格
- 对话界面中 AI 与用户气泡使用不同背景色区分
- 按钮变体对应明确语义：Primary = 主操作，Danger = 破坏性操作
- 代码区域使用深色背景 + 品牌色语法高亮
- 使用 `backdrop-filter: blur()` 为固定导航增加层次感
- Tag 采用浅底深文的轻量表达

#### DON'T (禁止)

- 在同一页面使用超过 2 种按钮变体（Primary + 一种辅助即可）
- 将品牌紫用于大面积背景填充（最多 15%）
- 使用纯黑 `#000000` 作为文本或背景色（始终使用冷紫灰色阶）
- 混用不同圆角值（同一容器层级内圆角保持一致）
- 在非错误场景使用创意红，在非警告场景使用萤火黄
- 使用纯黑阴影 `rgba(0,0,0, α)` 作为主阴影（必须带紫调）
- 文本行高随意修改（全局固定 1.6）
- 在一个页面中使用超过 4 级字号层级

---

## 3. Color Palette 色彩体系

### 3.1 灵动紫 Primary · Brand Color: `#A468FF`

| Step | Hex | 用途 |
|------|-----|------|
| 50 | `#F5EEFF` | AI 气泡背景、选中态背景、信息提示背景 |
| 100 | `#E8D9FF` | Secondary 按钮 hover、高亮背景 |
| 200 | `#D4BBFF` | 圆角装饰边框 |
| 300 | `#BF9AFF` | 代码高亮关键字 |
| 400 | `#B27EFF` | — |
| **500** | **`#A468FF`** | **品牌主色**：Primary 按钮、Focus 边框、品牌文本、品牌图标 |
| 600 | `#8B4EE8` | Primary 按钮 hover、链接文本 |
| 700 | `#7238CC` | Tag primary 文本、inline code 文本 |
| 800 | `#5A28A8` | — |
| 900 | `#431C80` | — |

### 3.2 深紫 DeepPurple · `#6B36FA`

| Step | Hex |
|------|-----|
| 50 | `#F0EAFF` |
| 100 | `#DDD0FE` |
| 200 | `#C0ABFD` |
| 300 | `#A082FC` |
| 400 | `#865CFB` |
| **500** | **`#6B36FA`** |
| 600 | `#5728D9` |
| 700 | `#441DB8` |
| 800 | `#331497` |
| 900 | `#240E70` |

### 3.3 创意红 Red · `#FE7485`

| Step | Hex |
|------|-----|
| 50 | `#FFF0F2` |
| 100 | `#FFD9DE` |
| 200 | `#FFB3BD` |
| 300 | `#FF939F` |
| **400** | **`#FE7485`** |
| 500 | `#E8566A` |
| 600 | `#CC3E55` |
| 700 | `#A62C42` |
| 800 | `#801E32` |
| 900 | `#5C1224` |

### 3.4 萤火黄 Yellow · `#FFD269`

| Step | Hex |
|------|-----|
| 50 | `#FFFBF0` |
| 100 | `#FFF2D4` |
| 200 | `#FFE6AB` |
| 300 | `#FFDC88` |
| **400** | **`#FFD269`** |
| 500 | `#E8B84A` |
| 600 | `#CC9E33` |
| 700 | `#A67E22` |
| 800 | `#806015` |
| 900 | `#5C440D` |

### 3.5 成功绿 Green · `#3DB88C`

| Step | Hex |
|------|-----|
| 50 | `#EEFBF5` |
| 100 | `#D4F5E5` |
| 200 | `#A8EBCC` |
| 300 | `#72DEB0` |
| **400** | **`#3DB88C`** |
| 500 | `#2E9B74` |
| 600 | `#22805E` |
| 700 | `#186548` |
| 800 | `#104D36` |
| 900 | `#0A3826` |

### 3.6 冷紫灰 Gray

| Step | Hex | 用途 |
|------|-----|------|
| 50 | `#FAFAFB` | 页面背景、hover 行背景 |
| 100 | `#F4F3F6` | 侧边栏背景、用户气泡背景、Ghost 按钮 hover |
| 200 | `#EAE8EE` | 默认边框、分割线 |
| 300 | `#D6D3DD` | 强边框、Outline 按钮边框、disabled 文本 |
| 400 | `#B2AEC0` | placeholder 文本、hover 边框 |
| 500 | `#8D89A0` | 三级文本 |
| 600 | `#6B6783` | 二级文本 |
| 700 | `#4E4A65` | 一级图标、标题色 |
| 800 | `#34314A` | 代码块头部背景 |
| 900 | `#1E1C30` | 正文主色、代码块背景 |
| 950 | `#12111F` | 最深背景 |

---

## 4. Semantic Tokens 语义化色彩

### 4.1 Surface 表面

| Token | Hex | 用途 |
|-------|-----|------|
| `surface/page` | `#FAFAFB` | 页面底色 |
| `surface/card` | `#FFFFFF` | 卡片背景 |
| `surface/sidebar` | `#F4F3F6` | 侧边栏背景 |
| `surface/hover` | `#F4F3F6` | 悬浮态背景 |
| `surface/active` | `#EAE8EE` | 激活态背景 |
| `surface/selected` | `#F5EEFF` | 选中态背景 |
| `surface/highlight` | `#E8D9FF` | 高亮背景 |
| `surface/ai-bubble` | `#F5EEFF` | AI 对话气泡 |
| `surface/user-bubble` | `#F4F3F6` | 用户对话气泡 |
| `surface/code-block` | `#1E1C30` | 代码块背景 |
| `surface/success` | `#EEFBF5` | 成功状态背景 |
| `surface/warning` | `#FFFBF0` | 警告状态背景 |
| `surface/error` | `#FFF0F2` | 错误状态背景 |
| `surface/info` | `#F5EEFF` | 信息提示背景 |

### 4.2 Text 文本

| Token | Hex | 用途 |
|-------|-----|------|
| `text/primary` | `#1E1C30` | 正文主色 |
| `text/secondary` | `#6B6783` | 次要文本 |
| `text/tertiary` | `#8D89A0` | 辅助文本 |
| `text/placeholder` | `#B2AEC0` | 占位符 |
| `text/disabled` | `#D6D3DD` | 禁用态 |
| `text/brand` | `#A468FF` | 品牌色文本 |
| `text/link` | `#8B4EE8` | 链接 |
| `text/success` | `#22805E` | 成功文本 |
| `text/warning` | `#A67E22` | 警告文本 |
| `text/error` | `#E8566A` | 错误文本 |

### 4.3 Border 边框

| Token | Hex | 用途 |
|-------|-----|------|
| `border/default` | `#EAE8EE` | 默认边框 |
| `border/strong` | `#D6D3DD` | 加重边框 |
| `border/hover` | `#B2AEC0` | 悬浮边框 |
| `border/focus` | `#A468FF` | 聚焦边框 |
| `border/error` | `#FE7485` | 错误边框 |
| `border/success` | `#3DB88C` | 成功边框 |

### 4.4 Icon 图标

| Token | Hex |
|-------|-----|
| `icon/primary` | `#4E4A65` |
| `icon/secondary` | `#8D89A0` |
| `icon/brand` | `#A468FF` |
| `icon/success` | `#3DB88C` |
| `icon/warning` | `#E8B84A` |
| `icon/error` | `#FE7485` |

---

## 5. Typography 排版

**字体栈**: `Inter, -apple-system, 'PingFang SC', 'Noto Sans SC', sans-serif`
**等宽字体**: `'JetBrains Mono', monospace`
**行高**: `1.6`

### 标题

| Token | 字号 | 字重 | 示例场景 |
|-------|------|------|----------|
| `heading-4xl` | 36px | Bold (700) | 页面大标题 |
| `heading-3xl` | 30px | Bold (700) | 次级页面标题 |
| `heading-2xl` | 24px | SemiBold (600) | 区块标题 |
| `heading-xl` | 20px | SemiBold (600) | 模块标题 |
| `heading-lg` | 18px | SemiBold (600) | Section 标题 |
| `heading-md` | 16px | SemiBold (600) | 卡片标题 |

### 正文

| Token | 字号 | 字重 | 示例场景 |
|-------|------|------|----------|
| `body-lg` | 15px | Regular (400) | 大段正文、AI 输出内容 |
| `body-md` | 14px | Regular (400) | 默认正文 |
| `body-sm` | 13px | Regular (400) | 次要文字、表格内容、描述信息 |
| `body-xs` | 11px | Regular (400) | 辅助标注、时间戳 |

### 标签

| Token | 字号 | 字重 | 示例场景 |
|-------|------|------|----------|
| `label-lg` | 14px | Medium (500) | 按钮文字 |
| `label-md` | 13px | Medium (500) | Tab 标签 |
| `label-sm` | 11px | Medium (500) | Badge、Tag 标记 |

---

## 6. Spacing 间距 (4px Grid)

| Token | 值 |
|-------|----|
| `space-0` | 0px |
| `space-1` | 4px |
| `space-2` | 8px |
| `space-3` | 12px |
| `space-4` | 16px |
| `space-5` | 20px |
| `space-6` | 24px |
| `space-8` | 32px |
| `space-10` | 40px |
| `space-12` | 48px |
| `space-16` | 64px |
| `space-20` | 80px |

所有间距基于 **4px 基础网格**，使用倍数递增确保视觉节奏一致。

---

## 7. Border Radius 圆角

| Token | 值 | 用途 |
|-------|-----|------|
| `none` | 0px | 无圆角 |
| `xs` | 4px | inline code |
| `sm` | 8px | 输入框、小色块、侧边栏项 |
| `md` | 12px | 按钮 (M/L)、色块 |
| `lg` | 16px | 卡片、Toast、按钮 (XL)、代码块 |
| `xl` | 20px | AI 气泡主圆角 |
| `2xl` | 24px | — |
| `3xl` | 32px | Prompt Bar |
| `full` | 9999px | Pill 按钮、Pill Tag、圆形按钮 |

---

## 8. Shadows 阴影

所有阴影采用紫调（基于 `rgba(164,104,255, α)`），与品牌色统一。

| Token | CSS 值 | 用途 |
|-------|--------|------|
| `shadow-xs` | `0 1px 2px rgba(164,104,255,0.04)` | 微弱层次 |
| `shadow-sm` | `0 1px 3px rgba(164,104,255,0.06), 0 1px 2px rgba(0,0,0,0.04)` | 卡片默认 |
| `shadow-md` | `0 4px 8px rgba(164,104,255,0.08), 0 2px 4px rgba(0,0,0,0.04)` | 卡片 hover |
| `shadow-lg` | `0 8px 24px rgba(164,104,255,0.10), 0 4px 8px rgba(0,0,0,0.04)` | Toast、弹层 |
| `shadow-xl` | `0 16px 48px rgba(164,104,255,0.12), 0 8px 16px rgba(0,0,0,0.06)` | 模态框 |
| `primary-glow` | `0 0 0 3px rgba(164,104,255,0.15), 0 0 16px 2px rgba(164,104,255,0.20)` | Focus 光晕、Prompt Bar 聚焦 |

---

## 9. Components 组件规范

### 9.1 Button 按钮

**尺寸**

| Size | 高度 | 内边距 | 字号 | 圆角 |
|------|------|--------|------|------|
| SM | 28px | 0 12px | 13px | 8px |
| MD | 36px | 0 16px | 14px | 12px |
| LG | 44px | 0 24px | 14px | 12px |
| XL | 52px | 0 32px | 15px | 16px |

**变体**

| Variant | 背景 | 文本色 | Hover 效果 |
|---------|------|--------|------------|
| Primary | `#A468FF` | `#FFFFFF` | bg → `#8B4EE8`，紫调阴影 |
| Secondary | `#F5EEFF` | `#8B4EE8` | bg → `#E8D9FF` |
| Outline | transparent | `#4E4A65` | border 加深，bg → `#FAFAFB` |
| Ghost | transparent | `#4E4A65` | bg → `#F4F3F6` |
| Danger | `#FE7485` | `#FFFFFF` | bg → `#E8566A` |
| Pill | 同上各变体 | 同上 | `border-radius: 9999px` |

### 9.2 Input 输入框

| 属性 | 值 |
|------|----|
| 高度 | 36px |
| 内边距 | 0 12px |
| 字号 | 14px |
| 圆角 | 8px |
| 边框 | 1.5px solid `#D6D3DD` |
| Focus 边框 | `#A468FF` |
| Focus 阴影 | `0 0 0 3px rgba(164,104,255,0.15)` |
| Error 边框 | `#FE7485` |
| Error 阴影 | `0 0 0 3px rgba(254,116,133,0.15)` |
| Placeholder 颜色 | `#B2AEC0` |

### 9.3 Tag 标签

| 属性 | 值 |
|------|----|
| 内边距 | 4px 8px |
| 字号 | 11px |
| 字重 | Medium (500) |
| 圆角 | 8px（默认）/ 9999px（Pill） |

**变体**

| Variant | 背景 | 文本色 |
|---------|------|--------|
| Default | `#F4F3F6` | `#4E4A65` |
| Primary | `#F5EEFF` | `#7238CC` |
| Success | `#EEFBF5` | `#186548` |
| Warning | `#FFFBF0` | `#A67E22` |
| Error | `#FFF0F2` | `#A62C42` |

### 9.4 Card 卡片

| 属性 | 值 |
|------|----|
| 背景 | `#FFFFFF` |
| 内边距 | 20px |
| 圆角 | 16px |
| 边框 | 1px solid `#EAE8EE` |
| 默认阴影 | `shadow-sm` |
| Hover 阴影 | `shadow-md` |
| Hover 位移 | `translateY(-1px)` |

### 9.5 Toast 提示

| 属性 | 值 |
|------|----|
| 背景 | `#FFFFFF` |
| 内边距 | 16px 20px |
| 圆角 | 16px |
| 阴影 | `shadow-lg` |
| 图标尺寸 | 24px 圆形背景 |
| Success 图标 | bg `#EEFBF5`, color `#22805E` |
| Error 图标 | bg `#FFF0F2`, color `#E8566A` |

### 9.6 Chat Bubbles 对话气泡

| 类型 | 背景 | 圆角 | 对齐 |
|------|------|------|------|
| AI 气泡 | `#F5EEFF` | `20px 20px 20px 4px` | 左对齐 |
| 用户气泡 | `#F4F3F6` | `20px 20px 4px 20px` | 右对齐 |

- 最大宽度: 80%
- 内边距: 12px 16px
- 字号: 14px
- 行高: 1.6
- 气泡间距: 8px（同一方）/ 12px（切换方向）

### 9.7 Prompt Bar 输入栏

| 属性 | 值 |
|------|----|
| 圆角 | 32px (胶囊型) |
| 边框 | 1.5px solid `#EAE8EE` |
| 内边距 | 8px 8px 8px 20px |
| 背景 | `#FFFFFF` |
| 阴影 | `0 4px 8px rgba(164,104,255,0.08)` |
| Focus 边框 | `#A468FF` |
| Focus 阴影 | `primary-glow` + `shadow-md` |
| 发送按钮 | 36px 圆形，bg `#A468FF` |

### 9.8 Sidebar 侧边栏

| 属性 | 值 |
|------|----|
| 宽度 | 240px |
| 项高度 | auto (padding 8px 12px) |
| 圆角 | 8px |
| 字号 | 14px |
| 默认文本色 | `#4E4A65` |
| Hover 背景 | `#EAE8EE` |
| Active 背景 | `#F5EEFF` |
| Active 文本色 | `#8B4EE8` |
| Active 字重 | Medium (500) |

### 9.9 Table 表格

| 属性 | 值 |
|------|----|
| 表头背景 | `#FAFAFB` |
| 表头文本 | 13px, Medium, `#6B6783` |
| 单元格 | 14px, padding 12px 16px |
| 行分割线 | 1px solid `#EAE8EE` |
| Hover 行背景 | `#FAFAFB` |

### 9.10 Tooltip 提示框

| 属性 | 值 |
|------|----|
| 背景 | `#34314A` |
| 文本色 | `#FFFFFF` |
| 内边距 | 6px 10px |
| 圆角 | 12px |
| 字号 | 13px |

### 9.11 Code 代码

**Inline Code**

| 属性 | 值 |
|------|----|
| 背景 | `#F5EEFF` |
| 文本色 | `#7238CC` |
| 内边距 | 2px 6px |
| 圆角 | 4px |
| 字号 | 13px |
| 字体 | JetBrains Mono |

**Code Block**

| 属性 | 值 |
|------|----|
| 背景 | `#1E1C30` |
| 文本色 | `#EAE8EE` |
| 内边距 | 16px |
| 圆角 | 8px |
| 字号 | 13px |
| 行高 | 1.7 |
| Header 背景 | `#34314A` |
| Header 文本色 | `#B2AEC0` |

**语法高亮配色**

| 元素 | 颜色 |
|------|------|
| 关键字 (const, await) | `#BF9AFF` |
| 字符串 | `#FE7485` |
| 属性名 | `#72DEB0` |
| 函数名 | `#FFD269` |
| 数字 | `#FFD269` |

---

## 10. CSS Variables 速查

```css
:root {
  /* Primary */
  --primary-50: #F5EEFF;  --primary-100: #E8D9FF;
  --primary-200: #D4BBFF;  --primary-300: #BF9AFF;
  --primary-400: #B27EFF;  --primary-500: #A468FF;
  --primary-600: #8B4EE8;  --primary-700: #7238CC;
  --primary-800: #5A28A8;  --primary-900: #431C80;

  /* Gray (冷紫灰) */
  --gray-50: #FAFAFB;   --gray-100: #F4F3F6;
  --gray-200: #EAE8EE;  --gray-300: #D6D3DD;
  --gray-400: #B2AEC0;  --gray-500: #8D89A0;
  --gray-600: #6B6783;  --gray-700: #4E4A65;
  --gray-800: #34314A;  --gray-900: #1E1C30;
  --gray-950: #12111F;
}
```

---

## 11. 设计原则总结

| 原则 | 说明 |
|------|------|
| **紫为核心** | 灵动紫 `#A468FF` 贯穿品牌色、焦点态、AI 气泡、阴影色调 |
| **大圆角体系** | 最小 4px，卡片/气泡 16-20px，Prompt Bar 32px，Pill 9999px |
| **冷紫灰中性** | 灰色带紫调，与品牌色自然融合，避免纯灰的冷硬感 |
| **4px 网格** | 所有间距、尺寸对齐 4px 基准 |
| **紫调阴影** | 阴影使用 `rgba(164,104,255, α)` 而非纯黑，强化品牌感 |
| **对比层次** | 通过 Surface/Text/Border/Icon 四层语义色确保信息层级清晰 |
