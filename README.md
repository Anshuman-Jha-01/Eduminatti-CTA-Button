# Eduminatti - Heritage CTA Button - Component Snippet

**Eduminatti - Heritage CTA Button** is a small, self-contained UI component built using **HTML5** and **CSS3**. It recreates the "Book a Campus Tour" style call-to-action button commonly seen on heritage boarding-school websites — a solid maroon button with serif typography, designed to feel formal and credible rather than bright and consumer-style. The component is dependency-free and can be dropped into any static site, CMS template, or component library.

## Table of Contents

* [Project Overview](#project-overview)
* [Technologies Used](#technologies-used)
* [Installation](#installation)
* [Usage](#usage)
* [Project Structure](#project-structure)
* [Customization](#customization)

---

## Project Overview

**Heritage CTA Button** is a single reusable button component developed while auditing the design patterns of top-ranking school and boarding-school websites. It reflects a branding style common to established institutions — deep maroon coloring, serif typography, and minimal corner rounding — as opposed to the rounded, sans-serif CTAs typical of modern consumer sites.

The component is designed with simplicity and portability in mind. It requires no build tools, no external libraries, and no JavaScript, making it easy to plug into any HTML page or template as-is.

---

## Technologies Used

### Frontend

* **HTML5**

  * Minimal, semantic markup.
  * Single `<button>` element.

* **CSS3**

  * Custom styling with no external dependencies.
  * Hover effects and transitions.
  * Color and typography tuned for a formal, institutional feel.

### Fonts

* Georgia (serif)

### Icons

* None

---

## Installation

### Prerequisites

You only need a modern web browser such as:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari

### Steps

1. **Clone or copy the snippet**

```bash
git clone https://github.com/Anshuman-Jha-01/Eduminatti-CTA-Button.git
cd Eduminatti-CTA-Button
```

2. **Open the project**

Simply open the `index.html` file in your browser.

Or use **VS Code Live Server**:

```bash
Right Click → Open with Live Server
```

---

## Usage

1. Update the button text to match your desired call-to-action (e.g., "Book a Campus Tour", "Schedule a Visit", "Apply Now").

2. Wrap the button in an `<a>` tag or attach an `onclick` handler to wire up navigation or a modal popup.

3. Adjust the color, font, and spacing values in the CSS to match your own brand — see [Customization](#customization) below.

---

## Project Structure

```bash
heritage-cta-button/
│
├── index.html                 # Demo page with the button embedded
│
├── public/
│   └── style.css               # Button styling (can be inlined instead)
└── README.md
```

---

## Customization

| Property | Description | Default |
|---|---|---|
| `background-color` | Base button color | `#7a1f2b` |
| `:hover background-color` | Darker shade shown on hover | `#591620` |
| `font-family` | Typeface — swap for any serif to match brand | `Georgia, serif` |
| `padding` | Button size | `12px 28px` |
| `border-radius` | Corner rounding — kept minimal for a formal look | `2px` |

---

## Acknowledgements

This component was developed as part of a UX/technical teardown of school and boarding-school website design patterns, referencing publicly visible styling conventions used by heritage institutions such as [Welham Girls' School](https://www.welhamgirls.com/). It is an original recreation built from scratch, not copied code or assets.

Together, small design details like this help institutional websites feel trustworthy and established.
