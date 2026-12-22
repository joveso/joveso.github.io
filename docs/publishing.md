# Local Preview & GitHub Pages Publishing Guide

<p>
  <strong>English</strong> · <a href="./publishing.zh-CN.md">简体中文</a> · <a href="../README.md">Back to README</a>
</p>

This operations guide covers local preview, GitHub CLI authentication, committing site files, and enabling GitHub Pages for [joveso/joveso.github.io](https://github.com/joveso/joveso.github.io) (published at [joveso.github.io](https://joveso.github.io/)).

The entry file is `index.html`, with relative paths for `style.css` and `assets/`. `.nojekyll` allows GitHub Pages to serve the static files directly from the repository root without Jekyll processing.

## Local Preview

Run a local static server from the repository root:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open [http://localhost:8000/](http://localhost:8000/) in a browser.

### Verifying Behavior

- **Scenic Story Mode**: On a fresh visit, the page defaults to English in full-bleed scenic panorama mode on Scene `0`. Swipe horizontally (or use `<` / `>`, bottom dots, or `ArrowLeft` / `ArrowRight`) across Scenes `0` through `7`. Both Scene `0` backward and Scene `7` forward stay clamped with subtle elastic resistance without wrapping around, while stepping backward from Scene `7` returns cleanly to Scene `6`.
- **Portal Dock & Backdrop Reset**: Expand the top-left `>>` button to reveal the draggable **Enter Portal** control. Entering the portal resets the backdrop behind the glass cards to Scene `0`; returning to scenic mode restores the visitor's last story scene.
- **Language Persistence & URL Override**: Inside the portal, switch languages from the top-right menu (`English`, `简体中文`, `日本語`, `한국어`) and reload to confirm `localStorage` persistence. Append `?lang=en`, `?lang=zh`, `?lang=ja`, or `?lang=ko` to override the saved preference for that visit.

## Pushing to GitHub

`origin` uses HTTPS. Sign in with [GitHub CLI](https://cli.github.com/) using an account that has push access to the repository (such as the owner `joveso`). After browser authorization, GitHub CLI provides Git credentials without needing SSH keys or manually created personal access tokens. ([GitHub CLI Login Docs](https://cli.github.com/manual/gh_auth_login) · [Git Credential Setup Docs](https://cli.github.com/manual/gh_auth_setup-git))

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git --hostname github.com
gh api repos/joveso/joveso.github.io --jq '.permissions.push'
```

The last command should print `true`. If it returns `false`, switch to an account with push permission or have the repository owner invite your account as a collaborator. ([Managing Repository Access](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository))

Before committing, review whitespace and staged filenames, then push `main` to `origin`:

```bash
git diff --check
git add -- .nojekyll LICENSE index.html style.css assets/ docs/ README.md README.zh-CN.md
git diff --cached --check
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

Once enabled, every push to `main` triggers a GitHub Pages deployment. Confirm the workflow succeeds in [GitHub Actions](https://github.com/joveso/joveso.github.io/actions), then open [joveso.github.io](https://joveso.github.io/) to verify the story scenes, portal controls, and assets.
