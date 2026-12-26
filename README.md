# Anthill site

The website of the [Anthill](https://github.com/rssh/anthill) specification language: Markdown pages in `content/`, rendered to static HTML by [Hugo](https://gohugo.io/).

    hugo server      # preview at http://localhost:1313/anthill-site/
    hugo             # build into public/

- `samples/` holds the code shown on the home page, as files the tool can check: `anthill prove samples/bank.anthill samples/basic_bank.anthill` (needs Z3).
- Code and output on the example pages come from the `anthill` revision set as `revision` in `hugo.toml`. When you change it, run the examples again and update the pages.
- `.github/workflows/pages.yml` publishes to GitHub Pages on a push to `main`, once Pages is enabled for the repository with "GitHub Actions" as the source.
