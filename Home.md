Welcome to the therkildsen-lab.github.io wiki! This will document the structure of the websites internals and how to modify things.

This repository controls the lab website, which uses the Rust-based [Zola](https://www.getzola.org/) static-site generator, combined with the [Vonge](https://www.getzola.org/themes/vonge/) theme/template. It uses a GitHub Action (`.github/workflows/deploy.yml`) to automatically rebuild and publish the website when changed are pushed to `main`. It uses a second Action (`/github/workflows/update-references.yml`) that triggers once every 4 months to go through Nina's profile using the Semantic Scholar API and write her publications.

## Basic Structure
- `scripts/update_publications.py`: python script to use the Semantic Scholar API to get Nina's publications and and write a new `publications.md` file.
  - `.github/workflows/update-publications.yml` runs this once every 4 months, so manual intervention is unlikely
- `themes/` contains the site theme `vonge`
- `templates/` contains the modified versions of the base `vonge` template to remove some stuff like the newsletter
  - adds a `custom_md.html` template for allowing basic markdown pages (like `publications.md`)
  - add a `personnel.html` template that structures the `People` page
- `content/posts` is the home of blog/news posts
- `content/projects` is the home of the individual project pages
- `config.toml` is the website configuration, including the structure of the home page, nav bar, etc.
- `static/` contains all the static content like images. It's the folder zola looks into when you point paths to images
  - specifying `images/file.jpg` in a page actually points to `static/images/file.jpg`
- `.github/workflows/deploy.yml` is the GitHub Actions workflow that builds and publishes the webiste on pushes to `main`


