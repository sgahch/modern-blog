# 现代化个人博客

这是一个使用 Next.js、React、TailwindCSS 和 Framer Motion 构建的现代化个人博客。

## 特性

- 🎨 现代化设计与动画效果
- 📱 完全响应式布局
- ✨ 动态粒子背景
- 🎭 3D 头像展示
- 🔍 智能搜索和过滤
- 💬 评论系统
- 📧 联系表单

## 技术栈

- **框架**: Next.js 14
- **样式**: TailwindCSS
- **动画**: Framer Motion
- **3D**: React Three Fiber
- **UI组件**: Radix UI
- **图标**: Lucide React

## 本地开发

1. 克隆仓库
\`\`\`bash
git clone https://github.com/sgahch/modern-blog.git
cd modern-blog
\`\`\`

2. 安装依赖
\`\`\`bash
npm install
\`\`\`

3. 启动开发服务器
\`\`\`bash
npm run dev
\`\`\`

4. 打开浏览器访问 [http://localhost:3000](http://localhost:3000)

## 部署

本项目配置了 GitHub Actions 自动部署到 GitHub Pages。

### 手动部署

1. 构建项目
\`\`\`bash
npm run build
\`\`\`

2. 部署到 GitHub Pages
推送代码到 main 分支，GitHub Actions 会自动构建和部署。

## 自定义

### 修改个人信息

编辑以下文件来自定义您的个人信息：

- \`app/about/page.tsx\` - 关于页面
- \`app/contact/page.tsx\` - 联系信息
- \`components/navigation.tsx\` - 导航栏

### 添加文章

在相应的页面文件中添加您的文章数据，或者连接到您的 CMS 系统。

## 许可证

MIT License
\`\`\`

## 贡献

欢迎提交 Issue 和 Pull Request！

## 联系

如有问题，请通过以下方式联系：

- 邮箱: your-email@example.com
- GitHub: [@sgahch](https://github.com/sgahch)
