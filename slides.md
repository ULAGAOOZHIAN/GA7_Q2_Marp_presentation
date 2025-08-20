---
marp: true
theme: my-theme
math: katex
paginate: true
---

---
marp: true
theme: my-theme
paginate: true
math: katex
footer: "Page $[page] / $[total]"
title: "Product Documentation (Marp)"
description: "Demo deck with custom theme, bg image, page numbers, math."
---

<!-- _class: lead -->

# Product Documentation

**Author:** Your Name  
**Email:** 24ds1000121@ds.study.iitm.ac.in

---

<!-- _class: highlight -->

## Purpose

- Maintainable docs in version control  
- One source → many outputs (HTML, PDF, PPTX)  
- Built with **Marp** and a custom theme

---

<!-- _class: bg -->
![bg](img/bg.jpg)

# Architecture Overview

- Service A → Service B → DB  
- Deployment: containerized  
- Observability: metrics, logs, traces

---

## Algorithmic Complexity (Math demo)

Inline: Sorting stage is $O(n \log n)$, scan is $O(n)$.

Block:

$$
T(n) = O(n \log n) + O(n) = O(n \log n)
$$

---

<!-- _class: invert -->

## Styling with Directives

This slide uses `_class: invert` from the custom theme.  
You can mix per-slide styles via Marp directives in comments.
