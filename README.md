# github-web

部署在 GitHub Pages 上的简单静态页面，内置浏览器端图片文字识别（OCR）。

- 在线访问：https://myswordsky.github.io/github-web/
- 仓库地址：https://github.com/myswordsky/github-web

## 功能

- 单文件 `index.html`（内联 CSS / JS），无构建步骤
- 深浅色主题切换、实时时钟、响应式布局
- **图片文字识别**：点击上传 / 拖拽 / `Ctrl + V` 粘贴截图，支持中英混合、中文、英文；基于 [Tesseract.js](https://github.com/naptha/tesseract.js) 在浏览器本地完成，图片不会上传到服务器

## 目录结构

```
github-web/
├── index.html   # 单文件页面（内联 CSS / JS）
├── README.md
└── .gitignore   # 忽略本地密钥文件 key.txt
```

## 本地预览

直接用浏览器打开 `index.html` 即可。

## 更新部署

修改 `index.html` 后推送到 `main` 分支，GitHub Pages 会自动重新发布。