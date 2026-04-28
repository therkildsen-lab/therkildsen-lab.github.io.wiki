There was a custom deviation made to the underlying `Vonge` theme, which was to scrap the Testimonials section in favor of distinct lab
personnel. Given the limited knowledge Pavel (who worked on the scaffolding for the site) has of web dev, the system put in place borrowed
from the original Testimonials design, adapted to the needs of a scientific website. 

## Individual Members' Details
Each persons information is stored in a separate markdown file. A lab members' page **must** take on the format:
```
+++
[extra]
name = "Their Name"
position = "PhD Candidate"
image = "/images/file.jpg"
link = "https://www..."
blurb = "some text here."
+++
```
All the sections are mandatory, except `link`, which is optional. All images need to go into `/static/images/`, but referenced
as `/images/file.extension`. Make sur# Whether to automatically compile all Sass files in the sass directory
e the `position` is set to one of the recognized phrases:
- `"Postdoctoral Scholar"`
- `"PhD Candidate"`
- `"PhD Student"`
- `"MS Student"`
- etc...


## Adding a Member
All you need to do is create a new personnel page like described above (e.g. `BonJovi.md`) and put it either in `content/personnel/current` or `content/personnel/former` and everything else happens automatically at built time.

## A Member moves on
When someone leaves the lab, it should be as simple as moving their `.md` file from `current/` into `former/`.

## Advanced Details
There is a custom page template `templates/personnel.html` that effectively governs/creates the `People` page seen on the website. It does so by looping through the markdown files in
`content/personnel`. The structure is as such:

```
{ Ninas section }

{ section break "Current Members" }

< loops through personnel/current >
// prints section of personnel pages that have `position` = "Postdoctoral Scholar"

< loops through personnel/current >
// prints section of personnel pages that have `position` = "PhD Candidate"

< loops through personnel/current >
// prints section of personnel pages that have `position` = "PhD Student"

< loops through personnel/current >
// prints section of personnel pages that have `position` = "MS Student"

// more sections can be added. This way it preserves a natural "heirarchy" of postdoc>candidates>students

{ section break "Previous Members" }

< loops through personnel/former >
// prints all personnel in there, regardless of `position`

```

And all of that is automatically generated at build time by Zola because of `templates/personnel.html`, which is declared in the Zola-specific
frontmatter of `content/people.md`:
```
+++
title = "People of the Lab"
template = "personnel.html"
[[extra.content_blocks]]
block = "page-heading"
title = "People of the Lab"
+++
```
