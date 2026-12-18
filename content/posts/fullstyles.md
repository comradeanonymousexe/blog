+++
title = 'PaperMod Full Styling & Shortcode Reference'
date = '2026-11-27T04:05:00+06:00'
draft = false

# --- Taxonomy & Navigation ---
tags = ['tag1', 'tag2']
categories = ['category1']
series = ['Series Name'] # Groups multi-part posts together
aliases = ['/old-url-slug/'] # 301 redirects to this post

# --- Display & Layout Toggles ---
description = 'SEO meta description and subtitle snippet.'
summary = 'Custom summary shown on the post list card (overrides auto-truncate).'
author = 'Your Name' # Supports ['Author 1', 'Author 2']
weight = 1 # Pins post to the top of the home/list page (lower = higher)

showToc = true # Show Table of Contents
TocOpen = false # Auto-expand TOC on load
hidemeta = false # Hide date, reading time, author
hideSummary = false # Hide summary on list card
showbreadcrumbs = true # Show Home > Posts > Title trail
ShowReadingTime = true
ShowPostNavLinks = true # Next/Prev post buttons at bottom
ShowWordCount = false
UseHugoToc = true
disableShare = false
comments = false
searchHidden = false # Hide from Fuse.js search index

# --- Cover Image ---
[cover]
image = 'images/cover.png' # Relative to static/ or page bundle
alt = 'Alt text for cover image'
caption = 'Caption displayed below the cover image'
relative = false # Set true if using a page bundle (posts/my-post/index.md)
hidden = false # Hide cover on single post page while keeping it on list card
hiddenInList = false
hiddenInSingle = false

# --- Edit Link ---
[editPost]
URL = 'https://github.com/USERNAME/REPO/blob/main/content'
Text = 'Suggest Changes'
appendFilePath = true
+++

Summary text above the fold. Everything before the `more` divider appears in the list preview if `summary` isn't set in front matter.

<!--more-->

## 1. Typography & Text Formatting

Standard **bold**, *italic*, ***bold italic***, ~~strikethrough~~, and `inline code`.

Keyboard keys (PaperMod styles `<kbd>` cleanly): Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.

Subscript & Superscript (requires `unsafe = true` in goldmark config): H<sub>2</sub>O and E = mc<sup>2</sup>.

Footnote reference[^1] and another one[^named].

[^1]: Footnotes automatically render at the very bottom of the post.
[^named]: You can use words instead of numbers for footnote IDs.

---

## 2. Headings (H2–H4 for Clean TOC)

### H3 Subsection
#### H4 Sub-subsection

---

## 3. Blockquotes & Callouts

> Standard single-line blockquote.

> **Multi-paragraph Quote**
>
> Second paragraph inside the same quote block.
>
> > Nested blockquote.

PaperMod `collapse` shortcode (great for terminal logs or spoilers):

{{< collapse summary="Click to expand terminal output" >}}
```bash
$ hugo version
hugo v0.138.0+extended linux/amd64
```
{{< /collapse >}}

Raw HTML collapsible fallback:

<details>
<summary><strong>Raw HTML Collapsible Block</strong></summary>

Hidden markdown content here. Leave a blank line after `<summary>` so Markdown parses inside it.

</details>

---

## 4. Lists & Task Checklists

* Unordered item A
* Unordered item B
  * Nested item (2 spaces indent)

1. Ordered step one
2. Ordered step two

- [x] Completed task
- [ ] Pending task

---

## 5. Code Blocks & Syntax Highlighting

Inline: `sudo apt update`

Standard fenced block with language:
```python
def greet(name: str) -> str:
    return f"Hello, {name}"
```

With line numbers and highlighted lines (Chroma options):
```bash {linenos=table, hl_lines=[2, "4-5"], linenostart=10}
#!/usr/bin/env bash
echo "This line (11) is highlighted"
ls -la
echo "Lines 13 and 14"
echo "are also highlighted"
```

---

## 6. Tables

| Left-Aligned | Center-Aligned | Right-Aligned |
| :--- | :---: | ---: |
| Alpha | Beta | 100 |
| Gamma | Delta | 2,500 |

---

## 7. Links & Images

[Standard Link](https://example.com) and [Link with Title](https://example.com "Hover tooltip").

Standard Markdown image (place files in `static/images/` and reference from `/images/`):
![Alt description](/images/example.png "Optional hover title")

Hugo built-in `figure` shortcode (adds caption, alignment, and class control):
{{< figure src="/images/example.png" alt="Diagram" caption="Figure 1: System architecture" align="center" >}}

---

## 8. Built-in Hugo & PaperMod Shortcodes

### RTL Text Block (Arabic/right-to-left scripts)
{{< rtl >}}
النص العربي يظهر من اليمين إلى اليسار بشكل صحيح.
{{< /rtl >}}

### YouTube Embed (privacy-enhanced)
{{< youtube w7Ft2ymGmfc >}}

### Gist Embed
{{< gist username 7896402 >}}

---

## 9. Math (KaTeX / MathJax — if enabled in hugo.yml)

Inline math: $a^2 + b^2 = c^2$

Display block math:
$$
\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$