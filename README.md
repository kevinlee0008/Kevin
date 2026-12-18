# PolyGlot Desk · 多引擎桌面翻译工作台

支持 Google Gemini、ChatGPT（OpenAI 兼容接口）、DeepL、微软翻译及本地智能词库，提供复制即译、点按翻译、划词翻译与输入实时翻译，可通过 Google Chrome 安装为独立桌面应用并在多台设备间使用。

## 快速部署到 GitHub Pages

1. 在 GitHub 新建一个仓库（例如 `polyglot-desk`），将本仓库文件推送到 `main` 分支：
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "Deploy PolyGlot Desk"
   git remote add origin https://github.com/<你的用户名>/polyglot-desk.git
   git push -u origin main
   ```
2. 打开仓库的 **Settings → Pages**，将 **Source** 选择为 **GitHub Actions**（工作流已内置在 `.github/workflows/deploy-pages.yml`）。
3. 推送或手动触发工作流后，访问 `https://<你的用户名>.github.io/polyglot-desk/`。

## 安装为 Chrome 桌面应用与多设备使用

- 在任意设备（Mac、Windows、平板或手机）的 **Google Chrome** 中打开上述 GitHub Pages 地址，点击地址栏右侧安装图标或菜单 **“投射、保存和分享” → “将此页面安装为应用”**。
- 在 **“API 与同步设置”** 中填写 Google Gemini 或 ChatGPT 模型与 API Key，并可通过 JSON 导入/导出在多台设备间同步配置与翻译历史。
