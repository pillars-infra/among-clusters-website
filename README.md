# Among Clusters Website

Source for **[amocls.org](https://amocls.org)**, the multilingual product site of
[Among Clusters](https://github.com/pillars-infra/among-clusters).
It explains the peering control plane, ConnecTool access contracts and Headlamp
inspection without publishing private cluster topology or credentials.

## Live pages

`scripts/build-live.mjs` copies the reviewed static pages into `_site/` and adds
pages generated from the product repository at build time:

| Path | Source |
| --- | --- |
| `/wiki/` | [among-clusters Wiki](https://github.com/pillars-infra/among-clusters/wiki), one crawlable page per Wiki page; until the Wiki is initialised, the reviewed `wiki/` directory of the product repository |
| `/community/` | Live public GitHub Discussions, commits, issues, organization projects and releases |
| `/sitemap.xml`, `/robots.txt`, `/CNAME`, `/live.json` | generated for the custom domain |

The `pages` workflow rebuilds and deploys on every push to `main`, every three
hours, on `workflow_dispatch` and on `repository_dispatch`
(`wiki-updated`, `discussions-updated`, `release-published`). Pull requests run
the same build and checks without deploying. All Markdown is rendered with raw
HTML escaped, and the build fails if generated pages contain private addresses
or key material, so the last good deployment stays live.

The browser reads the selected GitHub feed directly on demand. While visible it checks for updates after three minutes. Anonymous rate limits show a retry time when provided by GitHub. The original GitHub links remain available. Task pool markers are excluded. No GitHub credentials are sent.

## Header and footer

`shell/` holds the header, the footer and the product icons of the Pillars sites. They are
built files and are served from this domain, so the page needs no other host for them. Do
not edit them here. The source and the build are in
[brand-assets](https://github.com/biziops/brand-assets#header-and-footer-for-sites-of-other-brands):

```sh
node scripts/build-site-shell.mjs shells/pillars.json ../among-clusters-website/shell
```

`node scripts/check-shell.mjs _site` checks that they are unchanged and that no page takes
its header, footer, icons or links from elsewhere. The site build adds their version to
every address, so browsers pick up a new one at once.

## Domain

`amocls.org` (and `www.amocls.org`) are DNS-only CNAMEs to
`pillars-infra.github.io` in Cloudflare; GitHub Pages serves the custom domain
and issues its certificate. The Pages custom domain and HTTPS enforcement are
declared in `re8ch/service-backend` `operations/github-presence/presence.yaml`.

## Local build

```sh
node --test scripts/test-live.mjs
node scripts/build-live.mjs   # set GITHUB_TOKEN to avoid API rate limits
python3 -m http.server -d _site
```
