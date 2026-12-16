# michaelconan.github.io

My personal site, developed using Jekyll / Ruby and GitHub Pages. It is a place to share updates on life, travel, family, and the occasional tech deep-dive — work-specific writing lives on [Substack](https://consultthedata.substack.com) instead.

Live site: https://michaelconan.github.io

## Tech Stack

- **Jekyll** built through the [`github-pages`](https://github.com/github/pages-gem) gem, so the site renders the same locally as it does in production
- **Cayman** theme, pulled in remotely (`pages-themes/cayman@v0.2.0`) and extended with a custom stylesheet rather than forked
- **Plugins**: `jekyll-remote-theme`, `jekyll-feed` (RSS), and `jekyll-redirect-from` (keeps old URLs working)
- **GitHub Pages** serving the `docs/` directory from the `gh-pages` branch
- **Google Apps Script** for email subscriptions (see [Subscription Mechanism](#subscription-mechanism))

## Project Structure

```
docs/                     Jekyll site root, served by GitHub Pages
  _posts/                 Published posts (YYYY-MM-DD-slug.md)
  _drafts/                Unpublished drafts
  _data/                  YAML data: navigation, profiles, pinned projects
  _includes/              Custom includes (head-custom.html, blog-posts.html)
  assets/css/style.scss   Custom CSS layered over the Cayman theme
  assets/blog/            Images used in posts
  index.md                Home / about page
  blog.md                 Blog listing with category filters and subscription forms
  profile.md              Background, skills, and selected projects
  g.md                    "Split the G" page
subscription/             Google Apps Script for email subscription notifications
AGENTS.md                 Guidance for AI agents working in this repo
```

## Local Development

### Prerequisites

- Ruby 3.x and Bundler
- Optional: `JEKYLL_GITHUB_TOKEN` set to a personal access token if you need `site.github` metadata (such as repository details) to resolve locally

### Getting Started

```bash
make install     # install Ruby gems in docs/
make serve       # serve the site at http://localhost:4000
make preview     # serve with drafts and future-dated posts
make build       # build the site into docs/_site
make clean       # clear the Jekyll build cache
```

Without `make`, run the same commands from `docs/` directly:

```bash
cd docs
bundle install
bundle exec jekyll serve
```

The `Makefile` holds the authoritative list of targets, including `test`, `test-coverage`, and `deps-install` for the subscription scripts.

## Writing a Post

1. Add a file to `docs/_posts/` named `YYYY-MM-DD-kebab-case-title.md`, using the actual publish date.
2. Include front matter:

   ```yaml
   ---
   layout: default
   title: 'Post Title'
   description: 'One-line summary used for SEO and link previews.'
   categories: life
   tags: ireland travel
   ---
   ```

3. Use `layout: default`. The Cayman theme ships no `post` layout, so `layout: post` silently renders the page without the header and navigation.

The first paragraph becomes the excerpt shown on the blog listing, so keep it tight and representative. Posts are listed newest first and can be filtered by category (`life`, `travel`, `tech`, `intro`) or sorted oldest-first on the blog page.

Post images go in `docs/assets/blog/` and are referenced absolutely, for example:

```html
<figure>
  <img src="/assets/blog/example.jpg" alt="Description" style="width:50%;">
  <figcaption>A short caption</figcaption>
</figure>
```

## Configuration

Site-wide settings live in `docs/_config.yml`: title, description, base URL, GitHub username, Google Analytics ID, theme, and plugins. Navigation and social profile links are data-driven from `docs/_data/content.yml` and `docs/_data/me.yml`, and the curated project list on the profile page is defined in `_data/me.yml`.

## Deployment

The site deploys automatically from the `gh-pages` branch:

1. Create a feature branch and open a pull request targeting `gh-pages`.
2. Let CI (`.github/workflows/ci.yml`) pass. It lints and tests the Apps Script code, and is scoped by path so it only runs when `subscription/` or the workflow itself changes — site-only pull requests skip it.
3. Merge, and GitHub Pages rebuilds the site from `docs/`.

Do not push directly to `gh-pages`.

## Subscription Mechanism

The site is static, so subscriptions are handled outside Jekyll. A Google Form collects sign-ups, a Google Sheet stores them, and a spreadsheet-bound Apps Script watches the site's Atom feed and emails subscribers when a new post is published.

```text
Google Form (iframe on /blog)
        │
        ▼
Google Sheet "Subscriptions" tab ──► Apps Script (onFormSubmit: upsert + approval email)
        ▲
        │
Apps Script daily trigger ──► GET /feed.xml ──► email each approved subscriber
```

### Feed integration

`jekyll-feed` publishes an Atom feed at `/feed.xml` on every deploy. Each entry exposes the fields the notification job relies on:

| Field | Use |
| --- | --- |
| `published` | Compared against the `last_blog_date` watermark to decide what is new |
| `title` | Email heading and per-entry link text |
| `summary` | Post excerpt, rendered as HTML in the email body |
| `link` (`href`) | Absolute URL to the post |

The job reads `rss_feed_url` from script properties (set it to `https://michaelconan.github.io/feed.xml`), truncates dates to the day, and treats an entry as new when it is at least one day newer than `last_blog_date`. After a successful run it writes the newest publish date back to that property, so the next run only picks up later posts.

### Sign-up and approval

1. The form is embedded as an iframe on the blog page.
2. Responses land in the sheet. The `onFormSubmit` installable trigger re-reads the matching form response (by timestamp, within a one-second threshold), and UPSERTs it into the `Subscriptions` tab keyed on response ID — so editing a subscription updates the existing row instead of adding a duplicate.
3. Each row stores response ID, timestamp, the respondent's personal edit-response URL, their email, their subscription choice, and an approval checkbox. The edit URL is included in every notification so subscribers can update or cancel.
4. New rows email the owner for approval. Only rows that are both subscribed (`Yes`) **and** approved are notified.

### Sending notifications

The daily time-driven trigger calls `sendNotifications`, which loads new feed entries, fetches approved subscribers, and sends one HTML email per subscriber (`MailApp.sendEmail`), stopping if the daily quota is exhausted. Emails include each new entry's title, link, summary, and publish date.

Configuration lives in Apps Script script properties, so nothing secret is committed:

| Property | Value |
| --- | --- |
| `rss_feed_url` | Site feed URL, e.g. `https://michaelconan.github.io/feed.xml` |
| `last_blog_date` | Watermark in `Date#toDateString()` format; set it once on first deploy (e.g. `Mon Jan 01 2024`) and the job maintains it |

### Deploying with clasp

The script lives in `subscription/` and is pushed to Apps Script with [clasp](https://github.com/google/clasp). The project is container-bound to the subscription spreadsheet, which is why the code uses `SpreadsheetApp.getActive()`.

1. **Enable the API once:** visit <https://script.google.com/home/usersettings> and turn on the Google Apps Script API.
2. **Authenticate once:** `npx @google/clasp login` (uses your Google account; credentials are cached outside the repo).
3. **Check the config:** `.clasp.json` holds the target `scriptId` and `rootDir`. Point `rootDir` at the local `subscription/` directory — a relative `.` works best when working from that folder — and never commit credentials.
4. **Check what ships:** `.claspignore` excludes `node_modules/`, `__tests__/`, `coverage/`, and `jest.config.js`, so tests and tooling never reach the Apps Script project.
5. **Push and verify:** run `npx @google/clasp push` from `subscription/`, then `npx @google/clasp open` to inspect the editor. `npx @google/clasp pull` brings cloud edits back down, and `npx @google/clasp push --watch` uploads on save during development.
6. **Deploy a version:** `npx @google/clasp deploy --description "v1.0.1"` creates an immutable version, and `npx @google/clasp deployments` lists them. Bound spreadsheet scripts run from the editor save state, so a version only matters if you call the script as an API executable.

Triggers are account configuration rather than code, so they are not created by `clasp push`. In the Apps Script editor, add `onFormSubmit` as an *installable* trigger (event source: spreadsheet, event type: on form submit) and `sendNotifications` as a time-driven daily trigger. `appsscript.json` declares the OAuth scopes both need: email, current spreadsheet, forms, send mail, external requests, and script triggers.

Run the Jest suite (`make test`) before pushing, and use `Test.js` from the editor for the checks that need real Google APIs.

