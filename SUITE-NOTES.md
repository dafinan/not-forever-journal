# Notes for building more tools in this suite

Read this before building a sibling tool. It records the look and the lessons from Not Forever
so a new tool matches it without rediscovering them. `index.html` is the working reference.

## Look and feel

- **Fonts** (Google Fonts): Cormorant Garamond for titles and prompts, weight 500, with one word
  of the title in italic ("Not *Forever*"). DM Sans for body text, labels and buttons.
- **Colors**: cream `#ECEADB` page background, paper `#F6F4EA` cards and fields, oxblood `#642503`
  text and primary buttons, soft ink `#8A5A45` secondary text, line `#D9D4BF` borders,
  terracotta `#C08B6E` as a small accent only (under 10%).
- **Shapes**: pill buttons (full width, 15px padding), cards with 16px radius and a 1px line border,
  small uppercase letter-spaced labels above sections.
- **Voice**: plain, warm, first person from Dafina, short sentences. Sentence case everywhere.
- **Layout**: single column, 560px max width, built for a phone first. Light theme only.
- Copy the `:root` variables and the base CSS from `index.html` rather than restyling.

## How it is built

- One static `index.html` with inline CSS and plain JavaScript. No framework, no build step.
- Data is stored only on the person's device in `localStorage`, under a key unique to the tool.
  Nothing is sent to a server. Include "Save a backup" and "Restore a backup" (JSON file).
- Text people type is put on the page with `textContent`, never as HTML.
- `manifest.json` and `icon.png` make it installable to the Home Screen.
- A small "Version N" label in the footer. Raise it on every release so a tester can confirm
  which version their phone is showing.

## Hosting and releasing

- Hosted on GitHub Pages from the `main` branch of a public repository.
- Turning Pages on is a manual step for the owner: repository Settings, Pages, deploy from
  `main`, `/ (root)`.
- After a push, the live site takes about a minute to update, and a phone can show the old
  version for up to ten minutes. Close and reopen the Home Screen app to pick up a release.
- An empty `.nojekyll` file is in the repository root so files are served as they are.

## iPhone lessons learned the hard way

- People must use Safari's "Add to Home Screen", or iPhone may clear the saved data after about
  a week without a visit. The app shows these steps until it is opened from the Home Screen.
  Links opened inside Messages or an email app often lack that option.
- The Home Screen app and Safari keep separate storage. A link that opens Safari cannot see
  what the Home Screen app saved, so do not rely on deep links back into saved data.
- The share sheet does not offer Calendar for a calendar file. What works is navigating to a
  real `.ics` file hosted on the site (see the `ics/` folder, one file per start date).
  Those files currently cover start dates through 2029-12-31.
- A website cannot add to the Reminders app. That needs an Apple Shortcut each person installs.
- The share sheet is fine for sharing the app's link (`navigator.share` with a URL).
- Android and desktop browsers can open the same link, but install steps and the Calendar step
  have not been tested there.
