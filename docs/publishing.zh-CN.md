# 本地预览与 GitHub Pages 发布操作手册

<p>
  <a href="./publishing.md">English</a> · <strong>简体中文</strong> · <a href="../README.zh-CN.md">返回 README</a>
</p>

本手册记录 [joveso/joveso.github.io](https://github.com/joveso/joveso.github.io)（发布地址：[joveso.github.io](https://joveso.github.io/)）的本地预览、GitHub CLI 认证、提交推送与 GitHub Pages 启用流程。

站点入口为根目录的 `index.html`，样式表 `style.css` 与图片目录 `assets/` 均使用相对路径；`.nojekyll` 用于让 GitHub Pages 直接从仓库根目录提供静态文件。

## 本地预览

在仓库根目录启动本地静态服务器：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

随后在浏览器打开 [http://localhost:8000/](http://localhost:8000/)。

### 关键功能核对

- **赏景故事模式**：首次访问默认使用 English 并进入全景赏景第 0 幕。左右滑动（桌面端支持拖拽、触控板、方向键 `← / →`、边缘微显箭头与底部圆点）可依次浏览第 0 至第 7 幕；第 0 幕继续后退与第 7 幕继续前进均带轻微弹性阻尼且不再循环绕回，从第 7 幕向后可正常回到第 6 幕。
- **门户浮条与背景重置**：点击左上角 `>>` 展开可拖动的 **Enter Portal** 入口；进入门户后背景会切回第 0 幕纯净静景，返回赏景模式时恢复此前停驻的幕次。
- **多语持久化与 URL 覆盖**：在门户右上角切换语言（`English`、`简体中文`、`日本語`、`한국어`）后刷新确认已记住选择；也可通过 `?lang=en`、`?lang=zh`、`?lang=ja`、`?lang=ko` 在本次访问覆盖已保存语言。

## 推送到 GitHub

`origin` 使用 HTTPS。使用 [GitHub CLI](https://cli.github.com/) 登录具有仓库写权限的账号（例如仓库所有者 `joveso`）。在浏览器完成授权后，GitHub CLI 会自动为 Git 提供凭据，无需配置 SSH 或手动创建个人访问令牌。[GitHub CLI 登录文档](https://cli.github.com/manual/gh_auth_login) · [Git 凭据配置文档](https://cli.github.com/manual/gh_auth_setup-git)

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git --hostname github.com
gh api repos/joveso/joveso.github.io --jq '.permissions.push'
```

最后一条命令应输出 `true`。如果返回 `false`，请切换到有写权限的账号，或请仓库所有者邀请当前账号加入协作者并接受邀请。[GitHub 仓库协作者文档](https://docs.github.com/zh/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)

提交前检查空白符与暂存文件列表，再推送 `main` 到远端：

```bash
git diff --check
git add -- .nojekyll LICENSE index.html style.css assets/ docs/ README.md README.zh-CN.md
git diff --cached --check
git diff --cached --name-status
git commit -m "Update JoveSo Pages"
git push -u origin main
```

## 启用 GitHub Pages

首次推送后，使用有仓库管理权限的账号打开 [Settings → Pages](https://github.com/joveso/joveso.github.io/settings/pages)，在 **Build and deployment** 下保存以下设置。[GitHub Pages 发布源文档](https://docs.github.com/zh/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

| 设置 | 值 |
| --- | --- |
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | `/ (root)` |

启用后，每次推送到 `main` 都会自动触发部署。到 [GitHub Actions](https://github.com/joveso/joveso.github.io/actions) 确认 Pages 工作流成功，再打开 [joveso.github.io](https://joveso.github.io/) 验证页面与素材加载正常。
