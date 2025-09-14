# 度克设计 - 室内设计网站

这是一个使用React、TypeScript和Tailwind CSS构建的室内设计公司网站。

## 本地运行指南

### 前提条件
- Node.js (v14.0.0 或更高版本)
- pnpm (v6.0.0 或更高版本)

### 安装步骤

1. 克隆或下载项目代码到本地
2. 打开终端，进入项目根目录
3. 安装依赖：
   ```bash
   pnpm install
   ```

4. 启动本地开发服务器：
   ```bash
   pnpm dev
   ```

5. 在浏览器中访问 http://localhost:3000 查看网站

## 构建生产版本

1. 在项目根目录执行构建命令：
   ```bash
   pnpm build
   ```

2. 构建完成后，会在项目根目录生成 `dist` 文件夹，包含所有静态资源

## 部署选项

您可以将 `dist` 文件夹中的内容部署到任何静态网站托管服务，例如：
- Netlify
- Vercel
- GitHub Pages
- AWS S3
- 传统的Web服务器（如Nginx、Apache）

## 项目结构

- `src/components` - React组件
- `src/pages` - 页面组件
- `src/data` - 模拟数据
- `src/hooks` - 自定义React钩子
- `src/lib` - 工具函数