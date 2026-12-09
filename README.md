# Growing Up Well — 100 Little Stories (single-file web app)

A responsive web app with **all 100 illustrated posters inside one file: `index.html`**. Open it on a phone, tablet or computer. No install, no internet, no account, no build step. It also works as a parent-education guide: describe a child-health or parenting concern and it suggests matching stories.

Series created by Dr Mamata Panda (MD).

## What you get

```text
index.html   ← the whole app, with all 100 posters embedded
README.md    ← this file
```

- **All 100 posters embedded**, one per story (1–100), no missing or duplicate posters. To keep the file under GitHub's 25 MB upload limit, posters are embedded as 1000-pixel-wide WebP copies (the original full-size files are not modified and remain in your own archive). Stories 4, 9, 60, 98 and 99 use the replacement posters supplied later.
- **Ask finder (parent guide):** type a concern in your own words, such as "my child does not like brushing teeth", "too much screen time" or "picky eater". The app suggests the stories to read and talk through together. It matches against story titles, the text printed on each poster and a built-in list of child-health and parenting topics.
- **Browse by topic:** Healthy habits, Feelings, Friends and kindness, Safety, Screens and online, Learning, Nature, Values, Family and change. Search by number or title also works.
- **Full-screen viewer:** Previous / Next, swipe, ← → and Esc, zoom, save poster, read aloud.
- **Direct links to a story:** `index.html#story-12`.
- **Phone and desktop friendly:** 2-column gallery on phones, up to 6+ columns on large screens; large tap targets; works in portrait and landscape; follows the device's light or dark mode; the page becomes usable while the posters are still downloading.
- **Private and offline:** no login, forms, analytics, cookies, storage or network calls. The Ask finder runs on the visitor's device; nothing typed is sent or saved.

### About the "AI" finder

It is a rule-based matcher, not a chatbot. It does not generate medical advice or answer clinical questions. It only points to stories. If the words typed suggest an emergency (for example breathing difficulty, choking, poisoning, seizure, self-harm or abuse), it shows an urgent notice telling the parent to contact emergency services instead of showing stories. To widen the matching, edit the `CON` list (topic words and story numbers) near the top of the script in `index.html`.

## Use it

**Quickest:** double-click `index.html` (or open it from your phone's Files app in Safari/Chrome).

**Share with others:** host the file on any static host.

| Option | How |
| --- | --- |
| GitHub Pages | Put `index.html` and `README.md` in a repository, then Settings → Pages → Deploy from branch → `main` / root. |
| Netlify Drop | Go to app.netlify.com/drop and drag in the folder. |
| Any web host | Upload `index.html`. |

> **File size:** `index.html` is about 22 MB, under the GitHub website upload limit of 25 MB, so you can upload it straight from the browser: Repository → Add file → Upload files → drag in `index.html` and `README.md` → Commit changes. Then Settings → Pages → Deploy from branch → `main` / root.

The first load of a 42 MB file takes a few seconds on mobile data. After it is cached, it opens quickly.

## Content notes

- Story 59's poster is titled *Nature Is My Classroom!*, so the app shows that title (the original story list had a different one).
- Read-aloud reads the title and a short learning prompt from the story list, not the full text printed on the poster.

## Read-aloud note

Read-aloud uses the voice built into the visitor's device or browser, so the voice varies. It reads the title and a short learning prompt from the original story list, not the full text printed on the poster. Safari, Chrome and Edge work best.

## Privacy and educational notice

Please do not type personal identifiers (child or family names, birth dates, addresses, phone numbers, schools, photos, passwords or medical records) into any page you host this on. The app does not collect or send data, but your hosting provider (for example GitHub) may keep ordinary access logs under its own policy. Speech services on a device may have their own privacy practices.

The stories are for general child education and positive life skills. They are not a substitute for advice from a parent, teacher, doctor or emergency service. In an emergency, call your local emergency number.

## Browser support

Current Safari (iOS/macOS), Chrome, Edge, Firefox and Samsung Internet. Posters use the WebP format, which all of these support.
