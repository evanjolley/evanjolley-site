# evanjolley.com

Evan's personal portfolio site. It is one self contained `index.html` of about 13 MB with every image, video and the resume PDF inlined as base64 data URIs, served by GitHub Pages from `main` with the custom domain in `CNAME`.

Read **docs/STATUS.md** first. Update it at the end of any session that changes the status.

## Hard rules
- This repo is PUBLIC. Never commit anything private, including the unredacted resume, a phone number, credentials or notes about other people.
- The resume PDF inside the page is the redacted one, with no phone number. Keep it that way.
- Prose on the site is in Evan's voice. No colons or dashes in sentences, no AI cadence, and never invent numbers or claims.
- Batch edits into one commit. Every push redeploys Pages.

## How to edit and deploy
1. Edit `index.html` directly. The template and loose assets it was built from were never committed, so the file in this repo is the only source.
2. `git push` to `main`. GitHub Pages redeploys in about 30 seconds.
3. Check https://evanjolley.com in a browser.

To look at the page locally, run `python3 -m http.server` in the repo and open `http://localhost:8000`. Opening the file directly also works because nothing is fetched.

## How the page is built
A minimal header with the name and Resume, LinkedIn and Email pills, then a square grid of roles. Each tile routes to a hash based detail page with links, a prose writeup and a lightbox gallery. The Resume pill opens the embedded PDF in a new tab through a blob URL, and the Email pill opens Gmail compose.

## Where things live
| What | Where |
|---|---|
| Repo | https://github.com/evanjolley/evanjolley-site (public) |
| The whole site | `index.html` |
| Privacy policy for the nofun iPhone app | `nofun/privacy/index.html`, served at https://evanjolley.com/nofun/privacy/ |
| Domain | registered at GoDaddy. Apex points at the GitHub Pages A and AAAA records, `www` is a CNAME to evanjolley.github.io |
| HTTPS | enforced in the repo's Pages settings |

## Gotchas
- If the HTTPS certificate ever stalls, detach and reattach the custom domain through the Pages API (`gh api -X PUT repos/evanjolley/evanjolley-site/pages` with an empty `cname`, then set it again). That fixed it in Aug 2026.
- The file is too large for most editors and for reading whole into an agent's context. Find the part to change with `grep -n` and edit around it.
- A separate user site at evanjolley.github.io is an unrelated old class page. Leave it alone.

## End of every session
Update docs/STATUS.md, commit with explicit pathspecs and push.
