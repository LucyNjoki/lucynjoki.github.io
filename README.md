<p align="center">
  <img src="_resources/LNN_hex_logo.png" width="160" alt="Lucy Njoki Njuki hex logo">
</p>

# lucynjoki.github.io

The source for my personal website: **[lucynjoki.github.io](https://lucynjoki.github.io)**

I'm Lucy Njoki Njuki, a Research Assistant in the THOR team at the University of Manchester, working with occupational health data. This site brings together my publications, talks, R teaching materials, stats comics, TidyTuesday charts and short R tips.

## What's on the site

| Page | What it shows | Content comes from |
|---|---|---|
| [Home](https://lucynjoki.github.io) | About me and what you'll find on the site | `index.qmd` |
| [Publications](https://lucynjoki.github.io/publications.html) | Journal articles and conference papers | `data/publications.yml` |
| [Talks](https://lucynjoki.github.io/talks.html) | Conference presentations, workshops and community talks | `data/talks.yml` |
| [Courses](https://lucynjoki.github.io/courses.html) | R and statistics training materials | `data/courses.yml` |
| [Fun R Things](https://lucynjoki.github.io/fun-r.html) | Small projects, experiments and creative coding | `data/fun_r.yml` |
| [Stats Comics](https://lucynjoki.github.io/comics.html) | Visual explanations of statistical ideas | `data/comics.yml` |
| [TidyTuesday](https://lucynjoki.github.io/tidytuesday.html) | My weekly charts from 2020 to now, and a roast of my 2020 self | `data/tidytuesday.yml` |
| [Microblogs](https://lucynjoki.github.io/microblogs.html) | Short posts with practical R tips | `data/microblogs.yml` |

## How it's built

- **[Quarto](https://quarto.org)** website, with R code in each page that turns the lists in `data/` into cards.
- **R packages:** yaml, htmltools, dplyr and purrr.
- **Look:** a burgundy, hot pink and black colour scheme in Georgia, set in `styles.css`, on top of the Bootstrap "cosmo" theme.
- **Hosting:** GitHub Pages, serving the rendered site from the `docs` folder on the `master` branch.

## Folder structure

```
├── _quarto.yml       Site settings: menu, logo, theme, output folder
├── styles.css        Colours, fonts and card styles
├── index.qmd         Home page (one .qmd file per page)
├── data/             Lists that fill the pages (publications, talks, charts...)
├── _resources/       Images: logo, comics, icons, TidyTuesday charts
└── docs/             The rendered website (made by Quarto, don't edit by hand)
```

## Adding something new

Most updates don't need any code: add an entry to the right list in `data/`, then render.

1. Put any image in `_resources/` (TidyTuesday charts go in `_resources/tidytuesday/`, as a full-size `.jpg` and a smaller `-thumb.jpg`).
2. Open the matching file in `data/`, copy an existing entry, paste it at the top and change the details. For example, a TidyTuesday chart:

   ```yaml
   - title: "Texas has the biggest no-kill gap in the US"
     year: 2026
     week: 49
     date: 2026-12-08
     dataset: "Shelter lifesaving by state"
     image: _resources/tidytuesday/2026-wk49-shelter-gap.jpg
     thumb: _resources/tidytuesday/2026-wk49-shelter-gap-thumb.jpg
     caption: "One sentence on what the chart shows."
     alt: "A description of the chart for screen readers."
     script: https://github.com/LucyNjoki/Tidy-Tuesday/blob/master/2026/wk49_shelter_lifesaving.R
     data: https://github.com/rfordatascience/tidytuesday/tree/main/data/2026/2026-12-08
   ```

3. Keep the spacing exactly like the other entries: YAML depends on it.

## Updating the live site

1. Open `lucynjokinjuki-website.Rproj` in RStudio.
2. Preview while you work:
   ```
   quarto preview
   ```
3. When you're happy, render the whole site into `docs/`:
   ```
   quarto render
   ```
4. Commit and push your changes, including the `docs` folder. You can also upload them on GitHub with **Add file → Upload files**.
5. GitHub Pages updates the site within a minute or two. Hard refresh with **Ctrl+Shift+R** to see it.

`docs/.nojekyll` must stay in the repo, or GitHub can drop Quarto's style files. If you change the Pages settings, check they still say **Deploy from a branch**, with branch `master` and folder `/docs`.

## Related repos

- [Tidy-Tuesday](https://github.com/LucyNjoki/Tidy-Tuesday): the code behind every chart on the TidyTuesday page.

## Contact

[LinkedIn](https://www.linkedin.com/in/lucy-njoki/) · [Bluesky](https://bsky.app/profile/njokinjuki.bsky.social) · [GitHub](https://github.com/LucyNjoki) · [Google Scholar](https://scholar.google.com/citations?user=R1SNin0AAAAJ&hl=en) · [ResearchGate](https://www.researchgate.net/profile/Lucy-Njuki)
