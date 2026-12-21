# JoveSo · GitHub Pages

<p>
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

JoveSo is a static introduction and portal page for global market indices, published at [joveso.github.io](https://joveso.github.io/) from [joveso/joveso.github.io](https://github.com/joveso/joveso.github.io). The entry file is `index.html`, with relative paths for stylesheets and background assets. `.nojekyll` allows GitHub Pages to serve the static files directly from the repository root.

## Local Preview

Run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root, then open [http://localhost:8000/](http://localhost:8000/).

On a first visit, the page defaults to English in scenic panorama mode (`>>` in the top-left corner expands the draggable **Enter Portal** control). In scenic mode, swipe horizontally (or use the subtle edge arrows, bottom dots, or `ArrowLeft`/`ArrowRight` keys on desktop) to step through the wordless 6-scene coastal story; entering the portal resets the backdrop to the pristine initial landscape while remembering your story position. Inside the portal, you can switch languages from the top-right menu and your preference is saved in the browser. You can also append `?lang=en`, `?lang=zh`, `?lang=ja`, or `?lang=ko` to override the saved language for that visit.

## Pushing to GitHub

`origin` uses HTTPS. Sign in with [GitHub CLI](https://cli.github.com/) using an account that has push access to the repository (such as the owner `joveso`). After browser authorization, GitHub CLI provides Git credentials without needing SSH keys or manually created personal access tokens. ([GitHub CLI Login Docs](https://cli.github.com/manual/gh_auth_login) · [Git Credential Setup Docs](https://cli.github.com/manual/gh_auth_setup-git))

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git --hostname github.com
gh api repos/joveso/joveso.github.io --jq '.permissions.push'
```

The last command should print `true`. If it returns `false`, switch to an account with push permission or have the repository owner invite your account as a collaborator. ([Managing Repository Access](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository))

After committing the site files, push `main` to `origin` (or run only the final command if your commit is already ready):

```bash
git add -- .nojekyll LICENSE index.html style.css assets/ README.md README.zh-CN.md
git diff --cached --name-status
git commit -m "Update JoveSo Pages"
git push -u origin main
```

## Enabling GitHub Pages

After the first push, sign in with an account that has repository admin access, open [Settings → Pages](https://github.com/joveso/joveso.github.io/settings/pages), and save the following under **Build and deployment** ([Publishing Source Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)):

| Setting | Value |
| --- | --- |
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | `/ (root)` |

Once enabled, every push to `main` triggers a GitHub Pages deployment. Confirm the workflow succeeds in [GitHub Actions](https://github.com/joveso/joveso.github.io/actions), then open [joveso.github.io](https://joveso.github.io/) to verify the page and background assets.

## License

This project is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** (`LicenseRef-MITNC-1.0`). See [LICENSE](./LICENSE) for the full text.
