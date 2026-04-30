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
as `/images/file.extension`. Make sure the `position` is set to one of the recognized phrases:
- `"Postdoc"`
- `"PhD Candidate"`
- `"PhD Student"`
- `"MS Student"`
- etc...


## Adding a Member
All you need to do is create a new personnel page like described above (e.g. `bonjovi.md`) and put it either in `content/personnel/current` or `content/personnel/alumni` and everything else happens automatically at built time.
- **only use lowercase kebab-case when naming files**, as this is a necessary quirk of being able to parse personnel files when linking involvement in Projects
  - `bon-jovi.md` is valid
  - `bon_jovi.md` is **invalid**

## A Member moves on
When someone leaves the lab, it should be as simple as moving their `.md` file from `current/` into `alumni/`.

## Images
Please include an image for new lab members. They **render best when cropped to a 1:1 (square) ratio**, otherwise it somewhat messes up the alignment.

## Advanced Details
There is a custom page template `templates/personnel.html` that effectively governs/creates the `People` page seen on the website. It does so by looping through the markdown files in
`content/personnel`. The structure is as such:

```
{ Ninas section }

{ section break "Current Members" }

< loops through personnel/current >
// prints section of personnel pages that have `position` = "Postdoc

< loops through personnel/current >
// prints section of personnel pages that have `position` = "PhD Candidate"

< loops through personnel/current >
// prints section of personnel pages that have `position` = "PhD Student"

< loops through personnel/current >
// prints section of personnel pages that have `position` = "MS Student"

// more sections can be added. This way it preserves a natural "heirarchy" of postdoc>candidates>students

{ section break "Lab Alumni" }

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
