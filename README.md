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
2. Let CI (`.github/workflows/ci.yml`, which runs the Apps Script lint and tests) pass.
3. Merge, and GitHub Pages rebuilds the site from `docs/`.

Do not push directly to `gh-pages`.

## Subscription Mechanism

To maintain the use of a static webpage but incorporate limited subscriptions, I set up an RSS feed on the site (using `jekyll-feed`), then used Google Forms, Sheets and Apps Script to handle subscription requests and new blog notifications.

The form is embedded as an iframe on the blog page; the Apps Script side lives in `subscription/` (see its own README for the script-level details).
