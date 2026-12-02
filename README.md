# samarthjain.dev

Source for [www.samarthjain.dev](https://www.samarthjain.dev): the portfolio and engineering blog of Samarth Jain, Staff Software Engineer. It covers distributed systems, backend architecture and Go concurrency.

Built with Jekyll and the [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) theme. Deployed to GitHub Pages by `.github/workflows/pages.yml`.

## Local development

```sh
bundle install
bundle exec jekyll serve
```

## Writing a post

Create `_posts/YYYY-MM-DD-some-title.md`. The hyphen after the date is required, or Jekyll skips the file. Front matter:

```yaml
title: "..."
date: 2026-12-01T10:00:00-05:00
slug: some-title
excerpt: "One or two sentences shown on the home page."
categories: [go]          # go | distributed-systems | architecture
tags: [go, concurrency]
featured: true            # optional: show in the home page "Featured" row
series: go-concurrency    # optional, with series_part: N and {% include series.html %}
```
