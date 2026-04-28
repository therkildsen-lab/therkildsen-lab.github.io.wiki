Welcome to the therkildsen-lab.github.io wiki! This will document the structure of the websites internals and how to modify things.

This repository controls the lab website, which uses the Rust-based [Zola](https://www.getzola.org/) static-site generator, combined with the [Vonge](https://www.getzola.org/themes/vonge/) theme/template. It uses a GitHub Action (`.github/workflows/deploy.yml`) to automatically rebuild and publish the website when changed are pushed to `main`. It uses a second Action (`/github/workflows/update-references.yml`) that triggers once every 4 months to go through Nina's profile using the Semantic Scholar API and write her publications.

