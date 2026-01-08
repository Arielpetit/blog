# Professional Jekyll Blog

This is a professional, clean, and visually appealing Jekyll blog built with the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme.

## Features
- **Responsive Design**: Fully mobile-friendly.
- **SEO Optimized**: Includes meta tags, Open Graph, and sitemap.
- **Clean Typography**: Focused on readability.
- **Easy Customization**: Simple configuration via `_config.yml`.

## Getting Started

### Prerequisites
- Ruby and Bundler installed.
- Jekyll installed (`gem install jekyll bundler`).

### Installation
1. Clone the repository.
2. Navigate to the project directory:
   ```bash
   cd blog
   ```
3. Install dependencies:
   ```bash
   bundle install
   ```

### Serving Locally
To run the blog locally, use the following command:
```bash
bundle exec jekyll serve
```
The blog will be available at `http://localhost:4000`.

## Customization

### Site Metadata
Update your site information (title, description, author) in `_config.yml`.

### Theme Skin
Change the `minimal_mistakes_skin` in `_config.yml` to one of the following: `default`, `air`, `aqua`, `contrast`, `dark`, `dirt`, `neon`, `mint`, `plum`, `sunrise`.

### Adding New Posts
Create a new Markdown file in the `_posts/` directory with the following naming convention:
`YYYY-MM-DD-title-of-post.md`

Include front matter at the top of the file:
```yaml
---
title: "Your Post Title"
date: YYYY-MM-DD
categories:
  - Category
tags:
  - Tag
---
```

## License
This project is licensed under the MIT License.
