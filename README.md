# Copy BibTeX for Zotero

在 Zotero 10 中右键复制一篇或多篇文献的完整 BibTeX 条目，直接粘贴到 Overleaf 项目的 `.bib` 文件。

## 安装

1. 下载 [zotero-copy-bibtex-1.0.0.xpi](./zotero-copy-bibtex-1.0.0.xpi)。
2. 在 Zotero 中打开 **工具 → 插件**。
3. 点击右上角齿轮，选择 **从文件安装插件**，打开下载的 `.xpi` 文件。

| 项目 | 说明 |
| --- | --- |
| Zotero 版本 | Zotero 10.0.x 桌面版 |
| 选择范围 | 单篇或多篇文献，跳过笔记和附件 |
| 输出格式 | Zotero 内置转换器生成的 BibTeX |
| 输出位置 | 系统剪贴板 |

## 使用

```mermaid
flowchart LR
    A["在 Zotero 选中文献"] --> B["右键 · 复制 BibTeX"]
    B --> C["粘贴到 Overleaf 的 .bib 文件"]
    C --> D["在 .tex 正文中引用"]
```

在 Zotero 条目列表中选中新增的论文，右键点击 **复制 BibTeX**（英文界面显示 **Copy BibTeX**）。可以使用 Ctrl键盘 多选一次性复制多个论文的BibTex

## 支持项目

如果这个插件对你有帮助，欢迎到[项目主页](https://github.com/zyj101511/zotero-copy-bibtex)点一个 Star ⭐

[![Star](assets/star.webp)](https://github.com/zyj101511/zotero-copy-bibtex)
