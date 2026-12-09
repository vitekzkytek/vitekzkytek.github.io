# vitekzkytek.cz

Personal site built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme. Deployed to GitHub Pages by `.github/workflows/hugo.yml` on every push to `master`.

```bash
git clone --recurse-submodules https://github.com/vitekzkytek/vitekzkytek.github.io
hugo server        # http://localhost:1313
```

- Intro on the homepage: `hugo.toml` → `params.homeInfoParams`
- Projects: `content/projects/*.md` (ordered by `weight`, `draft: true` hides one)
- New project: `hugo new projects/my-project.md`
