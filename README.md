# philogy.github.io

Personal site, built with [Hugo](https://gohugo.io/).

```sh
brew install hugo
hugo server        # preview at http://localhost:1313, drafts with -D
hugo --minify      # build into public/
```

Posts live in `content/posts/`, the home page bio in `content/_index.md`. Pushing to `main` deploys
via `.github/workflows/deploy.yml`.
