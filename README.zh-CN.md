# JoveSo · GitHub Pages

<p>
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

JoveSo 是全球市场指数的静态介绍与门户页，发布地址为 [joveso.github.io](https://joveso.github.io/)，对应仓库是 [joveso/joveso.github.io](https://github.com/joveso/joveso.github.io)。首页是 `index.html`，样式和图片使用相对路径。`.nojekyll` 让 GitHub Pages 直接发布静态文件。

## 本地预览

在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，然后打开 [http://localhost:8000/](http://localhost:8000/)。

首次访问默认使用 English 并以赏景全景模式打开（左上角 `>>` 小按钮可展开并拖动 **Enter Portal** 入口）。赏景模式下支持左右滑动（桌面端亦支持鼠标拖拽、触控板、方向键 `← / →`、边缘微显箭头与底部进度点）依次浏览 6 幕无文字海岛故事；进入门户后背景会切回第 0 幕纯净无人风景，并在返回赏景模式时恢复刚才停驻的幕次。进入门户后可在右上角切换语言，浏览器会记住选择；链接也支持 `?lang=en`、`?lang=zh`、`?lang=ja` 或 `?lang=ko` 在本次访问覆盖已保存的语言。

## 推送到 GitHub

`origin` 使用 HTTPS。使用 [GitHub CLI](https://cli.github.com/) 登录具有仓库写权限的账号，例如仓库所有者 `joveso`。在浏览器完成授权后，GitHub CLI 可为 Git 提供凭据，无需配置 SSH 或手动创建个人访问令牌。[GitHub CLI 登录文档](https://cli.github.com/manual/gh_auth_login) · [Git 凭据配置文档](https://cli.github.com/manual/gh_auth_setup-git)

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git --hostname github.com
gh api repos/joveso/joveso.github.io --jq '.permissions.push'
```

最后一条命令应输出 `true`。如果是 `false`，请切换到有写权限的账号，或请仓库所有者邀请当前账号加入仓库并接受邀请。[GitHub 仓库协作者文档](https://docs.github.com/zh/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)

提交站点文件后，将 `main` 推送到远端。若本地已有待发布的提交，可以直接执行最后一条命令。

```bash
git add -- .nojekyll LICENSE index.html style.css assets/ README.md README.zh-CN.md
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

启用后，每次推送到 `main` 都会触发部署。到 [GitHub Actions](https://github.com/joveso/joveso.github.io/actions) 确认 Pages 工作流成功，再打开 [joveso.github.io](https://joveso.github.io/) 验证首页和背景图片。

## 许可证

本项目采用 **MIT + NO CLAUDE License (MITNC-1.0)**（`LicenseRef-MITNC-1.0`）许可协议，详见 [LICENSE](./LICENSE)。
