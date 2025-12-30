# Portfolio - Hugo Blog

A personal blog and portfolio website built with [Hugo](https://gohugo.io) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, deployed on GitHub Pages.

## 🚀 Quick Start

### Prerequisites

- [Hugo Extended](https://gohugo.io/installation/) (v0.146.0 or later)
- [Git](https://git-scm.com/)

### Local Development

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone <your-repo-url>
   cd Portfolio_htmx
   ```

2. **Initialize and update submodules** (to get the PaperMod theme):
   ```bash
   git submodule update --init --recursive
   ```

3. **Start the development server**:
   ```bash
   hugo server
   ```

4. **View your site** at `http://localhost:1313`

The server will automatically reload when you make changes to your content.

## 📝 Adding Content

### Create a New Post

```bash
hugo new content posts/my-new-post.md
```

Then edit the file in `content/posts/my-new-post.md` and update the front matter:

```yaml
---
title: "My New Post"
date: 2024-12-23T10:00:00+05:30
draft: false
tags: ["tag1", "tag2"]
categories: ["Category"]
description: "Post description"
---
```

### Editing the Home Page

Edit `content/_index.md` to customize your home page content.

## 🎨 Configuration

Main configuration is in `hugo.yaml`. Key settings:

- **baseURL**: Update this to match your GitHub Pages URL
- **theme**: Currently set to PaperMod
- **params**: Customize theme settings, social links, and site metadata

See the [PaperMod documentation](https://adityatelange.github.io/hugo-PaperMod/) for more customization options.

## 📦 Deployment to GitHub Pages

The site is automatically deployed using GitHub Actions when you push to the `main` branch.

### Setup GitHub Pages

1. Go to your repository on GitHub
2. Navigate to **Settings** → **Pages**
3. Under **Source**, select **GitHub Actions**
4. The workflow (`.github/workflows/hugo.yml`) will automatically build and deploy your site

Your site will be available at:
- `https://[your-username].github.io/Portfolio_htmx/`

### Manual Build (Optional)

To build the site locally:

```bash
hugo
```

The generated static site will be in the `public/` directory (which is gitignored).

## 📁 Project Structure

```
Portfolio_htmx/
├── content/          # Your content (posts, pages)
│   ├── posts/       # Blog posts
│   └── _index.md    # Home page
├── themes/          # Hugo themes (PaperMod as submodule)
├── static/          # Static assets (images, files)
├── hugo.yaml        # Site configuration
└── .github/         # GitHub Actions workflow
```

## 🎯 Features

- **Fast Static Site**: Built with Hugo for lightning-fast performance
- **PaperMod Theme**: Clean, minimal, and feature-rich
- **Dark/Light Mode**: Automatic theme switching with manual toggle
- **Search**: Built-in search functionality
- **Responsive**: Mobile-friendly design
- **SEO Optimized**: Built-in SEO features
- **GitHub Pages**: Free hosting with automatic deployment

## 📚 Resources

- [Hugo Documentation](https://gohugo.io/documentation/)
- [PaperMod Theme](https://github.com/adityatelange/hugo-PaperMod)
- [GitHub Pages Documentation](https://docs.github.com/pages)

## 📄 License

See LICENSE file for details.
