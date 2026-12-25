# Hongkang Tao — Academic Homepage & CV (`taohk.github.io`)

极简 Jon Barron 风格单页学术主页（纯 HTML + CSS，零构建依赖、相对路径 `./assets/...`，整站不含大视频文件、体积仅约 1.8 MB），已接入个人头像与 3 篇论文的 YouTube 演示视频。本地 `assets/cv/` 目录保留了英文 LaTeX 学术简历供发套磁信时作为附件使用（主页上未放 CV 与 Google Scholar 链接）。

## 目录结构

```text
taohk.github.io/
├── index.html                            # 个人主页（头像 + 3 篇 YouTube 嵌入切换 + 论文卡片 + News/Edu）
├── assets/
│   ├── css/style.css                     # 极简响应式样式
│   ├── img/
│   │   ├── profile.png                   # 个人头像（来自 投稿video/头像.png）
│   │   ├── paper_source_filtering.png    # 论文1 Fig.1 缩略图
│   │   ├── paper_absentnav.png           # 论文2 Fig.1 缩略图
│   │   └── paper_poisoned_footprints.png # 论文3 Fig.1 缩略图
│   └── cv/
│       ├── Hongkang_Tao_CV.tex           # 英文学术 CV LaTeX 源码（含 3 篇一作标注与 YouTube 链接）
│       └── Hongkang_Tao_CV.pdf           # 编译后的 CV PDF
└── README.md
```

## 视频链接清单（均已接入主页与 CV）
- **Source Filtering (Video VLN)**: `https://youtu.be/Rc0NFlu8pc4`
- **ABSENTNAV (Open-Vocab Search)**: `https://youtu.be/6j-3lplz1Wg`
- **Poisoned Footprints (Traversability)**: `https://youtu.be/aNBwgDwudUM`

> ⚠️ **YouTube 权限检查**：请确保这 3 条视频在 YouTube Studio 中均设为 **Unlisted（不公开列出）** 或 **Public（公开）**，且开启了“允许嵌入（Allow embedding）”，否则海外教授在主页内无法直接播放。

## 部署到 `https://taohk.github.io`
- 在名为 `taohk` 的 GitHub 账号或免费 Organization 下新建公开仓库 `taohk.github.io`；
- 如不想将本地简历推送到公开仓库，可先将 `assets/cv/` 加入 `.gitignore` 或移出；
- 推送到 `main` 分支并在 `Settings → Pages` 开启 `main / (root)` 即可访问 `https://taohk.github.io/`。
