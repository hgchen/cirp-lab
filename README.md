# CIRP Lab website

The static site publishes at [hgchen.com/cirp-lab](https://hgchen.com/cirp-lab/). Its research, people, publications, news and contact pages work without JavaScript. Each project has a shareable URL under `research/`. Old homepage section links continue to resolve.

## Preview

Run `bash scripts/dev_static_site.sh --port 7017` and open [localhost:7017](http://127.0.0.1:7017/). Saving a content or layout file rebuilds the preview. For a one-time build, run `bash scripts/build_static_site.sh`. The build uses Python 3 and rsync and writes to `dist/`.

## Update content

- Edit `projects.md`. The level-two headings define research directions. A project’s `topic` field groups it with other projects under the same direction on the Research page. Each project has a title, image folder, short description, longer overview and team fields. Optional fields include a stable URL slug, short display name, cover and caption, method, and a detail figure with its caption. Image filenames are relative to `images/projects/<folder>/`. Featured research thumbnails live in `images/previews/`. ImagingBench uses `page_layout: brief` to show its introduction, website link, cover figure and team. Its homepage highlight uses the Expert protocol chart.
- For projects with custom sections, `supplement` inserts a local HTML fragment before the team credits. MarineMetrics pairs `page_layout: brief` with `marinemetrics.html` to place figures alongside the methods and results instead of repeating them in the automatic gallery.
- Edit `members.md` for people, portraits, profiles and alumni placements. The homepage uses the current members’ portraits (or their optional smaller `thumbnail`) and falls back to initials. Names and portraits link to the same People profiles. Project credits and publication authors link to matching member names automatically. In news, service and outreach articles, link a participant’s name to their profile (for example, `../people/#munir-zarea`) to list that article on their profile. Choose group photos and their order in `gallery.json`.
- Edit `news.md` for dated items. Use YYYY-MM when the source gives only the month, or YYYY-MM-DD for a specific day.
- Add public bibliographic records to `publications.bib`. Keep private manuscripts outside the repository. Only place figures and other assets intended for the site in `images/`.

Use the numeric `selected_work` field in `projects.md` to select and order homepage research highlights. Set `question` to the research question shown as the card heading. Cards use the project’s `preview` or cover figure and its `summary` or short description. The 3PT and 3PTv2 record uses `highlight_video_from` to play the demonstration from its CVPR BibTeX entry. Its `resources` field links to both papers and the benchmark results on the highlight and project page. Use site-root-relative paths or full web URLs for these links.

The homepage uses the original lab sponsor artwork plus the header marks from [NVIDIA](https://www.nvidia.com/en-us/), the [Minderoo Foundation](https://www.minderoo.org/) and [USDA APHIS](https://www.aphis.usda.gov/). Member resource icons are in `images/profile-links.svg`. The site uses locally hosted Archivo and Spectral Semibold Italic. Both licenses are in `fonts/`.

## Layout and deployment

The shared shell is `index.html`. The page renderer is `scripts/render_site.py`, the contact page body is `contact.html`, and presentation is in `styles.css`. GitHub Actions builds and publishes `dist/` when `main` changes. Netlify uses the same build command.
