# Security Research

A Jekyll research blog for GitHub Pages. The homepage lists posts by date, newest first. Posts support Markdown, fenced code blocks, tables, links, and images.

## Publish a post

1. Copy `_drafts/research-template.md` into `_posts/` and name the file `YYYY-MM-DD-short-title.md`. You can create the new file and paste the template in GitHub's web editor.
2. Set `title`, `summary`, and optionally `topic` between the two lines of dashes. Write the post below that header.
3. Commit it to `main` or merge it into `main`. GitHub Pages rebuilds after the change lands.

Keep unfinished Markdown in `_drafts/` locally. That folder is excluded from the generated site, but committed files remain visible in this public repository.

Edit `title` and `description` in `_config.yml` to rename the site. Update the About text in `index.html`. Delete the labeled sample from `_posts/` whenever you are ready.

## GitHub Pages settings

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, and select **main** and **/ (root)**. If you move the site to another repository, update `url` and `baseurl` in `_config.yml` and the source link in `_layouts/default.html`. For a user site named `USERNAME.github.io`, set `baseurl: ""`.

See the [GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
