# AlexOS public site

Static public landing page for `alexos.ru`.

It contains no application code, database connection, resident data, or API credentials.

## Seasonal Styling

`new-year.css` adds a seasonal accent to the public site headers and the winter
hero on the homepage. The original hero and shared stylesheet stay in place.
To switch back, remove the `new-year.css` links and restore the homepage hero
preload to `assets/alexos-hero-future.png`. The seasonal greeting stays hidden
without the stylesheet. The MAX mini-app entry is not themed.

## Public-site analytics

Yandex Metrica is loaded only after an explicit visitor choice on the public
content pages. The consent choice is stored in localStorage. The MAX mini-app
entry page and local-only qualification quiz are intentionally excluded. Keep
the privacy page in sync if analytics settings or collected data change.

## Qualification quiz

`quiz.html` is a browser-local training tool linked from the staff section.
`quiz-questions.js` contains 196 questions. On 2026-12-01 all answers were compared by option text with https://roskvartal.ru/licensing/test. Changed keys: 41, 45, 68, 79, 80, 103, 120, 139, 146. This is a training key, not the official GZhI key.
`quiz.js` samples the full bank for a 100-question / 120-minute practice exam. Review flags select the reading list, not scoring exclusions. Progress stays in localStorage; a key revision invalidates attempts from the previous revision. No network request is needed to score answers.

Open with a static web server, for example `python3 -m http.server 8000`, then visit `/quiz.html`. No build step or package installation is required. GitHub Pages serves the repository root.

## Public Milestones

Maintain `updates.html` as a short history of major milestones, newest first
(Asia/Novokuznetsk), not a daily changelog. Publish meaningful module launches,
complete user workflows and completed transitions between systems. Routine fixes,
tests, driver work, incident recovery and individual reconciliations are not news.
Do not add empty-day entries or require next-day plans. Update milestone navigation
alongside each entry and expand an existing milestone instead of repeating it.
The daily records removed in the November 30 editorial revision remain in Git.
Only verified deployed results belong in completed milestones; clearly label
pilots, preparation and future directions. Do not invent releases or present
payment preparation as enabled payment acceptance. Announce retirement of the
old accounting exchange only after confirmed completion.
Publish no personal records, account numbers, financial totals, credentials,
private addresses or operational logs. Keep the homepage history link compact.
Before publishing, check page links, mobile layout and the existing resident guide.
