# aiimagemaker
AiImageMaker is an online AI image generator and editor that turns a single photo into countless new creations

一个基于纯HTML和JavaScript的AI图片生成器和编辑器网站界面。

## 在线体验

🚀 **体验地址：** [https://aiimagemaker.ai/](https://aiimagemaker.ai/)

## 功能特点

- 拖拽上传图片
- 支持JPG、PNG、WEBP格式（最大20MB）
- 实时图片预览
- 响应式设计
- 深色/浅色主题切换
- 现代化渐变UI设计

## 本地预览

直接在浏览器中打开 `index.html` 文件即可预览。

## 部署到 Vercel

### 方法一：通过 Vercel CLI 部署

1. **安装 Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **登录 Vercel**
   ```bash
   vercel login
   ```

3. **部署项目**

   在项目根目录下运行：
   ```bash
   vercel
   ```

   首次部署时会询问几个问题：
   - Set up and deploy: 选择 `Y`
   - Which scope: 选择你的账号
   - Link to existing project: 选择 `N`
   - What's your project's name: 输入项目名称（如：ai-image-generator）
   - In which directory is your code located: 按回车（使用当前目录）
   - Want to override the settings: 选择 `N`

4. **生产环境部署**

   部署到生产环境：
   ```bash
   vercel --prod
   ```

### 方法二：通过 GitHub + Vercel 部署（推荐）

1. **将代码推送到 GitHub**

   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/你的用户名/你的仓库名.git
   git push -u origin main
   ```

2. **连接 Vercel**

   - 访问 [Vercel](https://vercel.com)
   - 使用 GitHub 账号登录
   - 点击 "New Project"
   - 从 GitHub 导入你的仓库
   - 点击 "Import"

3. **配置项目**

   Vercel 会自动检测这是一个静态网站项目，使用默认配置即可：
   - Framework Preset: `Other`
   - Root Directory: `./`
   - Build Command: 留空（纯静态HTML无需构建）
   - Output Directory: `./`
   - Install Command: 留空

4. **部署**

   点击 "Deploy" 按钮，Vercel 会自动部署你的网站。

5. **自动部署**

   之后每次推送代码到 GitHub，Vercel 会自动重新部署。

### 方法三：通过 Vercel 网站直接上传

1. 访问 [Vercel](https://vercel.com) 并登录
2. 点击 "Add New..." → "Project"
3. 选择 "Import Third-Party Git Repository" 或者直接拖拽文件夹上传
4. 点击 "Deploy"

## 项目结构

```
.
├── index.html          # 主页面文件（包含所有HTML、CSS和JavaScript）
└── README.md           # 项目说明文档
```

## 自定义配置

### 修改网站标题和描述

在 `index.html` 中修改：
```html
<title>AI Image Generator & Editor</title>
```

### 修改主题颜色

在 `<style>` 标签中修改颜色变量：
```css
/* 主要渐变色 */
background: linear-gradient(135deg, #f97316 0%, #ea580c 100%);
```

### 修改文件上传限制

在 JavaScript 部分修改：
```javascript
// 修改文件大小限制（当前为20MB）
if (file.size > 20 * 1024 * 1024) {
    alert('File size should not exceed 20MB');
    return;
}
```

## 环境变量（可选）

如果需要添加环境变量，在 Vercel 项目设置中：

1. 进入项目的 "Settings"
2. 点击 "Environment Variables"
3. 添加需要的环境变量

## 自定义域名

1. 在 Vercel 项目中点击 "Settings"
2. 选择 "Domains"
3. 添加你的自定义域名
4. 按照提示配置 DNS 记录

## 技术栈

- HTML5
- CSS3（Flexbox, Grid）
- 原生 JavaScript（ES6+）
- 无框架依赖

## 浏览器支持

- Chrome（推荐）
- Firefox
- Safari
- Edge

## 许可证

MIT License

## 联系方式

如有问题或建议，欢迎提交 Issue。
