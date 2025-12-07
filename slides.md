---
marp: true
title: Product Documentation System
author: 23f2003526@ds.study.iitm.ac.in
theme: custom-docs
paginate: true
footer: "© 2025 - Internal Use Only"
---

<style>
/* Custom Theme: clean tech-style documentation */

section {
  font-family: "Segoe UI", Helvetica, Arial, sans-serif;
  line-height: 1.45;
  padding: 40px;
}

h1, h2, h3 {
  font-weight: 700;
  color: #0b4fff;
}

code {
  background: #f2f2f2;
  padding: 4px 8px;
  border-radius: 6px;
  font-size: 0.9em;
}

footer {
  color: #888;
  font-size: 12px;
}
</style>

# 📘 Product Documentation System

**Technical Writer:**  
`23f2003526@ds.study.iitm.ac.in`

---

<!-- _class: lead -->

# Why Documentation Matters

- Reduces onboarding time
- Ensures consistent communication
- Enables scalability and maintenance
- Supports architecture and decision transparency

---

## Version-Control Friendly Documentation

We follow a documentation-as-code workflow:

```

📁 docs/
├── product-overview.md
├── api/
│     ├── auth.md
│     ├── endpoints.md
└── release-notes/

````

Tools used:

- Git for versioning
- CI for conversions (PDF, PPTX, HTML)
- Marp for presentations

---

<!-- _header: "Custom Styling Example" -->
<!-- _footer: "Slide with a background image" -->
<!-- _backgroundColor: #00000090 -->
![bg cover](https://picsum.photos/1600/900)

# Visual Storytelling with Backgrounds

Good documentation is not just text.  
It communicates architecture visually.

---

## Algorithmic Complexity Example

Inline math example:  
`O(n log n)` algorithms scale better than `O(n^2)`.

Block math example:

$$
T(n) = n + \frac{n}{2} + \frac{n}{4} + \cdots = 2n = O(n)
$$

---

## Exporting to Different Formats

```bash
# Export as PDF
marp docs.md --pdf --allow-local-files

# Export as PPTX
marp docs.md --pptx

# Export as HTML
marp docs.md -o docs.html
````

---

## Best Practices Checklist

| Area                 | Yes/No |
| -------------------- | ------ |
| Version controlled   | ✅      |
| Exportable formats   | ✅      |
| Consistent structure | ✅      |
| Mathematical clarity | ✅      |
| Custom theming       | ✅      |

---

<!-- _class: lead -->

# Thank You 👋

📩 Contact: **[23f2003526@ds.study.iitm.ac.in](mailto:23f2003526@ds.study.iitm.ac.in)**

---

