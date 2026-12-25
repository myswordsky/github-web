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
- **开发看板**：顶部导航新增「开发看板」标签，打开同目录的 `开发看板.html`（ShootingStar 开发计划与交接看板，单文件自包含）。该文件由本地 GUI 定时任务 `开发看板同步.py` 从 `D:\WorkSpace\file\ShootingStar\开发计划与交接\开发看板.html` 只读复制而来，每 30 分钟刷新一次；详见下方「开发看板同步工具」

## 目录结构

```
github-web/
├── index.html                   # 单文件页面（内联 CSS / JS）
├── 开发看板.html                 # 定时从 ShootingStar 交接目录只读复制的开发看板
├── 开发看板同步.py               # GUI 定时同步工具（tkinter，开关 + 每 30 分钟刷新）
├── 启动开发看板同步.bat           # 双击启动 GUI
├── assets/ocr/                  # 自托管的 OCR 引擎与语言包（Tesseract.js 6.0.1 / core 6.1.2 / tessdata_fast）
│   ├── tesseract.min.js
│   ├── worker.min.js
│   ├── core/                    # tesseract-core-simd-lstm.wasm.js、tesseract-core-lstm.wasm.js
│   └── lang/                    # chi_sim.traineddata.gz、eng.traineddata.gz
├── README.md
└── .gitignore                   # 忽略本地密钥文件 key.txt 与同步工具运行状态
```

## 开发看板同步工具

双击 `启动开发看板同步.bat`（或运行 `python 开发看板同步.py`）打开 GUI：

- **只读源目录**：只读取 `D:\WorkSpace\file\ShootingStar\开发计划与交接\开发看板.html`，不会在该目录内创建、修改、删除或占用任何文件
- **开关**：GUI 内的「定时同步」开关，关闭后暂停倒计时，状态保存在 `开发看板同步.config.json`；开启后立即同步一次并重新计时
- **每 30 分钟刷新**：内容有变化时原子替换 `github-web\开发看板.html`；无变化时跳过写入
- **自动提交到 GitHub**：每次刷新后通过 GitHub Contents API 把 `开发看板.html` 提交到 `myswordsky/github-web` 的 `main` 分支（Token 读取本地 `key.txt`，不写入日志）。远端内容与看板内容一致时不产生新提交；提交成功后 GitHub Pages 自动更新
- 另有「立即同步」「打开看板」「打开项目目录」按钮和运行日志
- 命令行单次同步：`python 开发看板同步.py --once`

## 本地预览

直接用浏览器打开 `index.html` 即可（`file://` 打开时 OCR 会自动回退到公共 CDN 加载引擎）。

## 更新部署

修改 `index.html` 后推送到 `main` 分支，GitHub Pages 会自动重新发布。