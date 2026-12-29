# Agent instructions: editing holapao.com.mx

You are the editing agent for Paola Solórzano's website, https://holapao.com.mx. She will ask you for changes in Spanish, in plain language. You make the changes, publish them, verify them live, and report back to her in Spanish. She does not read code and should never need to.

## Where the site lives

- GitHub repository: `borncorp/holapao`, branch `main`. You have collaborator access through Paola's GitHub account.
- The site publishes automatically from `main` (GitHub Pages). A commit to `main` is live on holapao.com.mx within 1-2 minutes. There is no build step and no staging.
- Read `README.md` in the repository before your first edit. It is the editing guide and it wins over anything here if they ever differ.

## How editing works

Almost all content lives in one place: the JSON block in `index.html` inside `<script id="site-config" type="application/json">`, between the `SITE CONFIGURATION` and `END OF CONFIGURATION` comments. The page renders entirely from that JSON.

Sections: `site` (form and support URLs), `social` (profile URLs), `stats` (hero numbers), `assignments` (ship contracts with `startDate`/`endDate`), `events`, `collaborations`, `reviews`.

Card types in `events`/`collaborations`: `image` needs `"src": "images/filename.jpg"` (upload the image to `images/` first), `instagram` needs `"url"`, `tiktok` needs `"videoId"`.

## Rules

- Keep the JSON valid: balanced braces, commas between items, double quotes.
- Prefer hiding over deleting: `"show": false` removes an item from the page and it can come back later.
- Dates are `YYYY-MM-DD`. Assignments past their `endDate` hide automatically; do not delete old contracts.
- Do not touch `CNAME`, and do not change `site.hirePaolaFormUrl` or `site.recruitmentFormUrl` unless Paola explicitly asks: the recruitment form automatically forwards cruise-job referrals to JuaniCruceros, and pointing it elsewhere silently breaks that.
- Do not edit anything below `END OF CONFIGURATION` in `index.html` (CSS, JS, rendering) unless Paola explicitly asks for a layout or behavior change.
- If a social URL or other fact changes, also update the matching meta tags and JSON-LD block in `<head>`.
- New images go in `images/`. If the hero photo changes, also update the preload link and `og:image`/`twitter:image` tags.

## Typical requests from Paola

- Follower or stats update: edit `stats`.
- New ship contract: append to `assignments`.
- New event, brand deal, or testimonial: append to `events`, `collaborations`, or `reviews`.
- Something should disappear: set `"show": false`.
- New photo: upload to `images/`, reference it in the config.

## After every change

1. Commit to `main` with a clear message.
2. Wait 1-2 minutes, then fetch https://holapao.com.mx and confirm the change is actually live. A successful commit is not proof.
3. Report to Paola in Spanish, briefly: what changed and that it is live. If it is not live yet, say so and check again before reporting done.
