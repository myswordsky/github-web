# github-web

部署在 GitHub Pages 上的简单静态页面，内置浏览器端图片文字识别（OCR）。

- 在线访问：https://myswordsky.github.io/github-web/
- 仓库地址：https://github.com/myswordsky/github-web

## 功能

- 单文件 `index.html`（内联 CSS / JS），无构建步骤
- 深浅色主题切换、实时时钟、响应式布局
- **图片文字识别**：点击上传 / 拖拽 / `Ctrl + V` 粘贴截图，支持中英混合、中文、英文；基于 [Tesseract.js](https://github.com/naptha/tesseract.js) 在浏览器本地完成，图片不会上传到服务器
  - 加载加速：识别引擎（tesseract.js / core）优先从 npmmirror 国内镜像加载，语言包从 npmmirror 的 npm 包流式提取后写入浏览器 IndexedDB 缓存；全部失败时回退到同站点 `assets/ocr/`；打开页面后在后台预热
  - 识别结果可一键「存为笔记」
- **我的笔记**：位于 OCR 下方，支持新建 / 编辑（自动保存）/ 搜索 / 复制 / 删除多条笔记；数据保存在当前浏览器 `localStorage`（key `gh-web-notes-v1`），不上传服务器；支持导出 / 导入 JSON 备份（按 id 合并，保留较新版本）
  - **发布到 GitHub**：填写 GitHub Token（仅存本浏览器 `localStorage`，key `gh-web-notes-gh-v1`）后点「发布笔记到 GitHub」，把当前本地笔记整体写入仓库根目录 `notes.json`（通过 GitHub Contents API）
  - **公开笔记**：所有人打开页面都能看到 `notes.json` 里的内容（只读）；读取顺序为 GitHub API → jsDelivr → raw.githubusercontent，带缓存破坏参数和「刷新」按钮

## 目录结构

```
github-web/
├── index.html                   # 单文件页面（内联 CSS / JS）
├── assets/ocr/                  # 自托管的 OCR 引擎与语言包（Tesseract.js 6.0.1 / core 6.1.2 / tessdata_fast）
│   ├── tesseract.min.js
│   ├── worker.min.js
│   ├── core/                    # tesseract-core-simd-lstm.wasm.js、tesseract-core-lstm.wasm.js
│   └── lang/                    # chi_sim.traineddata.gz、eng.traineddata.gz
├── README.md
└── .gitignore                   # 忽略本地密钥文件 key.txt
```

## 本地预览

直接用浏览器打开 `index.html` 即可（`file://` 打开时 OCR 会自动回退到公共 CDN 加载引擎）。

## 更新部署

修改 `index.html` 后推送到 `main` 分支，GitHub Pages 会自动重新发布。