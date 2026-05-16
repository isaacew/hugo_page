# Content Placeholder Guide

## Overview

Your website is now populated with realistic filler content that you can easily find and replace. The dark theme is now the default.

## 🎨 Current Setup

✅ **Dark theme** set as default
✅ **5 example publications** created with filler content
✅ **Home page** populated with sample bio and social links
✅ **49 pages** successfully generated

## 📝 Home Page Content - Easy Replace Guide

**File to edit:** `content/_index.md`

### Your Profile Name & Title
```yaml
profile:
  title: "Isaac Weintraub"              # REPLACE THIS
  subtitle: "Ph.D. in Computer Science | Machine Learning Researcher"  # REPLACE THIS
```

### Your Bio
```
I am a doctoral researcher specializing in machine learning...
```
**Search for:** `"I am a doctoral researcher"` to find the bio section
**Replace with:** Your actual bio text

### Social Media Links
```yaml
social:
  links:
    - name: "LinkedIn"
      url: "https://linkedin.com/in/isaacweintraub"           # REPLACE
    - name: "ORCID"
      url: "https://orcid.org/0000-0001-2345-6789"          # REPLACE
    - name: "ArXiV"
      url: "https://arxiv.org/a/weintraub_i"                # REPLACE
    - name: "YouTube"
      url: "https://youtube.com/@isaacweintraub"            # REPLACE
    - name: "Email"
      url: "mailto:isaac.weintraub@example.com"             # REPLACE
```

## 📚 Publications - Placeholder Content

Your publications are in `content/publications/` and include:

### 1. **Efficient Deep Learning** (2024)
**File:** `efficient-deep-learning.md`

Easy placeholders to find and replace:
```
Authors: John Smith, Jane Doe, Robert Johnson
Journal: IEEE Transactions on Machine Learning
Abstract: "This paper presents a novel approach to reducing computational complexity..."
DOI: 10.1109/TML.2024.1234567
PDF: /pdfs/efficient-networks.pdf
Image: /images/publications/efficient-networks.jpg
```

### 2. **Graph Neural Networks** (2023)
**File:** `gnn-knowledge-graph.md`

Find and replace:
```
Authors: Jane Doe, Michael Chen
Journal: ACM Transactions on Knowledge Discovery from Data
Abstract: "Knowledge graphs are essential structures..."
DOI: 10.1145/TSKD.2023.123456
PDF: /pdfs/gnn-knowledge-graph.pdf
Image: /images/publications/gnn-knowledge-graph.jpg
```

### 3. **Attention Mechanisms** (2022)
**File:** `attention-mechanisms.md`

Find and replace:
```
Authors: Robert Johnson, Emily Watson, David Zhang
Journal: Computational Linguistics
Abstract: "Attention mechanisms have become a cornerstone..."
DOI: 10.1162/coli_a_00450
PDF: /pdfs/attention-nlu.pdf
Image: /images/publications/attention-nlu.jpg
```

### 4. **Federated Learning** (2024)
**File:** `federated-learning.md`

Find and replace:
```
Authors: Isaac Weintraub, Sarah Johnson, Alex Chen
Journal: IEEE Transactions on Privacy and Security
Abstract: "Federated learning enables training machine learning models..."
DOI: 10.1109/TPS.2024.987654
PDF: /pdfs/federated-learning.pdf
Image: /images/publications/federated-learning.jpg
```

### 5. **Vision Transformers** (2023)
**File:** `vision-transformers.md`

Find and replace:
```
Authors: Emily Watson, Isaac Weintraub, Michael Zhang
Journal: International Conference on Computer Vision
Abstract: "Vision Transformers (ViT) achieve state-of-the-art results..."
DOI: 10.1109/ICCV.2023.234567
PDF: /pdfs/vision-transformers.pdf
Image: /images/publications/vision-transformers.jpg
```

## 🔄 Easy Find & Replace Process

### Step 1: Update Publication Information

Open each publication file in `content/publications/`:

```bash
code content/publications/federated-learning.md  # Opens in VS Code
```

### Step 2: Replace Key Fields

Use Find & Replace (Ctrl+H) to replace:

**For Federated Learning publication:**
- Find: `Isaac Weintraub` → Replace with: Your name
- Find: `Sarah Johnson` → Replace with: Co-author 1
- Find: `Alex Chen` → Replace with: Co-author 2
- Find: `10.1109/TPS.2024.987654` → Replace with: Your DOI

### Step 3: Update File Paths

Update these paths to match your actual files:
```yaml
pdf: "/pdfs/federated-learning.pdf"           # Add file here
image: "/images/publications/federated-learning.jpg"  # Add image here
```

### Step 4: Update BibTeX

Replace the BibTeX entry:
```bibtex
@article{weintraub2024federated,
  title={Federated Learning for Privacy-Preserving Machine Learning},
  author={Weintraub, Isaac and Johnson, Sarah and Chen, Alex},
  journal={IEEE Transactions on Privacy and Security},
  # ... rest of entry
}
```

## 📁 Adding Your Files

### PDF Files
1. Create `static/pdfs/` if it doesn't exist
2. Add your PDF files:
   ```
   static/pdfs/
   ├── federated-learning.pdf
   ├── vision-transformers.pdf
   ├── efficient-deep-learning.pdf
   └── ...
   ```

### Cover Images
1. Create `static/images/publications/` if it doesn't exist
2. Add your cover/preview images:
   ```
   static/images/publications/
   ├── federated-learning.jpg
   ├── vision-transformers.jpg
   ├── efficient-deep-learning.jpg
   └── ...
   ```

## 🎨 Theme Customization

### Dark Theme

Dark theme is now the default. You can change it in `themes/LoveIt/hugo.toml`:

```toml
[params]
  defaultTheme = "dark"  # Currently set to dark
  # Options: "auto", "light", "dark"
```

## ✂️ Quick Find & Replace Examples

### Find all placeholder DOIs
```
Search: "10.11"
Replace with your real DOI numbers
```

### Find all placeholder emails
```
Search: "isaac.weintraub@example.com"
Replace with your real email
```

### Find all placeholder images
```
Search: "/images/publications/"
All publication images should be in this directory
```

### Find all placeholder PDFs
```
Search: "/pdfs/"
All PDFs should be in this directory
```

## 📊 Current Publication Stats

| Paper | Year | Authors | Keywords |
|-------|------|---------|----------|
| Federated Learning | 2024 | 3 | privacy, distributed |
| Vision Transformers | 2023 | 3 | transformers, efficiency |
| Efficient Deep Learning | 2024 | 3 | compression, optimization |
| Graph Neural Networks | 2023 | 2 | embeddings, knowledge graphs |
| Attention Mechanisms | 2022 | 3 | nlp, transformers |

## 🔍 Search & Replace Pattern Examples

### Replace all authors in a publication:
1. Open the publication file
2. Use Ctrl+H (Find & Replace)
3. Replace old author names with new ones

### Update all DOIs:
1. Use multi-file Find & Replace in VS Code
2. Scope to `content/publications/`
3. Replace all `10.xxxx/xxxxx` patterns

### Update all keywords:
1. In each publication file, find `keywords:`
2. Replace the example keywords with your actual ones

## 🎯 Next Steps

1. ✅ Review the 5 example publications
2. Edit each file to replace placeholder content
3. Add your PDF files to `static/pdfs/`
4. Add your cover images to `static/images/publications/`
5. Update your home page bio and social links
6. Test the site with `hugo server`
7. Deploy when ready!

## 📝 Template for New Publications

To create a new publication:
```bash
hugo new publications/my-new-paper.md
```

Then fill in all the fields following the same pattern as the existing publications.

## 🔧 Helpful Commands

```bash
# View a publication during editing
code content/publications/federated-learning.md

# Rebuild the site
hugo

# Run development server to see changes live
hugo server

# Clean build
hugo --clean
```

---

Your website is ready to personalize! Start by editing the home page and publications with your actual content.
