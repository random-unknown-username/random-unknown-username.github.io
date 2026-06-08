# Rand0m_Unkn0wn's Security Blog

A minimalist, dark-themed blog for sharing security research, bug bounty writeups, and devlogs about building tools for finding bugs.

## Setup

### Prerequisites
- Ruby 2.7+
- Jekyll 4.3+

### Local Development

1. Install dependencies:
```bash
bundle install
```

2. Build and serve locally:
```bash
bundle exec jekyll serve
```

Visit `http://localhost:4000` in your browser.

### Creating New Posts

Create a new file in `_posts/` with the format `YYYY-MM-DD-title.md`:

```markdown
---
layout: post
title: "Your Post Title"
date: 2026-06-08
tags: [tag1, tag2]
---

Your post content here...
```

## Structure

```
├── _config.yaml       # Jekyll configuration
├── _layouts/          # HTML templates
├── _includes/         # Reusable components
├── _posts/            # Blog posts
├── assets/            # CSS and static files
├── about.md           # About page
├── index.md           # Homepage
└── Gemfile            # Ruby dependencies
```

## Deployment

This blog is configured for **GitHub Pages**.

### First-time setup:

1. Create a repository named `random-unknown-username.github.io` on GitHub
2. Push this code to the repository:
```bash
git init
git add .
git commit -m "Initial commit: blog setup"
git branch -M main
git remote add origin https://github.com/random-unknown-username/random-unknown-username.github.io.git
git push -u origin main
```

3. Enable GitHub Pages in repository settings (should auto-detect)

Your blog will be live at: `https://random-unknown-username.github.io`

## Styling

- **Theme**: Dark & stylish cyberpunk aesthetic
- **Colors**: Cyan (#00d4ff), Purple (#8338ec), Dark backgrounds
- **Responsive**: Mobile-friendly design
- **Performance**: Minimal dependencies, fast load times

## Features

- ✅ SEO optimized with Open Graph and Twitter cards
- ✅ RSS feed for subscriptions
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Fast dark theme with noise effect
- ✅ Clean typography and readability
- ✅ Syntax highlighting for code blocks

## License

MIT
