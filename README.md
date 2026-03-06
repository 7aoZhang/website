# 7AO ZHANG - Splatoon 风格个人主页

一个基于 **Vue 3 + Vite** 的个人主页项目，整体视觉参考 Splatoon（斯普拉遁）官网的街头涂鸦与泼墨风格，强调高饱和霓虹配色、游戏化 UI、动态过渡与不规则布局。

## 在线效果

- 本地开发预览：`http://localhost:5173/`（若端口占用会自动递增）

## 设计关键词

- 街头涂鸦（Graffiti / Street Art）
- 墨水泼溅（Ink Splash / Paint Splatter）
- 高对比霓虹配色（Neon Palette）
- 游戏任务卡 UI（Game Mission Card）
- 年轻、动感、潮流、略带叛逆

## 页面模块

- **Hero 首屏**：玩家卡片、个人主标题、副标题、CTA 按钮、贴纸元素
- **关于我**：故事介绍 + 倾斜信息卡 + 标签墙
- **项目展示**：任务卡风格项目卡片，含截图区、介绍、跳转链接
- **技能面板**：游戏化进度条展示技能项
- **联系方式**：贴纸/按钮风格入口（GitHub、Email、Social）
- **加载动效**：Ink Splash 过渡加载动画

## 技术栈

- Vue 3（`<script setup>`）
- Vite 7
- 原生 CSS（响应式 + 动画 + 不规则视觉）

## 快速开始

```bash
npm install
npm run dev
```

## 可用脚本

```bash
# 启动开发环境
npm run dev

# 构建生产包
npm run build

# 本地预览生产构建
npm run preview
```

## 项目结构

```text
website/
├─ public/
├─ src/
│  ├─ App.vue        # 主页结构、数据与组件样式
│  ├─ main.js        # 入口文件
│  └─ style.css      # 全局样式与背景基调
├─ index.html
├─ package.json
└─ vite.config.js
```

## 自定义指南

### 1) 修改个人信息

编辑 `src/App.vue`：

- Hero 名字和副标题：`<h1>` 区域
- 个人简介文案：`hero-desc`
- 联系方式：`contacts` 数组

### 2) 修改项目内容

编辑 `src/App.vue` 中的 `projects` 数组：

- `name`：项目名称
- `intro`：项目简介
- `link`：项目链接
- `gradient`：项目截图区渐变背景

### 3) 修改技能项

编辑 `src/App.vue` 中的 `skills` 数组：

- `name`：技能名称
- `value`：技能值（进度条百分比）
- `color`：进度条颜色

### 4) 调整视觉主题

- 全局背景：`src/style.css`
- 页面主要视觉与动效：`src/App.vue` 内 `<style scoped>`

## 响应式说明

- 桌面端：不规则双列/三列布局，卡片轻微倾斜，强调游戏感
- 平板/移动端：自动切换为单列布局并降低倾斜，提升可读性与点击可用性

## 构建与部署

```bash
npm run build
```

构建产物位于 `dist/`，可部署到：

- GitHub Pages
- Vercel
- Netlify
- 任意静态资源服务器

## 许可证

本项目用于个人展示与学习实践，可根据你的需要继续扩展与二次开发。
