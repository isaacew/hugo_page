# Academic Publications System - Setup & Usage Guide

## Overview

You now have a complete academic publications system integrated into your Hugo LoveIt theme. This system includes:

- **Publication pages** with rich metadata (authors, year, journal, DOI, etc.)
- **Advanced search functionality** to search by title, author, year, and keywords
- **Filtering** by year, category, and keywords
- **BibTeX citations** with one-click copy functionality
- **PDF downloads** and external links
- **Responsive card-based layout** for browsing publications

## File Structure

```
content/
├── publications/
│   ├── _index.md                          # Main publications page
│   ├── efficient-deep-learning.md         # Example publication 1
│   ├── gnn-knowledge-graph.md            # Example publication 2
│   └── attention-mechanisms.md           # Example publication 3
│
layouts/
└── publications/
    ├── single.html                        # Single publication page layout
    └── list.html                          # Publications listing with search

archetypes/
└── publications.md                        # Template for new publications
```

## Creating a New Publication

### Option 1: Using the Hugo Archetype Command

```bash
cd c:\Users\Isaac\Documents\Isaac\Projects\quickstart
hugo new publications/your-paper-title.md
```

This creates a new publication with all required fields.

### Option 2: Manually Create a File

Create a new markdown file in `content/publications/` with the following structure:

```yaml
---
title: "Your Paper Title"
date: 2024-03-15
draft: false

# Publication metadata
authors:
  - "Author Name"
  - "Co-Author Name"
year: 2024
journal: "Journal Name"
volume: "12"
issue: "3"
pages: "123-145"
doi: "10.1234/example"

# Content
abstract: |
  Your abstract here. Keep it concise but informative.

# Media
image: "/images/publications/paper-name.jpg"
pdf: "/pdfs/paper-name.pdf"

# Citation
bibtex: |
  @article{authorname2024,
    title={Your Paper Title},
    author={Author Name and Co-Author Name},
    journal={Journal Name},
    year={2024}
  }

# Categorization
keywords:
  - "keyword1"
  - "keyword2"
  - "keyword3"
categories:
  - "Machine Learning"
tags:
  - "tag1"

# Links (optional - additional links beyond PDF)
links:
  - name: "DOI"
    url: "https://doi.org/10.1234/example"
    icon: "fa-link"
  - name: "Code"
    url: "https://github.com/yourrepo"
    icon: "fa-code"
---

## Introduction

Content of your paper goes here...

## Methodology

More content...

## Results

More content...

---
```

## Required Fields Explained

### Metadata Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | string | Yes | Paper title |
| `authors` | array | Yes | List of author names |
| `year` | number | Yes | Publication year |
| `journal` | string | Recommended | Journal or conference name |
| `volume` | string | Optional | Journal volume |
| `issue` | string | Optional | Journal issue number |
| `pages` | string | Optional | Page range (e.g., "123-145") |
| `doi` | string | Optional | DOI identifier |
| `abstract` | string | Recommended | Paper abstract |
| `image` | string | Recommended | Cover image path |
| `pdf` | string | Recommended | PDF file path |
| `bibtex` | string | Recommended | BibTeX citation |
| `keywords` | array | Recommended | Search keywords |
| `categories` | array | Optional | Paper categories |
| `tags` | array | Optional | Additional tags |
| `links` | array | Optional | Additional links |

## Managing PDFs and Images

### Adding PDF Files

1. Create a `static/pdfs/` directory in your project root (if it doesn't exist):
   ```bash
   mkdir static/pdfs
   ```

2. Place your PDF files in this directory:
   ```
   static/pdfs/
   ├── efficient-networks.pdf
   ├── gnn-knowledge-graph.pdf
   └── attention-mechanisms.pdf
   ```

3. Reference them in your publication:
   ```yaml
   pdf: "/pdfs/your-paper.pdf"
   ```

### Adding Cover Images

1. Create a `static/images/publications/` directory:
   ```bash
   mkdir -p static/images/publications
   ```

2. Place your images there:
   ```
   static/images/publications/
   ├── efficient-networks.jpg
   ├── gnn-knowledge-graph.jpg
   └── attention-mechanisms.jpg
   ```

3. Reference them in your publication:
   ```yaml
   image: "/images/publications/your-paper.jpg"
   ```

**Image recommendations:**
- **Format**: JPG or PNG
- **Size**: ~400x300px or similar aspect ratio
- **File size**: Keep under 200KB for web performance
- **Content**: Paper cover page, key diagrams, or concept visualization

## Search & Filtering Features

### How Search Works

The publications list page includes:

1. **Full-text Search**: Searches across:
   - Paper titles
   - Author names
   - Abstracts
   - Keywords

2. **Year Filter**: Filter by publication year

3. **Category Filter**: Filter by publication category (e.g., "Machine Learning")

4. **Keyword Filter**: Filter by specific keywords

5. **Combined Filters**: All filters work together

Example searches:
- Search "neural networks" to find all papers mentioning neural networks
- Select year "2024" to see only recent papers
- Select category "Machine Learning" to see only ML papers
- Select keyword "optimization" to find papers on that topic

## BibTeX Citations

Each publication automatically includes:
- A formatted BibTeX entry
- A copy-to-clipboard button
- Ready for use in your bibliography management tools

The BibTeX can be customized in the `bibtex` field of each publication.

## Customizing the Display

### Changing the Publications List Layout

Edit `layouts/publications/list.html` to customize:
- Grid layout (currently 3 columns)
- Card styling
- Search/filter appearance
- Result counts and messages

### Changing Single Publication Layout

Edit `layouts/publications/single.html` to customize:
- How metadata is displayed
- Abstract styling
- Button layout
- Citation section appearance

### Changing Colors and Styles

The CSS uses CSS custom properties (variables) from the LoveIt theme:
- `--primary-color`: Main accent color
- `--card-background`: Card background color
- `--border-color`: Border colors
- `--text-color`: Main text color
- `--text-color-secondary`: Secondary text color

To override these, you can:
1. Add custom CSS to your theme's CSS files
2. Create a `assets/css/custom.css` file in your project
3. Modify the `<style>` sections in the layout files

## Tips & Best Practices

### 1. Author Names
Use consistent author name formatting across all publications. This helps with search functionality.

```yaml
authors:
  - "John Smith"
  - "Jane Doe"
```

### 2. Keywords
Choose 3-5 relevant keywords per paper. These help with discoverability.

```yaml
keywords:
  - "machine learning"
  - "optimization"
  - "algorithms"
```

### 3. Abstracts
Keep abstracts concise (150-250 words). The list view truncates at 150 characters.

### 4. Year Organization
Years are automatically sorted in descending order in filters.

### 5. PDF Organization
Keep all PDFs in `static/pdfs/` for easy management and consistent URLs.

### 6. Categories
Use consistent category names across all publications (e.g., "Machine Learning", "Natural Language Processing").

## Accessing the Publications Page

Your publications will be available at:
- **Local development**: `http://localhost:1313/publications/`
- **After building**: `/publications/` on your deployed site

Add a navigation link to the publications page in your site menu by editing your Hugo config or navigation partial.

## Adding Publications to Your Site Navigation

Edit your `hugo.toml` or theme config to add a link:

```toml
[[menu.main]]
  name = "Publications"
  url = "/publications/"
  weight = 10
```

Or in the LoveIt theme's menu config, depending on your setup.

## Troubleshooting

### Publications Not Showing Up
1. Make sure `draft: false` is set in the front matter
2. Check that the file is in `content/publications/`
3. Verify the file extension is `.md`
4. Run `hugo server` and check for build errors

### Search Not Working
1. Ensure JavaScript is enabled in your browser
2. Check browser console (F12) for any JavaScript errors
3. Verify that publication data is correctly formatted as JSON

### Images/PDFs Not Loading
1. Check that files are in `static/` directory
2. Verify paths in front matter are correct (start with `/`)
3. Clear browser cache and rebuild site with `hugo --clean`

### Styling Issues
1. Clear browser cache (Ctrl+Shift+Delete)
2. Check for conflicting CSS from other sources
3. Try using browser DevTools to inspect elements

## Next Steps

1. **Add your publications**: Create new publication files using the archetype
2. **Add PDFs and images**: Organize your files in `static/`
3. **Customize styling**: Adjust CSS variables in the theme
4. **Add to navigation**: Link to `/publications/` from your main menu
5. **Deploy**: Build your site with `hugo` and deploy as usual

## Building Your Site

```bash
# Development server with live reload
hugo server

# Build for production
hugo

# Build and clear cache
hugo --clean
```

Your built site will be in the `public/` directory.

## Example Publication Metadata

Here's a complete example for reference:

```yaml
---
title: "Advanced Topics in Machine Learning"
date: 2024-01-15
draft: false

authors:
  - "Dr. John Smith"
  - "Dr. Jane Doe"
  - "Robert Wilson"

year: 2024
journal: "Journal of Machine Learning Research"
volume: "25"
issue: "1"
pages: "1-30"
doi: "10.1234/jmlr.2024.12345"

abstract: |
  This paper presents a comprehensive overview of advanced machine learning techniques,
  including transfer learning, meta-learning, and few-shot learning approaches.
  We demonstrate state-of-the-art results on multiple benchmark datasets.

image: "/images/publications/ml-advanced.jpg"
pdf: "/pdfs/ml-advanced-topics.pdf"

bibtex: |
  @article{smith2024advanced,
    title={Advanced Topics in Machine Learning},
    author={Smith, John and Doe, Jane and Wilson, Robert},
    journal={Journal of Machine Learning Research},
    volume={25},
    issue={1},
    pages={1--30},
    year={2024},
    doi={10.1234/jmlr.2024.12345}
  }

keywords:
  - "transfer learning"
  - "meta-learning"
  - "few-shot learning"
  - "neural networks"

categories:
  - "Machine Learning"
  - "Deep Learning"

tags:
  - "optimization"
  - "benchmarks"

links:
  - name: "DOI"
    url: "https://doi.org/10.1234/jmlr.2024.12345"
    icon: "fa-link"
  - name: "Code"
    url: "https://github.com/example/ml-code"
    icon: "fa-code"
  - name: "Dataset"
    url: "https://github.com/example/ml-dataset"
    icon: "fa-database"
---

## Introduction

Your content here...
```

## Support

For issues with Hugo, visit: https://gohugo.io/getting-started/
For LoveIt theme documentation: https://hugoloveit.com/
