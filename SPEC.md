# MeetingPilot - 视频会议助手

## 1. Concept & Vision

MeetingPilot 是一款聚焦"会前准备"与"会后跟进"的轻量级 AI 会议助手。它不是另一个视频会议软件，而是现有会议的"智能外挂"——帮助用户在会前快速聚合分散的背景资料、生成清晰议程；会后自动提炼关键结论、转化为可追踪的待办事项。整体风格追求"专业但不冰冷，高效但不压迫"，让用户感受到 AI 是真正的会议搭档，而非工具。

## 2. Design Language

### 2.1 Aesthetic Direction
采用 "Soft Enterprise" 风格——融合企业级应用的专业可信与现代 UI 的轻盈友好。视觉上参考 Linear、Notion 的克制美学，但加入更多"呼吸感"，避免传统办公软件的沉闷感。

### 2.2 Color Palette
- **Primary**: `#6366F1` (Indigo-500) - 主操作、强调
- **Primary Light**: `#818CF8` (Indigo-400) - hover 状态
- **Secondary**: `#F59E0B` (Amber-500) - 重要提示、待办
- **Success**: `#10B981` (Emerald-500) - 完成状态
- **Danger**: `#EF4444` (Red-500) - 紧急、删除
- **Background**: `#FAFAFA` (Gray-50) - 页面背景
- **Surface**: `#FFFFFF` - 卡片背景
- **Border**: `#E5E7EB` (Gray-200) - 边框
- **Text Primary**: `#1F2937` (Gray-800)
- **Text Secondary**: `#6B7280` (Gray-500)
- **Text Muted**: `#9CA3AF` (Gray-400)

### 2.3 Typography
- **Headings**: Inter (Google Fonts), weight 600-700
- **Body**: Inter, weight 400-500
- **Monospace** (代码/时间戳): JetBrains Mono
- **Fallbacks**: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif

### 2.4 Spatial System
- Base unit: 4px
- Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64px
- Border radius: 8px (cards), 6px (buttons), 4px (inputs)
- Max content width: 1200px
- Card shadow: `0 1px 3px rgba(0,0,0,0.08), 0 1px 2px rgba(0,0,0,0.06)`

### 2.5 Motion Philosophy
- **Duration**: 150ms (micro), 250ms (standard), 400ms (emphasis)
- **Easing**: `cubic-bezier(0.4, 0, 0.2, 1)` (ease-out)
- **Principles**:
  - 状态变化使用 150ms 过渡（如 hover）
  - 内容展开/收起使用 250ms
  - 页面级过渡使用 400ms，配合轻微 scale 变化
- **AI 生成动画**: 使用打字机效果 + 脉冲光点动画，体现"正在思考"

### 2.6 Visual Assets
- **Icons**: Lucide Icons (via CDN) - 线性风格，stroke-width: 1.5
- **Decorative**: 渐变背景块、几何形状的微妙点缀
- **Empty States**: 自定义 SVG 插画，风格简约

## 3. Layout & Structure

### 3.1 Page Architecture
采用单页应用的两大核心模块切换模式：

```
┌─────────────────────────────────────────┐
│  Header (固定)                           │
│  Logo + Module Tabs + Settings          │
├─────────────────────────────────────────┤
│                                         │
│  Main Content Area                      │
│  (根据选中模块动态切换)                  │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │                                 │    │
│  │  模块内容                        │    │
│  │                                 │    │
│  └─────────────────────────────────┘    │
│                                         │
└─────────────────────────────────────────┘
```

### 3.2 Module Tabs
1. **会前准备** (Pre-meeting) - 上传资料、生成议程
2. **会后跟进** (Post-meeting) - 上传录音/纪要、生成待办

### 3.3 Responsive Strategy
- Desktop (≥1024px): 完整布局
- Tablet (768-1023px): 紧凑布局，padding 减小
- Mobile (≤767px): 单列布局，tab 改为下拉选择

## 4. Features & Interactions

### 4.1 会前准备模块 (PreMeeting)

#### 4.1.1 会议基本信息输入
- 会议标题（必填）
- 会议时间（可选）
- 参会人员名单（可选，逗号分隔）
- 会议目标/主题（textarea）

#### 4.1.2 资料上传区
- **支持类型**: 图片 (PNG, JPG, WEBP)、PDF、TXT、Markdown
- **上传方式**:
  - 拖拽上传（主推）
  - 点击选择文件
  - 粘贴图片（Ctrl/Cmd+V）
- **交互细节**:
  - 拖拽进入时，边框变为主色虚线，背景微微变紫
  - 上传中显示进度环
  - 上传完成后显示缩略图/文件名，右上角可删除
  - 支持批量上传，单次最多 10 个文件
  - 文件大小限制: 单文件 ≤ 20MB

#### 4.1.3 AI 整理区
- **"生成议程" 按钮**:
  - 默认状态: Primary 色
  - Hover: 轻微上浮 + 阴影增强
  - Loading: 文字变为"AI 整理中..." + 旋转图标
  - 显示打字机效果的生成过程
- **生成结果展示**:
  - 结构化议程卡片，每项包含: 序号、议题、建议时长、关键讨论点
  - 支持一键复制全部内容
  - 支持编辑修改

#### 4.1.4 背景资料摘要
- AI 自动从上传的文件中提取关键信息
- 显示为可编辑的要点列表
- 帮助参会者快速对齐上下文

### 4.2 会后跟进模块 (PostMeeting)

#### 4.2.1 会议信息输入
- 会议标题（必填）
- 会议日期（必填）
- 参会人员（可选）

#### 4.2.2 内容输入方式
**Tab A: 上传文件**
- 支持: 录音文件 (MP3, WAV, M4A)、会议纪要文档 (TXT, MD, PDF)
- 同样支持拖拽 + 点击上传
- 上传后自动开始 AI 处理

**Tab B: 直接粘贴文本**
- 大面积 textarea
- 占位符提示: "粘贴会议转录文本或原始纪要..."
- 支持粘贴多段不连续的文本

#### 4.2.3 AI 处理流程
1. **上传/粘贴完成** → 显示"正在分析内容..."动画
2. **分析完成** → 展示三个输出卡片

#### 4.2.4 输出卡片

**卡片 1: 会议纪要 (Meeting Summary)**
- 生成结构化纪要:
  - 会议基本信息
  - 讨论要点（分类）
  - 决策记录
  - 遗留问题
- 支持一键复制
- 支持在线编辑修改

**卡片 2: 待办清单 (Action Items)**
- 每条待办显示:
  - 任务描述
  - 负责人（若能识别）
  - 建议截止时间（默认一周后）
  - 优先级标签 (高/中/低)
- **交互**:
  - 点击待办可标记为"已完成"
  - 完成后显示删除线 + 绿色勾号
  - 可手动添加新待办
  - 可删除待办

**卡片 3: 关键时间点 (Key Timestamps)**
- 若上传的是录音/视频，自动识别关键时间点
- 格式: `[MM:SS] 议题/决策描述`
- 点击可复制时间点信息

#### 4.2.5 导出功能
- **"导出全部" 按钮**:
  - 生成 Markdown 格式的完整会议文档
  - 自动下载文件

### 4.3 全局交互

#### 4.3.1 空状态
- 首次进入各模块时显示引导空状态
- 使用简短的说明文案 + 示意图

#### 4.3.2 错误处理
- 文件类型不支持: Toast 提示"仅支持 JPG/PNG/PDF 等格式"
- 文件过大: Toast 提示"文件超过 20MB 限制"
- AI 处理失败: 显示重试按钮 + 错误详情

#### 4.3.3 Toast 通知
- 位置: 页面右下角
- 自动消失: 3 秒
- 类型: success (绿), error (红), info (蓝)

## 5. Component Inventory

### 5.1 Header
- **外观**: 白色背景，底部 1px 边框
- **内容**: Logo (左侧) + Module Tabs (居中) + 设置图标 (右侧)
- **状态**: 固定在顶部，z-index: 100

### 5.2 Module Tab
- **默认**: 灰色文字，无背景
- **Hover**: 文字变深
- **Active**: Primary 色文字，底部 2px Primary 色指示条

### 5.3 File Upload Zone
- **默认**: 虚线边框，灰色背景
- **Hover/Dragover**: 边框变实线主色，背景微微变紫
- **上传中**: 显示进度条
- **已完成**: 显示文件列表

### 5.4 Primary Button
- **默认**: Primary 背景，白色文字，圆角 6px
- **Hover**: Primary Light 背景，轻微上浮
- **Active/Pressed**: Primary 深色背景
- **Disabled**: 50% 透明度，cursor: not-allowed
- **Loading**: 背景不变，显示旋转图标

### 5.5 Card
- **外观**: 白色背景，圆角 8px，轻微阴影
- **Header**: 可选，带底部边框
- **Content**: 内边距 24px

### 5.6 Input / Textarea
- **默认**: 白色背景，灰色边框，圆角 6px
- **Focus**: Primary 色边框，浅紫阴影
- **Error**: Red 色边框

### 5.7 Todo Item
- **默认**: 左侧彩色优先级条，内容 + 操作按钮
- **Completed**: 文字带删除线，变灰，右上角显示绿勾
- **Hover**: 背景微微变深

### 5.8 AI Thinking Animation
- 三个脉冲圆点，依次闪烁
- 配合打字机文字效果
- 颜色: Primary 渐变

### 5.9 Toast
- **Success**: 绿色左边框，白色背景
- **Error**: 红色左边框
- **Info**: 蓝色左边框

## 6. Technical Approach

### 6.1 Technology Stack
- **Framework**: Vanilla JavaScript (ES6+) + HTML5 + CSS3
- **无框架依赖**: 不使用 React/Vue，保持轻量
- **AI 模拟**: 使用 JavaScript 模拟 AI 生成效果（实际项目中可对接 API）

### 6.2 Architecture
```
/meeting
├── index.html          # 主页面
├── SPEC.md             # 本文档
└── assets/             # 静态资源 (可选)
```

### 6.3 Data Flow
1. 用户输入/上传 → 存储到 JavaScript 状态对象
2. 点击"生成" → 触发模拟 AI 处理函数
3. AI 处理完成 → 更新状态，触发 UI 重新渲染
4. 所有状态变更通过简单的状态管理 + 渲染函数处理

### 6.4 AI Simulation
由于是前端原型，AI 功能使用预设的模板 + 随机延迟模拟：
- 处理时间: 1.5-3 秒（模拟真实 AI 思考）
- 生成内容: 基于输入关键词生成相关但不固定的模板内容
- 实际项目中可通过调用 OpenAI API / Claude API 实现

### 6.5 Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 7. Deployment

### 7.1 GitHub Pages 部署步骤

1. **创建 GitHub 仓库**
   - 访问 [GitHub](https://github.com) 并登录
   - 点击右上角 **+** → **New repository**
   - Repository name 填入 `meeting-pilot`
   - 选择 **Public**（GitHub Pages 必须 Public）
   - 点击 **Create repository**

2. **推送代码**
   在项目目录执行以下命令（将 `YOUR_USERNAME` 替换为你的 GitHub 用户名）：

   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/meeting-pilot.git
   git branch -M main
   git push -u origin main
   ```

3. **启用 GitHub Pages**
   - 在 GitHub 仓库页面，点击 **Settings** → **Pages**
   - Source 选择 **Deploy from a branch**
   - Branch 选择 **main**，文件夹选择 **/ (root)**
   - 点击 **Save**

4. **等待部署**
   - 等待 1-2 分钟，GitHub 会自动部署
   - 访问 `https://YOUR_USERNAME.github.io/meeting-pilot/`

### 7.2 注意事项
- 首次部署可能需要 2-5 分钟
- 后续每次 push 到 main 分支会自动部署
- 如需自定义域名，可在 Settings → Pages → Custom domain 中配置
