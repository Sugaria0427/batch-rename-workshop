

# 📦 智能批量文件重命名工具

> 一个优雅的 Web 工具，支持动态命名规则、队列顺序调整、实时预览与一键打包下载。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 🇨🇳 中文

### ✨ 功能特性

- **动态规则组合**：自由添加「固定文本」「动态序号」「原文件名」三种规则块，按顺序拼接成新文件名。
- **灵活序号控制**：支持设置起始序号、递增公差（步长）、补零宽度，序号按文件队列顺序自动计算。
- **队列顺序调整**：文件上传后可在表格中上下移动、删除单个文件，顺序直接影响序号生成结果。
- **扩展名覆盖**：可选统一修改文件类型（如 `.jpg`、`.png`），留空则保留原始扩展名。
- **实时预览**：左侧配置规则后，右侧表格立即显示每个文件的重命名结果。
- **一键打包下载**：使用 JSZip 将所有重命名后的文件打包为 ZIP，自动处理文件名冲突。
- **美观现代 UI**：基于 TailwindCSS 构建，毛玻璃效果、响应式布局，支持暗色渐变背景。

### 🚀 快速开始

1. 克隆或下载本仓库：
   ```bash
   git clone https://github.com/your-username/batch-rename-tool.git

2. 直接打开 `index.html` 文件（推荐使用本地 Web 服务器，如 `npx serve .` 或 VS Code Live Server）。
3. 上传文件 → 配置命名规则 → 实时预览 → 下载 ZIP 包。

### 🧩 使用说明

#### 1. 上传文件队列
- 点击或拖拽上传多个文件，文件将按照选择顺序成为队列。
- 可在右侧表格中通过 ⬆️ / ⬇️ 按钮调整顺序。

#### 2. 组合命名规则
- 点击「固定文本」「动态序号」「原文件名」添加规则块。
- **固定文本**：输入任意字符串。
- **动态序号**：设置起始值、公差、宽度（如宽度 3 输出 `001`）。
- **原文件名**：保留文件原名的主体部分（不含扩展名）。
- 规则块从上到下依次拼接，支持多个序号块各自独立计算。

#### 3. 扩展名设置
- 若填写自定义扩展名（如 `jpg`），所有文件将强制转换为该格式（注意不改变实际文件编码）。
- 留空则每个文件保留原扩展名。

#### 4. 预览与下载
- 右侧表格实时显示新文件名。
- 点击「生成 ZIP 并下载」即可获得重命名后的压缩包。

### 🛠️ 技术栈

- **Vue 3** – 响应式数据驱动
- **TailwindCSS** – 快速样式开发
- **JSZip** – 前端 ZIP 打包
- **原生 JavaScript** – 文件处理与 Blob 操作

### 📁 项目结构

```
batch-rename-tool/
├── index.html          # 完整工具页面（包含样式、脚本、模板）
└── README.md           # 项目说明
```

### 📝 注意事项

- 重命名仅影响打包下载时的文件名，不会修改原始文件内容。
- 若多个文件生成的新文件名相同，工具会自动添加 `_1`, `_2` 等后缀避免冲突。
- 支持绝大多数文件类型（图片、文档、压缩包等），但请勿对正在使用的系统文件操作。

### 🤝 贡献

欢迎提交 Issue 或 Pull Request 来改进功能或修复问题。

### 📄 许可证

[MIT](LICENSE) © 2025

---

## 🇬🇧 English

### ✨ Features

- **Dynamic rule composition** – Freely combine `Fixed Text`, `Sequence Number`, and `Original Name` blocks, concatenated in order.
- **Flexible sequence control** – Set start value, step (tolerance), and zero-padding width. Sequence numbers are automatically applied based on the file queue order.
- **Queue order adjustment** – Move files up/down or delete individual files in the preview table; the order directly affects sequence numbering.
- **Extension override** – Optionally unify file extensions (e.g., `.jpg`, `.png`), or keep original extensions when left blank.
- **Real-time preview** – Immediately see the renamed results in the right-hand table as you adjust rules.
- **One‑click ZIP download** – Packages all renamed files into a ZIP archive using JSZip, with automatic conflict resolution.
- **Modern, responsive UI** – Built with TailwindCSS, featuring glassmorphism effects, gradients, and mobile‑friendly layout.

### 🚀 Quick Start

1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/batch-rename-tool.git
   ```
2. Open `index.html` directly (a local web server like `npx serve .` or VS Code Live Server is recommended for best experience).
3. Upload files → Configure naming rules → Preview → Download ZIP.

### 🧩 Usage Guide

#### 1. Upload file queue
- Click or drag & drop multiple files. The order of selection becomes the queue order.
- Use the ⬆️ / ⬇️ buttons in the table to adjust the sequence.

#### 2. Compose naming rules
- Click `Fixed Text`, `Sequence Number`, or `Original Name` to add rule blocks.
- **Fixed Text**: Enter any custom string.
- **Sequence Number**: Set start value, step, and padding width (e.g., width `3` outputs `001`).
- **Original Name**: Retains the base name of the original file (without extension).
- Rule blocks are concatenated from top to bottom; multiple sequence blocks are independent.

#### 3. Extension settings
- Enter a custom extension (e.g., `jpg`) to force all files to use that extension (note: this does not change the actual file encoding).
- Leave blank to preserve each file’s original extension.

#### 4. Preview & download
- The right-hand table shows real-time previews of the new filenames.
- Click `Generate ZIP & Download` to obtain a compressed archive of all renamed files.

### 🛠️ Tech Stack

- **Vue 3** – Reactive data binding
- **TailwindCSS** – Utility-first CSS framework
- **JSZip** – Client-side ZIP generation
- **Vanilla JavaScript** – File handling and Blob operations

### 📁 Project Structure

```
batch-rename-tool/
├── index.html          # Complete tool (HTML/CSS/JS all in one)
└── README.md           # Project documentation
```

### 📝 Notes

- Renaming only affects the filenames in the downloaded ZIP; original files remain unchanged.
- If multiple files would get the same new name, the tool automatically appends `_1`, `_2`, etc. to avoid conflicts.
- Supports most file types (images, documents, archives, etc.), but avoid using it on critical system files.

### 🤝 Contributing

Issues and pull requests are welcome to improve functionality or fix bugs.

### 📄 License

[MIT](LICENSE) © 2025

---

**Enjoy effortless batch renaming!** 🎉
