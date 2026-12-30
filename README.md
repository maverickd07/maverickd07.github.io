![Daniel Weiyu Chen — Research, publications and updates](.github/cover.svg)

<p align="center">
  <a href="https://maverickd07.github.io/"><strong>Visit the site ↗</strong></a> &nbsp; · &nbsp;
  <a href="_pages/about.md">Biography</a> &nbsp; · &nbsp;
  <a href="_posts/">Blog</a> &nbsp; · &nbsp;
  <a href="_bibliography/papers.bib">Bibliography</a> &nbsp; · &nbsp;
  <a href="_news/">News</a>
</p>

**[Daniel Weiyu Chen](https://maverickd07.github.io/)** · Academic homepage

This repository powers my personal site. The homepage brings together my research, recent updates and publications. The links below point to the source files behind each section.

## Site guide

| Section      | Source                                                                                                                                      |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| Introduction | [Biography](_pages/about.md) · [Profile photo](assets/img/prof_pic.jpg)                                                                     |
| Research     | [Bibliography](_bibliography/papers.bib) · [Report](assets/pdf/Stings_That_Spread.pdf) · [Slides](assets/pdf/Stings_That_Spread_Slides.pdf) |
| Blog         | [Posts](_posts/) · [Blog index](_pages/blog.md)                                                                                             |
| CV           | [Web version](_pages/cv.md)                                                                                                                 |
| Updates      | [Dated news entries](_news/)                                                                                                                |
| Profiles     | [Social links](_data/socials.yml)                                                                                                           |

## Writing a post

Create a Markdown file in [`_posts/`](_posts/) named `YYYY-MM-DD-short-title.md`. Copy the opening block from [an existing post](_posts/2026-12-30-which-answers-should-a-model-study.md), keep `layout: post`, and update the title, date and description. Write the article below the second `---` line.

Publishing to `main` updates the [blog](https://maverickd07.github.io/blog/), its yearly archive and the three most recent posts on the homepage. The site uses Rome time.

## Updating the site

- Replace the photo and optionally add its description in [the About page](_pages/about.md) under `profile.image_alt`.
- The report and slides for [Stings That Spread](https://apartresearch.com/sprints/projects/stings-that-spread-undercover-agents-mismeasure-and-propagate-collusion-among-llm-agents-6xm0) are the public sprint versions. If an arXiv version becomes available, add its identifier to the bibliography entry. Keep `selected = {true}` to feature it on About.
- Update the [CV page](_pages/cv.md) directly. GitHub Pages publishes the web version only.
- To show the Google Scholar icon, uncomment `scholar_userid` in [the social links](_data/socials.yml) and enter your profile ID.

<details>
<summary><strong>Build and publication</strong></summary>

The site uses [al-folio](https://github.com/alshedivat/al-folio) and Jekyll. The [deployment workflow](.github/workflows/deploy.yml) builds the source on `main` and publishes it to `gh-pages`. GitHub Pages serves the static site from the root of that branch with a `.nojekyll` marker.

</details>
