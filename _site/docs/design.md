# Design Document: Jekyll Blog (Minimal Mistakes)

## Project Overview
A professional, clean, and visually appealing Jekyll blog using the "Minimal Mistakes" theme.

## Pages
| Page | Description |
| :--- | :--- |
| **Home** | Homepage with recent posts, a featured post section, and navigation. |
| **About** | Professional about page describing the blog/author. |
| **Blog** | Archive page listing all posts with summaries. |
| **Contact** | Contact page with email link and social connections. |

## Technical Stack
- **Engine**: Jekyll
- **Theme**: [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/)
- **Styling**: Sass (built-in to theme)
- **Deployment**: Ready for GitHub Pages or Netlify

## Visual Design (Premium Overhaul v2)
- **Theme Skin**: `air` (clean, modern, professional) with heavy custom overrides.
- **Typography**: 
  - Headings: "Outfit" (Google Fonts) - Bold, modern, high readability.
  - Body: "Inter" (Google Fonts) - The gold standard for clean UI.
- **Color Palette**: 
  - Primary: `#0f172a` (Slate 900) for text and dark elements.
  - Accent: `#3b82f6` (Blue 500) for links and highlights.
  - Background: `#f8fafc` (Slate 50) for a crisp, clean look.
- **UI Enhancements**:
  - **Glassmorphism**: Apply subtle backdrop-blur and semi-transparent backgrounds to the sidebar and navigation.
  - **Micro-animations**: Smooth transitions for hover states, fade-in effects for page content.
  - **Shadows**: Use soft, layered shadows for cards and containers to create depth.
  - **Spacing**: Increase whitespace for a more "breathable" and premium feel.

## Navigation Flow
```mermaid
graph TD
    Home --> Blog
    Home --> About
    Home --> Contact
    Blog --> Post[Individual Post]
    Post --> Blog
```

## SEO Plan
- Use `jekyll-seo-tag` for meta descriptions, titles, and Open Graph.
- Proper heading hierarchy (H1-H3).
- Descriptive slugs for posts.
