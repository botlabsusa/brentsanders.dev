# brentsanders.dev

Personal portfolio for [Brent Sanders](https://brentsanders.dev/), meant to go live later on GitHub Pages with the custom domain `brentsanders.dev`.

This folder is a **local preview only**. No GitHub repository has been created, and DNS has not been changed.

## What’s on the page

A single static page: a short bio and project cards for Botlabs Bench, CachyOS Benchmark, GPO Benchmark, botlabsusa.com, Set Gamer Free, and a Coming soon card for Legend of Spark.

Contact is [support@botlabsusa.com](mailto:support@botlabsusa.com). Profile links are [github.com/botlabsusa](https://github.com/botlabsusa) and [botlabsusa.com](https://botlabsusa.com/).

Copy is taken from the public GitHub API and the live project pages. Set Gamer Free has no public GitHub repository, so that card links only to the site. Legend of Spark has no links.

## Preview locally

There is no build step. From this folder:

```bash
python3 -m http.server 8080
```

Then open http://127.0.0.1:8080/

Review screenshots (not part of the public page layout) are in `preview/`. The two sizes asked for are dark-mode viewport shots:

- `preview/phone-390x844.png` (390×844)
- `preview/desktop-1440x900.png` (1440×900)

Light-mode versions of the same viewports, plus cropped full-page shots of both themes, are also in that folder. Most operating systems request the light theme, so both are worth checking. You can leave the `preview/` folder out of the public repo.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The page |
| `styles.css` | Styles. System fonts only; no CDNs or trackers |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Icons |
| `og.png` | Open Graph image (1200×630) |
| `CNAME` | GitHub Pages custom domain: `brentsanders.dev` |

## Later, when this is approved to publish

1. Create a public repository under `botlabsusa` and add these site files (you can leave `preview/` out of the repo).
2. Enable GitHub Pages from the repository root.
3. Ask GoDaddy Manager to point the domain at GitHub Pages:
   - Apex `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` `CNAME` to `botlabsusa.github.io`
   - Leave the existing ImprovMX `MX` and SPF `TXT` records in place

Do not publish or change DNS until the preview is approved.
