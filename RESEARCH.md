# Research section (malqadi.com/research)

Lives in the same repo as the portfolio. GitHub Pages runs Jekyll on every push:
`index.html` has no front matter, so it is copied unchanged; Markdown issues in
`_posts/` are turned into pages under `/research/`.

## Add to the repo (one time)

1. Copy everything from this folder into the root of `maqmood.github.io`
   (it replaces `index.html`; the only change there is the blue Research button).
2. Put your Buttondown username in `_config.yml`.
3. Commit and push. Check Settings → Pages → Source is "Deploy from a branch" (`main`, root).
4. Visit malqadi.com/research. It shows an empty list until the first issue is published.
5. Optional cleanup: `.claude/settings.local.json` is currently public in the repo.
   The new `.gitignore` stops future commits; remove the existing copy with
   `git rm --cached .claude/settings.local.json`.

## Publish an issue

1. Copy `_drafts/issue-template.md` to `_posts/YYYY-MM-DD-short-title.md`.
2. Fill in the front matter (title, ticker, summary, claims, sources) and the body.
3. Commit. It appears at `malqadi.com/research/YYYY/MM/short-title/` and on the
   Research list within about a minute.
4. Email it: paste the body (without the `---` front matter) into Buttondown with a link to the web page.

## Charts

- Save PNGs in `assets/research/charts/` and use the `<figure class="chart">` block.
  PNGs work on the web and in email.
- Interactive charts: list the library under `scripts:` in the front matter and add a
  `<canvas>` plus a short `<script>` in the body. Web only; email uses the PNG.
- `example.png` is a blank placeholder. Delete it once you have real charts.

## Notes

- The repo is public, so committed drafts are visible on GitHub. Keep unfinished issues
  local; commit only finished ones to `_posts/`.
- `/research/` is hidden from search engines (`robots.txt` and a `noindex` tag);
  the portfolio stays searchable.
- Update a claim's `status` (`open`, `right`, `wrong`, `partly`) in the old issue when
  results come out; the box colour follows.
