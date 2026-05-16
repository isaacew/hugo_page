# Home Page - Quick Edit Guide

## Edit Your Home Page

### Main File to Edit
**`content/_index.md`** ← All customization happens here

## Quick Changes

### 1. Your Name & Title
```yaml
profile:
  title: "Your Full Name"              # Change this
  subtitle: "Your Professional Title"  # Change this
```

### 2. Your Bio
```yaml
profile:
  bio: |
    Write your biography here.
    It can span multiple paragraphs.
    Use this space to introduce yourself.
```

### 3. Your Photo
```yaml
profile:
  image: "/images/profile.jpg"  # Update path to your photo
```

Place your photo in `static/images/profile.jpg` (or .png)

### 4. Social Media URLs
```yaml
social:
  links:
    - name: "LinkedIn"
      url: "YOUR_LINKEDIN_URL_HERE"
    - name: "ORCID"
      url: "YOUR_ORCID_URL_HERE"
    - name: "ArXiV"
      url: "YOUR_ARXIV_URL_HERE"
    - name: "YouTube"
      url: "YOUR_YOUTUBE_URL_HERE"
    - name: "Email"
      url: "mailto:YOUR_EMAIL@example.com"
```

### 5. Recent Publications Count
```yaml
recentPubs:
  count: 5  # Show 5 most recent (change number as needed)
```

## All Customizable Sections

```yaml
---
# Profile section (main area with photo)
profile:
  enable: true                    # true/false to show/hide
  title: "Your Name"              # Main heading
  subtitle: "Your Subtitle"       # Under the heading
  image: "/images/profile.jpg"    # Path to your photo
  bio: |                          # Your biography text
    Your bio here...

# Social media links
social:
  enable: true                    # true/false to show/hide
  links:
    - name: "Link Name"
      url: "https://..."
      icon: "fab fa-icon"         # FontAwesome icon class

# Recent publications section
recentPubs:
  enable: true                    # true/false to show/hide
  count: 5                        # Number to display
  title: "Recent Publications"    # Section heading
---
```

## Where to Find Your Social URLs

**LinkedIn**: https://linkedin.com/in/yourname
**ORCID**: https://orcid.org/0000-0000-0000-0000
**ArXiV**: https://arxiv.org/a/lastname_f_initials
**YouTube**: https://youtube.com/@yourchannel
**Email**: mailto:your.email@example.com

## Available FontAwesome Icons

```yaml
fab fa-linkedin      # LinkedIn
fab fa-orcid         # ORCID  
fas fa-book          # ArXiV
fab fa-youtube       # YouTube
fas fa-envelope      # Email
fab fa-twitter       # Twitter
fab fa-github        # GitHub
fab fa-researchgate  # ResearchGate
```

## Photo Guidelines

- **Format**: JPG, PNG, or SVG
- **Size**: 280×280 pixels works best
- **File size**: Keep under 100KB
- **Content**: Professional headshot or portrait
- **Location**: `static/images/profile.jpg`

## Testing Changes

1. Edit `content/_index.md`
2. Save the file
3. Refresh your browser (or it auto-refreshes if Hugo server is running)
4. Changes appear immediately!

## Common Edits

### Hide recent publications
```yaml
recentPubs:
  enable: false
```

### Show more publications
```yaml
recentPubs:
  count: 10  # Instead of 5
```

### Add another social link
```yaml
social:
  links:
    # ... existing links ...
    - name: "GitHub"
      url: "https://github.com/yourprofile"
      icon: "fab fa-github"
```

### Remove a social link
Delete the entire block (including the `-` and all lines under it).

## Verify It's Working

After editing:
1. Check that the file saved
2. Hugo server should auto-refresh
3. Reload your browser
4. Should see your changes immediately

## If Changes Don't Appear

1. **Check file saved** - Look at file modification time
2. **Check syntax** - YAML must be exact (colons, indentation)
3. **Refresh browser** - Ctrl+R or Cmd+R
4. **Clear cache** - Ctrl+Shift+Delete
5. **Restart server** - Ctrl+C then `hugo server`

## YAML Syntax Tips

- **Indentation matters** - Use spaces (not tabs)
- **Colons** - Always include `:` after field names
- **Quotes** - URLs should be in quotes
- **Pipes** - `|` for multi-line text (keep indentation)
- **Dashes** - `-` starts a list item

## Example Complete Profile

```yaml
---
title: "Home"
date: 2024-01-01
description: "My academic website"

profile:
  enable: true
  title: "Dr. Jane Smith"
  subtitle: "Machine Learning Researcher"
  image: "/images/profile.jpg"
  bio: |
    I am a passionate researcher focused on developing
    efficient machine learning algorithms.
    I hold a PhD in Computer Science and publish
    regularly in top-tier conferences.

social:
  enable: true
  links:
    - name: "LinkedIn"
      url: "https://linkedin.com/in/janesmith"
      icon: "fab fa-linkedin"
    - name: "ORCID"
      url: "https://orcid.org/0000-0001-2345-6789"
      icon: "fab fa-orcid"
    - name: "ArXiV"
      url: "https://arxiv.org/a/smith_j"
      icon: "fas fa-book"
    - name: "YouTube"
      url: "https://youtube.com/@janesmith"
      icon: "fab fa-youtube"
    - name: "Email"
      url: "mailto:jane@example.com"
      icon: "fas fa-envelope"

recentPubs:
  enable: true
  count: 5
  title: "Recent Publications"
---
```

## Need Help?

See `HOME_PAGE_SETUP.md` for detailed instructions.
