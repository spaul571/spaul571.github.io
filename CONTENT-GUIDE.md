# Content Guide

How to add or edit anything on the site. All content lives in plain text files. You never need to touch HTML or CSS.

## The Golden Rule

Every section reads from a YAML file in `data/`:

| Want to change | Edit this file |
|---|---|
| Experience | `data/experience.yaml` |
| Education | `data/education.yaml` |
| Publications | `data/research.yaml` |
| Projects | `data/projects.yaml` |
| Awards | `data/achievements.yaml` |
| Design gallery links | `data/designs.yaml` |
| Biography (About Me text) | `content/_index.md` |
| Name, role, social links | `hugo.toml` (the `[params]` block) |
| Profile photo | replace `static/img/profile.png` |
| CV PDF | replace `static/files/Shrikanta_Paul_CV.pdf` |
| CV preview images | replace `static/img/resume-page-1.png`, `resume-page-2.png` and `resume-page-3.png`, one per CV page (click any page on the site to read it full size). Make them from the PDF with `pdftoppm -png -scale-to-x 1158 -scale-to-y 1638 static/files/Shrikanta_Paul_CV.pdf static/img/resume-page`. If the CV gains or loses a page, add or remove its `<img>` line in the CV section of `layouts/home.html` |

Entries appear on the page in the same order as in the file. Put the newest entry at the top.

## Publishing Changes

After editing, run these from the repo folder:

```powershell
git add -A
git commit -m "Describe what you changed"
git push
./deploy.ps1
```

The live site updates within about a minute. (`git push` saves your source; `deploy.ps1` rebuilds the site and publishes it.)

To preview locally before publishing: `hugo server`, then open http://localhost:1313/.

## Entry Templates

Copy, paste, fill in. Indentation matters in YAML — keep it exactly as shown (2 spaces).

### Publication (`data/research.yaml`)

```yaml
- title: Paper Title Here
  year: 2026
  type: Conference
  authors: A. Author, B. Author and <strong>S. Paul</strong>
  status: Published · IEEE Xplore
  venue: <em>Conference Name (ACRONYM)</em>, City, Country, 2026, pp. 1–6.
  doi: 10.1109/XXXXX.2026.XXXXXXX
  link: https://ieeexplore.ieee.org/document/XXXXXXX
```

- `year` groups the paper under a year heading (with an automatic count) and powers the Year filter.
- `type` powers the Type filter — use `Conference`, `Journal`, or any other label (e.g. `Book Chapter`, `Preprint`); filter buttons are generated automatically from whatever types exist.
- `authors`, `doi`, `link` are optional — leave them out for accepted-but-unpublished papers.
- `<strong>...</strong>` bolds your name; `<em>...</em>` italicises the venue.
- Numbering `[1] [2] ...` is automatic.

### Experience (`data/experience.yaml`)

```yaml
- title: Job or Role Title
  period: January 2027 – Present
  organization: Organization Name (extra detail if needed)
  points:
    - First responsibility or accomplishment.
    - Second one.
```

### Education (`data/education.yaml`)

```yaml
- degree: Ph.D. in Computer Science
  period: 2027 – Present
  institution: University Name, City
  detail: "Anything extra: CGPA, expected graduation, thesis topic"
```

### Project (`data/projects.yaml`)

```yaml
- name: Project Name
  subtitle: What it is in a few words
  image: img/projects/project-name.webp
  tag: Python • PyTorch • Streamlit
  description: One or two sentences about what it is and does.
  link: https://github.com/spaul571/project-name
  linkLabel: Source
  demo: https://spaul571.github.io/project-name/
```

- `link` is where the card goes when clicked. `linkLabel` is its button text: `Source` shows a GitHub icon, anything else (`Live Demo`, `Paper`, …) an arrow.
- `tag` lists the tools; each item between `•` becomes a small chip on the card.
- `subtitle`, `image` and `demo` are optional. `demo` adds a second "Live demo" button.
- `image` is the picture at the top of the card. Put it in `static/img/projects/`, 1200 × 750 pixels (16:10) so nothing gets cropped. A screenshot of the app works well.
- The older projects sit at the bottom of the file behind `#`, so they are not shown. Remove the `# ` in front of an entry's lines to bring it back.

### Award (`data/achievements.yaml`)

```yaml
- title: Award Name
  detail: One line about what it was for.
  year: Fall 2027
  link: files/Certificate-Name.pdf
  linkLabel: View certificate
  image: img/certificate-name.jpg
```

`link`, `linkLabel` and `image` are all optional.

`image` attaches a certificate to that award. A thumbnail pops up on the right of the row when a visitor hovers it, and clicking that thumbnail opens the certificate full size over the page. Clicking anywhere on the full-size view, or pressing Escape, closes it again. On phones and tablets, where there is no hover, the thumbnail sits inside the row instead and works the same way when tapped.

Put the picture in `static/img/` and keep it about 900–1200 pixels wide: big enough to look sharp full size, small enough to stay fast. Portrait and landscape certificates both work.

If your certificate is a PDF, convert it first:

```powershell
pdftoppm -jpeg -r 100 "Certificate.pdf" static/img/certificate-name
```

That writes `certificate-name-1.jpg` — rename it to drop the `-1`. If the scan comes out sideways or is much wider than 900 pixels, fix it with:

```powershell
python -c "from PIL import Image; im = Image.open('static/img/certificate-name.jpg').convert('RGB'); im = im.transpose(Image.ROTATE_270); w, h = im.size; im = im.resize((900, round(h*900/w)), Image.LANCZOS); im.save('static/img/certificate-name.jpg', quality=82, optimize=True)"
```

Drop the `.transpose(...)` part if the image is already the right way up. Use `ROTATE_90` instead if it turns the wrong way.

`link` and `linkLabel` add a visible "View certificate" button next to the award that opens a file — drop the PDF into `static/files/` and point `link` at it (path relative to `static/`). Leave both out if the hover preview is enough.

### Biography (`content/_index.md`)

Plain Markdown below the `---` block. `**bold**` for emphasis. Each paragraph becomes a paragraph on the page.

## Gotchas

- If a value contains a colon (`:`), wrap the whole value in double quotes: `detail: "CGPA: 3.94"`.
- Don't use tab characters in YAML files — spaces only.
- If the site fails to build after an edit, it's almost always broken YAML indentation. Run `hugo` in the repo folder to see the error line.
