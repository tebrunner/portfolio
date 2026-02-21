# tb-portfolio

A static personal portfolio website built with HTML, CSS, and JavaScript.

## Local development

Because this site is static, you can preview it with any local web server.

### Option 1: Python

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

### Option 2: VS Code Live Server

If you use VS Code, you can open the repository and launch `index.html` with the Live Server extension.

## Project structure

- `index.html`: main landing page.
- `portfolio-*.html`: portfolio detail pages.
- `blog-post-1.html`: sample blog post page.
- `css/`: site styles and icon/font CSS assets.
- `js/`: site behavior scripts and plugin bundles.
- `img/`: images for profile, blog, testimonials, and portfolio.
- `contact_form/contact_form.php`: backend handler for contact form submissions.

## Deployment

Deploy the repository contents to any static hosting provider (for example GitHub Pages, Netlify, Vercel static hosting, or an S3 bucket + CDN). If contact form submission is required, ensure the PHP endpoint is hosted in a PHP-capable environment.
