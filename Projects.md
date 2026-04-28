Projects are templated to be similar to blog posts, but they function somewhat differently. Project descriptions live in `content/projects`. All projects need frontmatter at the top of the page like so:
```
+++
date = "2020-01-09 05:20:35"
draft = false
title = "Brown Sea Cucumber"
description = "XYZ of brown sea cucumbers in the Galapagos"
[taxonomies]
tags = ["conservation"]
[extra]
image = '/images/brownseacucumber.jpg'
+++
```

The `date` field is only used for sorting, otherwise try to reuse similar `tags` for projects that can be grouped together and visible when you click a tag. Like other parts of the site, all images reside in `/static/images/`, but are referenced as `/images/file.ext`. After this frontmatter, use standard Markdown syntax and formatting to describe a project. Please keep project descriptions to a general audience (tonally and with respect to minimizing jargon), but without turning away curious experts in adjacent disciplines. Always include at least one image in the description text-- our work is cool and using only text is boring.