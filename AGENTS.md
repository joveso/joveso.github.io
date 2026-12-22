# Repository Guidelines

## Project Structure

- `index.html` contains the portal markup and inline JavaScript for language selection, scenic mode, market previews, and session clocks.
- `style.css` defines the layout, theme, responsive breakpoints, and reduced-motion styles. `assets/` holds the WebP background and its JPEG fallback.
- `README.md` and `README.zh-CN.md` document local preview and publishing. Update both when the workflow changes. `.nojekyll` lets GitHub Pages serve the static files from the repository root.

## Local Development

Run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root and open `http://localhost:8000/`. Reload the browser after edits. The site runs directly from these files. Run `git diff --check` to catch whitespace errors and `git diff --cached --check` before committing staged changes.

## Coding Style and Naming

Use two spaces per nesting level. Follow the existing JavaScript style with `camelCase` for functions and variables, single-quoted strings, and statement terminators. Use kebab-case for CSS classes, HTML IDs, and asset filenames. Reuse CSS custom properties from `:root` and keep local asset paths relative, such as `./assets/coastal-meadow-island.webp`.

When changing interface text, update the English text in the markup and the matching `i18n` dictionary entries for English, Simplified Chinese, Japanese, and Korean. Check translated ARIA labels and tooltips alongside visible labels.

## Testing

Verify changes manually in a browser. Check the layout and background at desktop and narrow viewport widths, and exercise affected controls with the keyboard. For language changes, use a fresh browser context to confirm English on first visit, switch languages and reload to check persistence, then try `?lang=ja` to confirm URL precedence.

## Commits, Pull Requests, and Publishing

Use short imperative commit subjects, following the history’s `Prepare JoveSo site for GitHub Pages`. In pull requests, describe the visible change and the checks you ran. Link a related issue when available and include screenshots for layout or styling changes.

When developing features or documentation changes with OpenSpec, automatically run a local `git commit` for that change’s deliverables and archived OpenSpec artifacts after each change is completed and archived. Do not run `git push` automatically.

Pushes to `main` trigger GitHub Pages. After merging, check the Pages run in GitHub Actions and verify the affected behavior at `https://joveso.github.io/`.

## Public Repository and Credentials

Treat tracked files and Pages assets as public. Keep tokens, private keys, environment files, and GitHub CLI credentials outside the checkout. Use repository-local Git configuration for machine-specific Git settings. Use placeholders in examples and redact terminal output and screenshots before sharing. Review staged filenames with `git diff --cached --name-only` and inspect the staged changes privately before pushing.
