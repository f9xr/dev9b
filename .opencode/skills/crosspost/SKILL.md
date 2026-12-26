---
name: crosspost
description: >
  Publish a Dev9b Hugo article to dev.to, Medium and AWS Builder Center.
  Use after a post passes publish-gate.ps1, or when asked to
  "cross-post", "syndicate", "publish everywhere", "post to dev.to",
  "make a Medium version" or "Builder Center version".
  One source file: content/post/<slug>/index.md.
---

# Cross-post a Dev9b article

One Hugo page bundle becomes three artifacts, because each destination disagrees
about tables, code blocks, cover images and markup.

| Destination | How it is delivered | What the tool writes |
|---|---|---|
| dev.to | REST API, draft first, live on publish | `.crosspost/<slug>/devto.md`, then publishes it |
| Medium | No API, paste HTML | `.crosspost/<slug>/medium.html` (tables become PNGs) |
| AWS Builder Center | No API, paste HTML, upload cover | `.crosspost/<slug>/builder.html`, title, description, tags |

## Commands

Run from the repository root:

```bash
python scripts/crosspost/crosspost.py build <slug>
python scripts/crosspost/crosspost.py publish <slug>      # dev.to live
python scripts/crosspost/crosspost.py publish <slug> --draft
python scripts/crosspost/crosspost.py latest              # newest post, all in
```

`publish` builds, checks that the cover URL is reachable, and creates or updates
the dev.to article under the organization in `.crosspost.json`.

## Check the generated HTML before pasting

Hugo already writes the deployment prefix into rendered paths (`/dev9b/p/...`).
The Medium and Builder HTML must add only the origin, never `site_url`, or every
internal link doubles the prefix (`https://f9xr.org/dev9b/dev9b/p/...`) and 404s.
`/yoprompts/`, `/pages/` and `/articles/` are root-site paths, not part of the
Dev9b project site, so they must resolve to `https://f9xr.org/yoprompts/...`,
`https://f9xr.org/pages/...` and `https://f9xr.org/articles/...` with no
`/dev9b` in front. The Hugo link render hook and the Markdown rewrite both keep
those paths at the domain root.

After `build`, run this from the repo root. Both counts must be zero:

```powershell
Get-ChildItem .crosspost -Recurse -Include medium.html,builder.html |
  ForEach-Object {
    $c = Get-Content $_.FullName -Raw
    "{0}: double={1} yoprompts_prefix={2}" -f $_.Name,
      ([regex]::Matches($c,'dev9b/dev9b')).Count,
      ([regex]::Matches($c,'dev9b/yoprompts')).Count
  }
```

Then spot-check the links. Every `f9xr.org` URL in the artifact should return
HTTP 200 before the HTML is pasted into Medium or Builder Center.

## Screenshots

The article's inline screenshots come from the page bundle, so the build does
not need a separate upload step.

- **dev.to** downloads each body image and rehosts it under `uploads/articles/`.
  After `publish`, open the article and confirm every screenshot is visible and
  its alt text survived. The images are no longer recognizable by filename,
  because dev.to re-encodes them, so check the alt text and count instead.
- **Medium** converts table images to PNG under `static/crosspost/<slug>/` and
  points at `raw.githubusercontent.com`. Those files must be committed and
  pushed before the HTML is pasted.
- **Builder Center** uses the same HTML and needs the cover uploaded by hand.

If the article has no inline screenshots, add them before crossposting rather
than shipping text-only to three platforms.

## Prerequisites

- The post passed `publish-gate.ps1`.
- `python -m pip install PyYAML Pillow`.
- Hugo is installed (the tool renders the Medium/Builder HTML from Hugo).
- A dev.to key in `$DEV_TO_API_KEY` or `~/.devto.key`. Never commit it.
- The article, cover and `static/crosspost/<slug>/` are committed and pushed
  before publishing, because dev.to and Medium fetch them by URL.

## After the command

1. **IndexNow:** immediately after the dev.to publish succeeds, submit the
   canonical article URL:

   ```bash
   python scripts/ping-indexnow.py <slug>
   ```

   This is required after every dev.to publish, even though the deploy workflow
   already pings all article URLs. `200`/`202` means accepted.
2. **Medium:** open https://medium.com/new-story, type the title, open
   `.crosspost/<slug>/medium.html` in a browser, copy all, paste, add topics.
3. **Builder Center:** new Article, paste title, description and
   `builder.html`, pick tags, upload the cover image.

## Rules

- Do not hand-write a Medium markdown file. Tables vanish and code flattens.
- Keep `published: false` in the dev.to source file. The payload flips it.
- No em dashes, no fake personal anecdotes, no invented numbers.
- The site post is canonical. Every syndicated copy should point back to it.
