Posts are functionally announcements and news (or information) we want to share with the public. They live in `content/posts` and every post is a markdown file that starts with mandatory frontmatter (metadata at the top of the page) in the format:
```
+++
date = "2026-04-27 15:01:35"
title = "We have a new website!"
description = "Procrastination has its benefits"
authors = ["Pavel Dimens"]
[taxonomies]
tags = ["misc"]
[extra]
image = '/images/website.png'
author_image = "/images/pavel.jpg"
+++
```

Unlike projects, the `date` field will be visible. All posts must include everything you see above `[taxonomies]`, but _should_ include everything you are seeing here. When possible, please reuse tags that other posts have used so visitors can click on tags and see similarly-grouped posts. 

## Authors
The site defaults to "Therkildsen Lab" with the lab logo as post authors. Use `authors` and `author_image` to specify the actual author of the post (unless it's intended to be a group post). 