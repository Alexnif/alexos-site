# AlexOS public site

Static public landing page for `alexos.ru`.

It contains no application code, database connection, resident data, or API credentials.

## Public-site analytics

Yandex Metrica is loaded only after an explicit visitor choice on the public
content pages. The consent choice is stored in localStorage. The MAX mini-app
entry page and local-only qualification quiz are intentionally excluded. Keep
the privacy page in sync if analytics settings or collected data change.

## Qualification quiz

`quiz.html` is a browser-local training tool linked from the staff section.
`quiz-questions.js` contains the 196-question bank, the educational answer key, source links, and review flags. The bank was reviewed on 2026-10-19.
`quiz.js` provides training, a 100-question / 120-minute practice exam, the full bank, an answer reference, and disputed-question review. Sixteen flagged questions are excluded from scored practice; this is not the official GZhI answer key. Progress is stored only in localStorage (`alexos.mkd-quiz.v1`), and the quiz makes no network requests for answers.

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
