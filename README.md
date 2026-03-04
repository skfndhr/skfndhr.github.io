# My Tech Portfolio

这是一个充满科技感的个人静态网页，包含首页、自我介绍、项目展示、朋友链接和联系方式。

## 如何部署到 GitHub Pages

1.  **创建 GitHub 仓库**
    *   登录 GitHub，点击右上角的 "+" -> "New repository"。
    *   输入仓库名称（例如 `my-portfolio`）。
    *   勾选 "Initialize this repository with a README"（可选）。
    *   点击 "Create repository"。

2.  **上传代码**
    *   如果你熟悉 Git 命令行：
        ```bash
        git init
        git add .
        git commit -m "Initial commit"
        git branch -M main
        git remote add origin https://github.com/你的用户名/你的仓库名.git
        git push -u origin main
        ```
    *   或者直接在 GitHub 页面点击 "Upload files"，将 `index.html`, `style.css`, `script.js` 拖拽上传并提交。

3.  **开启 GitHub Pages**
    *   进入仓库的 "Settings" 页面。
    *   在左侧菜单找到 "Pages"。
    *   在 "Build and deployment" 下的 "Source" 选择 "Deploy from a branch"。
    *   在 "Branch" 下选择 `main` 分支，文件夹选择 `/ (root)`。
    *   点击 "Save"。

4.  **访问网页**
    *   稍等片刻，刷新页面，你会在顶部看到生成的网址（通常是 `https://你的用户名.github.io/你的仓库名/`）。

## 特性

*   **响应式设计**：适配桌面和移动设备。
*   **科技感 UI**：霓虹配色、扫描线效果、故障字体。
*   **交互动画**：平滑滚动、数字增长动画、打字机效果。

## 自定义

*   修改 `index.html` 中的文本内容。
*   在 `style.css` 中调整 `--primary-color` 和 `--secondary-color` 改变主题色。
*   替换 `projects` 和 `friends` 部分的内容。
