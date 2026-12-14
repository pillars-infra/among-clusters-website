# Among Clusters Website

Source for **[amocls.org](https://amocls.org)**, the bilingual product site of
[Among Clusters](https://github.com/pillars-infra/among-clusters).
It explains the peering control plane, ConnecTool access contracts and Headlamp
inspection without publishing private cluster topology or credentials.

## Live pages

`scripts/build-live.mjs` copies the reviewed static pages into `_site/` and adds
pages generated from the product repository at build time:

| Path | Source |
| --- | --- |
| `/wiki/` | [among-clusters Wiki](https://github.com/pillars-infra/among-clusters/wiki), one crawlable page per Wiki page; until the Wiki is initialised, the reviewed `wiki/` directory of the product repository |
| `/community/` | GitHub Discussions in public categories (Announcements, Q&A, Ideas, Show and tell, Polls) and the latest Releases |
| `/sitemap.xml`, `/robots.txt`, `/CNAME`, `/live.json` | generated for the custom domain |

The `pages` workflow rebuilds and deploys on every push to `main`, every three
hours, on `workflow_dispatch` and on `repository_dispatch`
(`wiki-updated`, `discussions-updated`, `release-published`). Pull requests run
the same build and checks without deploying. All Markdown is rendered with raw
HTML escaped, and the build fails if generated pages contain private addresses
or key material, so the last good deployment stays live.

Settings in `live.config.json`: product repository, domain, navigation and the
Discussion categories that may be shown. Internal agent task pools are excluded
by marker.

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
