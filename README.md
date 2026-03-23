```markdown
# Bento Grid – Frontend Mentor Challenge

This project is a solution to the **Frontend Mentor Bento Grid challenge**. It demonstrates responsive layout techniques using **CSS Grid**, **Flexbox**, and modern styling practices. The design showcases a marketing landing page with multiple cards highlighting features of a social media AI tool.

---

## 🚀 Features

- **Responsive Grid Layout**  
  Built with CSS Grid, adapting from a 4‑column desktop layout to a single‑column mobile layout.

- **Reusable Card Components**  
  Each feature is presented in a styled card with consistent padding, rounded corners, and background colors.

- **Modern Styling**  
  Uses HSL color values, box shadows, and flexible typography for a clean, modern look.

- **Accessibility**  
  Semantic HTML tags (`<h1>`, `<p>`, `<footer>`) and descriptive `alt` attributes for images.

---

## 📂 Project Structure

.
├── index.html
├── styles.css
└── images/

## 🖼️ Layout Overview

### Desktop (≥ 768px)
- 4‑column grid with defined **grid areas**:
  ```
  "creation hero hero optimize"
  "creation accounts schedule optimize"
  "ai stats growth growth"
  ```

### Mobile (< 768px)
- Single column stack:
  ```
  "hero"
  "creation"
  "accounts"
  "schedule"
  "optimize"
  "ai"
  "stats"
  "growth"
  ```

## 📱 Responsiveness

- Uses **media queries** at `max-width: 768px` to switch to mobile layout.
- Grid areas are redefined for stacking.
- Margins and padding adjusted for smaller screens.


## 🙌 Attribution

- Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge)  
- Coded by [Musa Okanlawon Shuaib (FIDEX)](https://github.com/MusaShuaib)

---

## 📌 Notes

- This project focuses on **layout and styling** only.  
- No JavaScript functionality is included.  
- Images are provided by Frontend Mentor challenge assets.