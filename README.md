![Daniel Weiyu Chen — Research, publications and updates](.github/cover.svg)

<p align="center">
  <a href="https://maverickd07.github.io/"><strong>Visit the site ↗</strong></a> &nbsp; · &nbsp;
  <a href="_pages/about.md">Biography</a> &nbsp; · &nbsp;
  <a href="_bibliography/papers.bib">Bibliography</a> &nbsp; · &nbsp;
  <a href="_news/">News</a>
</p>

**[Daniel Weiyu Chen](https://maverickd07.github.io/)** · Academic homepage

This repository powers my personal site. The homepage brings together my research, recent updates and publications. The links below point to the source files behind each section.

## Site guide

| Section      | Source                                                                               |
| :----------- | :----------------------------------------------------------------------------------- |
| Introduction | [Biography](_pages/about.md) · [Profile photo](assets/img/prof_pic.jpg)              |
| Research     | [Bibliography](_bibliography/papers.bib) · [CV](assets/pdf/Daniel_Weiyu_Chen_CV.pdf) |
| Updates      | [Dated news entries](_news/)                                                         |
| Profiles     | [Social links](_data/socials.yml)                                                    |

When updating the site:

- Replace the photo and optionally add its description in [the About page](_pages/about.md) under `profile.image_alt`.
- For the preprint, replace the draft BibTeX, add the final `arxiv` and `pdf` fields, and keep `selected = {true}` to feature it on About.
- After uploading the final CV, change the link label on [the CV page](_pages/cv.md) to “Open CV (PDF)”.
- To show the Google Scholar icon, uncomment `scholar_userid` in [the social links](_data/socials.yml) and enter your profile ID.

<details>
<summary><strong>Build and publication</strong></summary>

The site uses [al-folio](https://github.com/alshedivat/al-folio) and Jekyll. The [deployment workflow](.github/workflows/deploy.yml) builds the source on `main` and publishes it to `gh-pages`. GitHub Pages serves the static site from the root of that branch with a `.nojekyll` marker.

</details>
