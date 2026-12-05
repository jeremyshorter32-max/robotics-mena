# Robotics MENA: notes for Claude

- **Backlog:** open development items live in `BACKLOG.md`. Keep it current: tick items off when they are done
  and add new ones when work is deferred ("add this to the backlog").
- **Launched 13 Nov 2026:** the owner removed the password with every open `BACKLOG.md` item deferred. If the site is ever
  made private again and the owner asks to relaunch, first list the open backlog items, grouped as they are there, and ask
  which ones to finish before the password comes off.
- Build: `PUBLIC_LAUNCH=true ./scripts/build-site.sh` (the live site has been public since 13 Nov 2026), serve with
  `python3 scripts/serve-site.py _site 8767`. Pages are `pages/*.html` + `src/logic.js` + `data/*.json`,
  assembled by `scripts/assemble.cjs`; shared pop-up in `partials/brief-modal.html`.
- Israeli companies and the Israeli flag must never appear on the site (enforced by
  `EXCLUDED_COUNTRIES` in the validator).
- **Social:** plan, voice and set-up in `social/` (start with `social/README.md`); agents are the `social-*` skills. Posts are drafted into
  `social/queue/<week>.json`, checked by `node scripts/social.mjs validate`, and approved in the admin portal. The agents never post, reply or follow.
- **Pull requests:** the owner merges every PR; agents never merge. Whenever you open a PR, give the owner a ready-to-paste Claude in Chrome
  prompt in a ```text block: open the PR URL, check "This branch has no conflicts with the base branch", click "Merge pull request" then
  "Confirm merge", wait for "Merged", don't delete the branch, and report back.
