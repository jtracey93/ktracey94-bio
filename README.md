# Kate Tracey | Head of Geography

Personal CV built with [Hugo](https://gohugo.io/) and the [almeida-cv](https://github.com/ineesalmeida/almeida-cv) theme. GitHub Pages hosts the site at [kate.thetraceys.co.uk](https://kate.thetraceys.co.uk).

The **Back to top** link floats in the lower-right corner once you scroll past the header. On phones, it appears as an up arrow.

## Update the CV

You do not need to write code. All the words on the website live in one file, `content/_index.md`. You edit it in your web browser.

1. Sign in to GitHub, then open the [edit page](https://github.com/jtracey93/ktracey94-bio/edit/main/content/_index.md).
2. Change the words in the big box. The [writing guide](#writing-guide) below shows what to type.
3. Click **Preview** above the box to check how it reads. Preview shows headings, bullets and tables. It does not show the website colours or layout.
4. Click the green **Commit changes...** button at the top right. Leave **Commit directly to the main branch** selected. Click **Commit changes**.
5. Wait about one minute. Open the [Actions page](https://github.com/jtracey93/ktracey94-bio/actions). A green tick means the website is updated. Press **Ctrl+F5** on the website to see the change.

The repository is public. Anyone can read this file, including the hidden notes. Do not write pupil names, referee contact details or other private information anywhere in it.

### If you see a red cross

Nothing is lost and the website stays as it was. GitHub also sends you an email.

1. On the [Actions page](https://github.com/jtracey93/ktracey94-bio/actions), click the run with the red cross.
2. Click **build**, then **Run hugo --minify**.
3. Find the line that starts with `ERROR`. It says what is wrong, for example: `unknown section heading "## About me"`.
4. Fix that line in the edit page and commit again.

If you are stuck, send the `ERROR` line to Jack.

## Writing guide

| You want | You type |
|----------|----------|
| **Bold** | `**bold**` |
| *Italic* | `*italic*` |
| A link | `[the words to click](https://the-address.com)` |
| An email link | `[kate@example.com](mailto:kate@example.com)` |
| A new line in Profile or Highlights | Press Enter once |
| A new paragraph in Profile or Highlights | Leave one empty line |
| A bullet | `- ` (a dash and a space), then the text, one bullet per line |
| A hidden note | `<!-- your note -->` (it never shows on the website) |

Each section starts with a `##` heading. **Do not rename the headings.** The website looks for these exact names:

`Contact`, `Profile`, `Highlights`, `Experience`, `Education`, `Certifications`, `Skills`, `Languages`, `Interests`, `References`

To hide a section, delete it, including its heading. To change the browser tab title, ask Jack.

### What each section looks like

**Name, tagline and photo** at the top of the file:

```markdown
# Kate Tracey

Values-Driven, Person-Centred Leader | Innovative Resource Developer

![Kate Tracey](/img/avatar.jpg)
```

**Contact** is a table. Add a row by copying a row. The first column is the icon (see [Icons](#icons)).

```markdown
| Icon | Details |
|------|---------|
| envelope | [kate@example.com](mailto:kate@example.com) |
| map-marker-alt | Burgess Hill, West Sussex, UK |
```

**Profile** is normal paragraphs. Leave an empty line between paragraphs.

**Highlights** have a `###` heading, then a paragraph. Type `|` and an icon name at the end of the heading. To add a highlight, copy a whole block.

```markdown
### Measurable Performance Improvement | chart-line

Delivered sustained improvements in departmental outcomes.
```

**Experience** has one `###` heading per employer, with the place after a `|`. Each job under it has a `####` heading, with the dates after a `|`, then bullets. To add a job, copy a `####` block. To add an employer, copy a whole `###` block with its jobs.

```markdown
### Blatchington Mill School | Brighton and Hove, UK

#### Head of Geography | April 2021 to present

- Led a curriculum redesign.
- Recruited a team of three.
```

*Optional.* To show small skill badges under a job, add a line that starts with `Badges:` after the bullets. Leave an empty line before it. Separate the badges with commas.

```markdown
Badges: Timetabling, Data analysis, Coaching
```

**Education** is a table. Add a row by copying a row. Leave **Details** empty if you have nothing to add.

```markdown
| Course | Institution | Dates | Details |
|--------|-------------|-------|---------|
| PGCE in Secondary Geography | University of Brighton | September 2015 to July 2016 | |
```

**Skills** have a `###` heading for each group, then bullets.

```markdown
### Decision-making

- Weighing up different views
```

**Languages** is a table with two columns: `Language` and `Level`.

**Certifications**, **Interests** and **References** are bullet lists. References should say how to ask for a reference. Do not publish referee names or contact details.

*Optional.* To add links to online transcripts or certificates, put a table above the Certifications bullets. Each row has an icon, the link text and the web address.

```markdown
| Icon | Link title | URL |
|------|------------|-----|
| certificate | Online transcript | https://example.com/transcript |
```

### Tables

- Keep the `|` at the start and end of every line. You can leave a cell empty.
- The column names in the first row are only labels for you. The website reads the columns by position, so keep the column order.
- To show a `|` inside a table cell, type `\|`.

### Updating the photo

Open the [`static/img` folder](https://github.com/jtracey93/ktracey94-bio/tree/main/static/img). Click **Add file**, then **Upload files**. Drop in a JPG called `avatar.jpg`. It replaces the old photo. Click **Commit changes**.

## Icons

The site uses **Font Awesome 5.15.3 Free** (loaded via CDN). Icons appear in three places:

| Location | Where you set it |
|----------|------------------|
| Contact links (header) | First column of the **Contact** table |
| Highlights section | After the `\|` in each Highlights heading |
| Transcript links (optional) | First column of the **Certifications** table |

You can write an icon in either form:

- **Short name.** `lightbulb` gives a solid icon (`fas fa-lightbulb`). `fa-lightbulb` also works.
- **Full class.** Use this for outline or brand icons, for example `fab fa-linkedin-in`.

| Prefix | Style | Example |
|--------|-------|---------|
| `fas`  | Solid | `fas fa-envelope` |
| `far`  | Regular (outline) | `far fa-envelope` |
| `fab`  | Brands | `fab fa-linkedin-in` |

Browse the free icons at [fontawesome.com/v5/search?m=free](https://fontawesome.com/v5/search?m=free). Click an icon to see its class name, for example `fas fa-users`. Brand icons (social media logos) always need the full class with `fab`.

Leave the icon empty in a Highlights heading to show no icon.

## Developer notes

### Prerequisites

- **Hugo Extended** v0.157.0+ ([installation guide](https://gohugo.io/installation/))
  - Windows: `winget install Hugo.Hugo.Extended`
  - macOS: `brew install hugo`

Hugo Extended is required for SCSS compilation.

### Local development

```sh
hugo server
```

Open [http://localhost:1313](http://localhost:1313) to preview the site. Hugo watches for file changes and reloads the browser automatically.

Hugo builds the CV at `/` from `content/_index.md` using `layouts/index.html`. The site serves [Lexend](https://fonts.google.com/specimen/Lexend) from `static/fonts/lexend-latin.woff2`. Keep the [copyright notice and SIL Open Font License](static/fonts/OFL.txt) with the font.

### How the content is read

`content/_index.md` is plain markdown. The partials in `layouts/partials/cv/` turn it into the same data structure the theme used to read from `data/content.yaml`, so the theme partials are unchanged.

| File | Job |
|------|-----|
| `data.html` | Strips `<!-- comments -->`, splits on `##` headings, builds the data for each section, fails the build on an unknown heading or a missing `# Name` |
| `blocks.html` | Splits text on `###` or `####` headings. `Title \| extra` gives the title and the extra detail (place, dates or icon) |
| `table.html` | Reads a markdown table by column position. Each cell supports inline markdown. `\|` is a literal pipe. Returns the rendered cells and the raw text (used for URLs) |
| `bullets.html` | Reads `- ` and `* ` bullet lines. Nested bullets are flattened |
| `icon.html` | Turns `lightbulb` into `fas fa-lightbulb`. Values with a space are used as written |

Optional, and not used on this site yet: a `Badges:` line under a job (`Badges` in the theme) and a transcript table under Certifications (`DiplomaLinks`). The same parser runs on [jtracey93/bio](https://github.com/jtracey93/bio).

Not supported (the old YAML supported them but nothing used them): `Class`, and reference `Relation` and `Contacts`. Text under the `## Highlights`, `## Experience` or `## Skills` heading but before its first `###` heading is ignored.

The browser tab title comes from `title` in `config.toml`. Link previews use the first 200 characters of the Profile.

### Parser check

`tests/content/_index.md` is a fixture with awkward input (escaped pipes, short rows, three icon forms, several paragraphs). The CI workflow builds it and checks the output. To run the same build locally:

```sh
hugo --minify --contentDir tests/content --destination /tmp/parser-check
```

### Build validation

```sh
hugo --minify
```

This compiles the site into the `public/` directory. A zero exit code confirms the build is valid.

## Deployment

Deployment is fully automated via GitHub Actions. When a change reaches `main` (a direct commit from the web editor, or a merged pull request), the workflow:

1. Checks out the repository
2. Installs Hugo Extended
3. Runs `hugo --minify`
4. Deploys the built site to GitHub Pages

If the build fails, nothing is deployed and the live site stays as it was. No manual deployment steps are needed. A `workflow_dispatch` trigger is also available for manual re-deployment. Pull requests run a build check and the parser check.

## Export to PDF

Select **Print or save CV**, or press **Ctrl+P** (**Cmd+P** on macOS). Choose a printer or **Save as PDF** in the print dialog.

`assets/scss/_print.scss` formats the full CV for A4 pages using Lexend. Printing includes all details, even when they are closed on screen.
