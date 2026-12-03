# Contributing

Content edits are welcome as pull requests. See the [Contribute page](https://builder-docs.swillkb.com/contribute/) for how pages and menu entries are laid out. Building and deploying the site is done by the maintainer; the rest of this file documents that process.

## How the site is hosted

The site is split across two repositories:

| Repo | Branch | Local path | Contents |
|------|--------|------------|----------|
| [swill/builder-docs](https://github.com/swill/builder-docs) | `master` | `./` | Hugo source: content, config, theme |
| [swill/builder-docs-web](https://github.com/swill/builder-docs-web) | `gh-pages` | `./public/` | Built site, served by GitHub Pages |

`public/` is ignored by this repo and is its own git clone of `builder-docs-web`. Commit and push each repo separately.

GitHub Pages serves `gh-pages` at <https://builder-docs.swillkb.com/>, with HTTPS enforced. The custom domain is set by the `CNAME` file, which exists only in `builder-docs-web`, so never delete `public/CNAME`.

## Requirements

- [Hugo](https://gohugo.io/installation/) v0.146.0 or newer (last built with v0.171.0). The standard edition is enough; extended is not needed.
- The theme (`themes/hugo-material-docs`) is vendored in this repo, so there is nothing else to install.

## First-time setup

```sh
git clone git@github.com:swill/builder-docs.git
cd builder-docs
git clone -b gh-pages git@github.com:swill/builder-docs-web.git public
```

## Preview locally

```sh
hugo server
```

Then open <http://localhost:1313/>. This builds in memory and does not touch `public/`.

## Deploy

1. Commit and push the source changes:

   ```sh
   git add -A
   git commit -m "Describe the change"
   git push origin master
   ```

2. Build into `public/`:

   ```sh
   hugo --panicOnWarning
   ```

   `--panicOnWarning` makes the build fail on any warning, such as a deprecated template function or a missing layout, instead of publishing a possibly broken site.

3. Commit and push the built site:

   ```sh
   cd public
   git add -A
   git commit -m "Rebuild site"
   git push origin gh-pages
   cd ..
   ```

GitHub Pages usually publishes within a minute or two. Check progress under the repo's **Actions** tab or **Settings → Pages**.

## Things to know

- **Hugo does not delete old output.** If you remove or rename a page, delete its folder from `public/` by hand (for example `git -C public rm -r old-page`) before committing. Don't use `--cleanDestinationDir`, because it deletes `public/CNAME`.
- **Keep `baseURL` on `https://`.** `canonifyURLs = true` turns every link and asset into a full URL built from `baseURL`. If that is `http://`, browsers block the stylesheets and scripts on the HTTPS site, and the page loads without styling.
- **Raw HTML in content.** Inline HTML is allowed (`markup.goldmark.renderer.unsafe = true`). Markdown inside a line that *starts* with an HTML block tag such as `<div>` is not rendered. Use an `<img>` tag there instead of `![alt][ref]`.
- **Heading anchors** use the old Blackfriday style (`autoHeadingIDType = "blackfriday"`), so existing `#anchor` links keep working.
