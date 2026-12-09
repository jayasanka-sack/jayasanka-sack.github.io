# jaye.cc

My little corner of the internet. Plain HTML and CSS, Jekyll for the blog, hosted on GitHub Pages. No build tools beyond Jekyll itself.

## Run it locally

You need Ruby 3.x with Bundler.

```sh
bundle install
bundle exec jekyll serve --livereload --drafts
```

Then open http://localhost:4000. The page reloads when you save, and drafts show up locally (never on the live site).

## Where things live

| What | Where |
| --- | --- |
| Home | `index.html` |
| Things (talks, videos, projects, farm) | `_data/things.yml`. Edit this, not the page. |
| Thoughts list + "brewing" ideas | `thoughts/index.html` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` |
| Drafts (never published) | `_drafts/` |
| About, photos, "ask me about" | `about.html` (the front matter at the top) |
| Contact links, "currently curious" line | `_config.yml` |
| Header, footer, doodles | `_includes/` |
| All styles | `assets/css/site.css` |
| Hand-drawn frame and line drawings | `assets/img/frame-*.svg`, `assets/img/rule-*.svg` |

Placeholders show up with a yellow highlight, so they're easy to spot before publishing.

## Hand-drawn lines

Borders are drawn by SVG pen strokes, not plain CSS lines. To get the look on any element, give it one of these classes:

- `sk` (box with slightly uneven corners), `hd` (rounder box), `chip` (small pill label)
- `hd-t` / `hd-b`: a single wavy line on the top or bottom edge
- add `dots` for a dotted version

Fill a box with `style="--fill:#fff"` instead of a background colour. Doodles get a slight ink wobble with `filter="url(#rough)"` (big drawings) or `filter="url(#rough-s)"` (small icons).

## Writing a post

Create `_posts/2026-12-20-my-post.md`:

```md
---
title: My post
description: One line for the Thoughts list.
---

Write in Markdown.
```

It shows up at `/thoughts/2026/my-post/` and in the RSS feed at `/thoughts/feed.xml`.

## Images

Put them in `assets/images/` and point to them, e.g. `image: /assets/images/things/my-talk.jpg` in `_data/things.yml`.

## Deploying

Push to `master`. GitHub Pages builds the site with its own Jekyll and publishes it, usually within a minute or two.

GitHub Pages settings: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `master`, folder `/ (root)`. Custom domain: `jaye.cc`.

The `Gemfile` uses the `github-pages` gem, so your local build uses the same Jekyll version and plugins as the live site.

## Old links that still work

- `/meet/` still redirects to the booking calendar.
- `/playlist/m3u/playlist.m3u8` is still served as-is.
