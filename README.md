# Hongkang Tao — Academic Homepage & CV (`taohk.github.io`)

极简 Jon Barron 风格单页学术主页（纯 HTML + CSS，零构建依赖、相对路径 `./assets/...`，部署到根域名或任意子路径均不会丢样式），同时内置 LaTeX 英文学术简历模板。

## 目录结构

```text
taohk.github.io/
├── index.html                          # 个人主页（4大核心模块）
├── assets/
│   ├── css/style.css                   # 极简响应式样式
│   ├── img/
│   │   ├── profile_placeholder.svg     # 头像占位（替换为你的 profile.jpg）
│   │   ├── paper_source_filtering.png  # 论文1 Fig.1 缩略图
│   │   ├── paper_absentnav.png         # 论文2 Fig.1 缩略图
│   │   └── paper_poisoned_footprints.png # 论文3 Fig.1 缩略图
│   └── cv/
│       ├── Hongkang_Tao_CV.tex         # 英文学术 CV LaTeX 源码
│       └── Hongkang_Tao_CV.pdf         # 编译后的 CV PDF（主页直接链接）
└── README.md
```

## 一、快速替换清单（上线前 10 分钟完成）

1. **换上个人头像**：把你的清晰正面照（或与机器人的合影，建议正方形 500×500 以上）放到 `assets/img/profile.jpg`，在 `index.html` 里把 `profile_placeholder.svg` 改为 `profile.jpg`。
2. **填入 YouTube 视频链接**：
   - 将 **60–90 秒真机集锦视频**上传至 YouTube（设为 `Unlisted` 或 `Public`），复制 11 位 `VIDEO_ID`，在 `index.html` 的 `#reel` 区块取消 `<iframe>` 注释并替换 `REPLACE_WITH_YOUR_REEL_ID`，删掉 `.video-placeholder`。
   - 将三篇论文的独立投稿视频链接（设为 `Unlisted`）分别填到三篇论文的 `Demo Video` 链接中。
3. **补全 CV 与链接**：
   - 编辑 `assets/cv/Hongkang_Tao_CV.tex` 中标有 `TODO` 的几处（导师姓名、前置学历、合作者、两个在研工作标题/简介、奖项、真实 GitHub/Scholar 链接）。
   - 本地运行 `pdflatex Hongkang_Tao_CV.tex`（或上传到 Overleaf 编译），将生成的 PDF 覆盖 `assets/cv/Hongkang_Tao_CV.pdf`。
   - 同步把 `index.html` 中的 GitHub / Google Scholar / YouTube 链接与 `Ongoing Directions` 替换为真实内容。

## 二、如何部署到 `https://taohk.github.io`

GitHub Pages 规定：要使用 `https://<name>.github.io` 作为根域名，仓库名必须与 **GitHub 账号名（或 Organization 名称）完全一致**。

- **方式 A（推荐，如果你的 GitHub 账号能改名为 `taohk`，或者新建一个名为 `taohk` 的 GitHub Organization）**：
  1. 在 GitHub 上将账号改名为 `taohk`（或右上角 `+` → `New organization` 创建一个免费组织，名称填 `taohk`，前提是该名称未被占用）。
  2. 在 `taohk` 下新建公开仓库，仓库名精确为 **`taohk.github.io`**。
  3. 将本文件夹推送到 `main` 分支：
     ```bash
     git init
     git add .
     git commit -m "Initial academic homepage"
     git branch -M main
     git remote add origin https://github.com/taohk/taohk.github.io.git
     git push -u origin main
     ```
  4. 打开仓库 `Settings → Pages`，Source 选择 `Deploy from a branch` → `main` → `/ (root)`，1 分钟后即可访问 `https://taohk.github.io/`。

- **方式 B（如果 `taohk` 已被全网占用，且你想立刻复用现有账号）**：
  - 可以选 `hongkangtao.github.io` 或 `taohongkang.github.io`（同样通过账号名或免费 Organization 拥有）；
  - 或者直接覆盖推送到你原来的 `wossg-999/taohk` 仓库——因为本模板**全站使用相对路径 `./assets/...`**，在 `https://wossg-999.github.io/taohk/` 下也会 100% 完美显示、不会再出现 404 裂图。
