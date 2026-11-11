## Word of caution
Unless you're confident about your understanding of the website structure, you typically won't need/want to modify any of the `_index.md` files.

## Spot-Fixes
For smaller edits, it would be simple to edit the repo directly (e.g. be logged into GitHub and press the `.` key on the repo).
That's a short-cut for using VScode online in a repository. You could achieve the same by replacing the `github.com` part of the
URL with `github.dev`. For more involved editing, the preferred way to edit this website would be making changes and viewing the live edits using
`zola` on your system. 

## Local Editing
For significant edits or making modifications with live-reloads (without accidentally breaking the live website), you should
install Zola and clone this repo:

### 1. Install zola
#### macOS
```bash
brew install zola
```
#### Windows
```shell
winget install getzola.zola
```
#### Linux
See the [official installation instructions](https://www.getzola.org/documentation/getting-started/installation/) for
the command that would work for your OS.

### 2. Clone this repo
This requires `git` to be installed on your machine
```bash
git clone --recursive https://github.com/therkildsen-lab/therkildsen-lab.github.io.git
```
The `--recursive` part is **critical** so that it also includes the theme/template.

### 3. Live-view
You can live-view changes with a locally-served site via
```bash
cd therkildsen-lab.github.io
zola serve
```