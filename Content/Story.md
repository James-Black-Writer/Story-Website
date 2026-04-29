# Comprehensive Markdown Showcase (H1)

This document demonstrates various Markdown elements, from basic text formatting to embedded HTML media.

---


## 1. Text Formatting (H2)

This text is **strong** (bold). 
This text is *italicized*. 
This text is ***bold and italicized***.
This text has a ~~strikethrough~~.
This is `inline code`.
You can also use HTML for things like <u>underlining</u> or <mark>highlighting</mark> text.

---

## 2. Lists

### Unordered List (H3)
* Apples
* Bananas
  * Cavendish
  * Plantain
* Oranges

### Ordered List
1. First step
2. Second step
   1. Sub-step A
   2. Sub-step B
3. Third step

### Task List
- [x] Write the Markdown file
- [x] Include HTML elements
- [ ] Test the rendering

---

## 3. Links and Images

### Links
Here is an [inline link to Google](https://www.google.com).
Here is a [reference link][1].

[1]: https://www.wikipedia.org "Wikipedia"

### Images (Standard Markdown)
![Placeholder Image](https://via.placeholder.com/400x200?text=Standard+Markdown+Image)

---

## 4. Blockquotes

> This is a blockquote. 
> It can span multiple lines.
>> And it can be nested!

---

## 5. Code Blocks

Here is a block of JavaScript code with syntax highlighting:


<div style="background-image: url('https://images.unsplash.com/photo-1550684848-fac1c5b4e853?q=80&w=2000&auto=format&fit=crop'); background-size: cover; background-position: center; padding: 40px; border-radius: 10px; color: white; text-shadow: 1px 1px 4px rgba(0,0,0,0.8);" markdown="1">

# The Ultimate Markdown & HTML Showcase

Welcome to the comprehensive demo. This entire block is wrapped in a `div` with a CSS **background image** and text shadowing for readability.

---

## 1. Inline SVG Icons

You can embed vector graphics directly into your Markdown using raw HTML `<svg>` tags.

* <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path><polyline points="22 4 12 14.01 9 11.01"></polyline></svg> **Success Icon**
* <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line></svg> **Warning Icon**
* <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"></path><line x1="7" y1="7" x2="7.01" y2="7"></line></svg> **Tag Icon**

---

## 2. Advanced Typography & Semantic Tags

Markdown and HTML work perfectly together for advanced text styling:

* **Keyboard Inputs:** Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Delete</kbd> to restart.
* **Abbreviations:** <abbr title="Hypertext Markup Language">HTML</abbr> allows for rich embedding.
* **Subscript & Superscript:** Water is H<sub>2</sub>O, and Einstein said E = mc<sup>2</sup>.
* **Highlighting:** This is a <mark style="background-color: #ffeb3b; color: black; padding: 2px 4px; border-radius: 3px;">custom highlighted</mark> word.
* **Definition Lists:**
    <dl>
      <dt><strong>Markdown</strong></dt>
      <dd>A lightweight markup language with plain-text-formatting syntax.</dd>
      <dt><strong>HTML</strong></dt>
      <dd>The standard markup language for documents designed to be displayed in a web browser.</dd>
    </dl>

---

## 3. Tables (Standard and Advanced)

### Standard Markdown Table
| Syntax      | Description | Status |
| :---        |    :----:   |   ---: |
| Header      | Title       |   ✅    |
| Paragraph   | Text        |   ✅    |

### Advanced HTML Table (With Merged Cells)
<table style="width:100%; border-collapse: collapse; background-color: rgba(0,0,0,0.6); color: white;" border="1">
  <thead>
    <tr>
      <th colspan="3" style="padding: 10px; text-align: center;">Project Timeline (Merged Columns)</th>
    </tr>
    <tr>
      <th style="padding: 8px;">Phase</th>
      <th style="padding: 8px;">Task</th>
      <th style="padding: 8px;">Deadline</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2" style="padding: 8px; text-align: center;"><strong>Design</strong></td>
      <td style="padding: 8px;">Wireframes</td>
      <td style="padding: 8px;">Oct 12</td>
    </tr>
    <tr>
      <td style="padding: 8px;">Prototyping</td>
      <td style="padding: 8px;">Oct 20</td>
    </tr>
  </tbody>
</table>

---

## 4. Rich Media Embeds

### External iFrame Map
<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3151.83543450937!2d144.95373531531615!3d-37.8172099797516!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6ad65d4c2b349649%3A0xb6899234e561db11!2sEnvato!5e0!3m2!1sen!2sus!4v1614234567890!5m2!1sen!2sus" width="100%" height="250" style="border:0; border-radius: 8px;" allowfullscreen="" loading="lazy"></iframe>

### HTML5 Video
<video width="100%" height="auto" controls style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.5);">
  <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

### Interactive Dropdown (Details/Summary)
<details style="background: rgba(255,255,255,0.1); padding: 10px; border-radius: 5px; cursor: pointer;">
  <summary style="font-weight: bold; font-size: 1.2em;">Click to reveal a hidden secret</summary>
  <p style="margin-top: 10px;">You can place blockquotes, images, or standard markdown inside here!</p>
  <blockquote>"The advance of technology is based on making it fit in so that you don't really even notice it, so it's part of everyday life."</blockquote>
</details>

---

## 5. Footnotes

Many Markdown parsers support automated footnotes. Here is a statement that requires a citation.[^1] Here is another one.[^2]

[^1]: This is the first footnote definition at the bottom of the document.
[^2]: You can include links or formatting in footnotes too!

</div>