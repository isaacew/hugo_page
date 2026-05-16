# Quick Reference: Adding Publications

## Fast Setup Checklist

- [ ] Read `PUBLICATIONS_GUIDE.md` for detailed information
- [ ] Create `static/pdfs/` directory for PDF files
- [ ] Create `static/images/publications/` directory for cover images
- [ ] Add publications to `content/publications/`
- [ ] Add navigation link to `/publications/` in your menu
- [ ] Test with `hugo server`
- [ ] Build with `hugo` for production

## Command to Create a New Publication

```bash
hugo new publications/my-paper-title.md
```

Then edit the generated file with your publication details.

## Minimal Publication Template

```yaml
---
title: "Paper Title"
date: 2024-03-15
draft: false

authors:
  - "Author Name"
year: 2024
journal: "Journal Name"

abstract: "Your abstract here (100-250 words)"

image: "/images/publications/paper-name.jpg"
pdf: "/pdfs/paper-name.pdf"

bibtex: |
  @article{name2024,
    title={Paper Title},
    author={Author Name},
    journal={Journal Name},
    year={2024}
  }

keywords:
  - "keyword1"
  - "keyword2"
---

## Introduction

Your paper content...
```

## File Paths Reference

```
project-root/
├── content/publications/
│   └── my-publication.md         ← Create publication files here
├── static/
│   ├── pdfs/
│   │   └── my-publication.pdf    ← Store PDF files here
│   └── images/publications/
│       └── my-publication.jpg    ← Store cover images here
└── layouts/publications/
    ├── single.html               ← Single publication page (do not edit unless customizing)
    └── list.html                 ← Publications listing (do not edit unless customizing)
```

## Reference Paths in Publication Front Matter

```yaml
pdf: "/pdfs/paper-name.pdf"                        # Links to static/pdfs/paper-name.pdf
image: "/images/publications/paper-name.jpg"       # Links to static/images/publications/paper-name.jpg
```

## Common BibTeX Entry Types

### Journal Article
```bibtex
@article{key2024,
  title={Paper Title},
  author={Author Name},
  journal={Journal Name},
  volume={12},
  issue={3},
  pages={123--145},
  year={2024},
  doi={10.1234/doi}
}
```

### Conference Paper
```bibtex
@inproceedings{key2024,
  title={Paper Title},
  author={Author Name},
  booktitle={Conference Name},
  pages={123--145},
  year={2024},
  organization={Organization}
}
```

### Book
```bibtex
@book{key2024,
  title={Book Title},
  author={Author Name},
  publisher={Publisher Name},
  year={2024}
}
```

## Features Included

✅ Full-text search (title, authors, abstract, keywords)
✅ Filter by year, category, and keywords
✅ Responsive card layout
✅ One-click BibTeX copy
✅ PDF download links
✅ Abstract preview
✅ Author and publication metadata
✅ Mobile-optimized
✅ Dark/light theme support (via LoveIt theme)

## Example Searches

- "deep learning" → Searches all fields
- Filter year "2024" → Shows only 2024 papers
- Filter keyword "neural networks" → Shows papers with that keyword
- Search "John Smith" → Shows all papers by John Smith

## Need Help?

1. Check `PUBLICATIONS_GUIDE.md` for detailed documentation
2. Look at example publications in `content/publications/`
3. Customize layouts in `layouts/publications/` if needed
4. Check Hugo documentation: https://gohugo.io/

## Testing Locally

```bash
# Start local development server
hugo server

# Visit http://localhost:1313/publications/
# Make changes and they'll auto-reload in your browser
```

## Building for Production

```bash
# Build the site
hugo

# Output will be in the 'public/' directory
# Deploy the 'public/' directory to your hosting
```
