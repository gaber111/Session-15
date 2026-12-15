![Session 15 – School Clinic Rebuilt on the Bootstrap Grid](banner.jpg)

# Session 15 – School Clinic Rebuilt on the Bootstrap Grid

**The clinic design rebuilt with Bootstrap rows, columns and cards instead of hand-written flex CSS.**

![HTML5](https://img.shields.io/badge/HTML5-1f2937?style=flat-square) ![Bootstrap 6.0.0-alpha.2](https://img.shields.io/badge/Bootstrap%206.0.0-alpha.2-1f2937?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-1f2937?style=flat-square)

🔗 **Live demo:** [https://gaber111.github.io/Session-15/](https://gaber111.github.io/Session-15/)

## 📖 1. Project Overview

This session took the school clinic page from Session 13 and rebuilt it on Bootstrap.

The hand-written flex rows are replaced by `row` and `col-*` classes, the cards come from the Bootstrap component set, and the page keeps the original design: hero with an overlay, services, doctors, footer. Web fonts are loaded from the project folder so the typography matches the design.

## 📁 2. Project Structure

```text
📦 Session-15
 ┣ 📜 NOTES.pdf
 ┣ 📜 OUTPUT.pdf
 ┣ 📜 index.html
 ┣ 📂 css/
 ┃ ┣ 📜 bootstrap.min.css
 ┃ ┣ 📜 fonts
 ┃ ┗ 📜 style.css
 ┣ 📂 img/
 ┃ ┣ 📜 clinic.png
 ┃ ┣ 📜 dental-care.png
 ┃ ┣ 📜 doctor.png
 ┃ ┣ 📜 first-aid.png
 ┃ ┣ 📜 health-education.png
 ┃ ┣ 📜 hero.jpg
 ┃ ┣ 📜 lg-1100.png
 ┃ ┣ 📜 logo.png
 ┃ ┣ 📜 md-800.png
 ┃ ┣ 📜 path-62.png
 ┃ ┣ 📜 services-bg.png
 ┃ ┣ 📜 sm-600.png
 ┃ ┣ 📜 student-insurance.png
 ┃ ┣ 📜 xl-1400.png
 ┃ ┗ 📜 xs-375.png
 ┣ 📂 js/
 ┃ ┗ 📜 bootstrap.bundle.min.js
```

### File Description

| File / Folder | Description |
| --- | --- |
| `NOTES.pdf` | Written notes for the session. |
| `OUTPUT.pdf` | Rendered output of the page. |
| `index.html` | Page markup. |
| `css/` | Stylesheets. |
| `img/` | Images used by the page. |
| `js/` | Scripts. |

## 🛠️ 3. Concepts Used

### 3.1 Responsive columns

Each block declares its width per breakpoint: full width on a phone, half on a tablet, a quarter on a desktop. The grid does the reflowing that the earlier version did with media queries.

| Tag / Property | Description |
| --- | --- |
| `col-12` | Full width on the smallest screen. |
| `md:col-6 / lg:col-3` | Half, then a quarter, from the breakpoint up. |
| `row` | The flex line the columns live in. |

```html
<div class="col-12 md:col-6">
                    <h3 class="clinic-sub">The school clinic services</h3>
                    <p class="clinic-text">
                        Conducting periodic checks for students. Implementing vaccination
                        programs to prevent diseases, according to the instructions of the
                        Ministry of Health. Follow-up of sick cases and contact with parents
                        to attend if the case requires. Providing a healthy environment in
                        the school community.
                    </p>
               
```

### 3.2 Bootstrap cards

The service cards use the framework card component: a card body, a title and text, with the custom styling layered on top.

| Tag / Property | Description |
| --- | --- |
| `card` | The component wrapper. |
| `card-body / card-title / card-text` | The inner parts. |

```html
<article class="card service-card h-100">
                        <img class="card-img-top" src="img/first-aid.png" alt="First aids">
                        <div class="card-body">
                            <h4 class="card-title">First Aids</h4>
                            <p class="card-text">
                                Providing general safety and first aid supplies. Conducting the
                                necessary first aid and referring emergency cases to hospitals
                                when necessary.
                            </p>
                        </div
```

### 3.3 Web fonts

The design uses two web fonts, declared with `@font-face` and loaded from the local `fonts` folder, so the page keeps its typography offline.

| Tag / Property | Description |
| --- | --- |
| `@font-face` | Declares a font family from a file. |
| `font-display` | Controls how the text renders while the font loads. |

```css
/* ============ 0) Fonts (downloaded, not from a CDN) ============ */
@font-face {
    font-family: 'Comfortaa';
    src: url(fonts/comfortaa-latin.woff2) format('woff2');
    font-weight: 300 700;
    font-display: swap;
}
```

### 3.4 Overlay hero

The hero keeps the layered look from the earlier version, with the text block positioned over the photograph.

| Tag / Property | Description |
| --- | --- |
| `position: absolute` | Places the text over the image. |
| `z-index` | Keeps the text in front. |

```css
.section-title::after {
    content: "";
    position: absolute;
    left: 50%;
    bottom: 0;
    width: 180px;
    height: 6px;
    margin-left: -90px;
    background-color: #e98317;
}
```

## ✅ 4. What I Learned

- Rebuilding an existing design on the grid instead of custom flex rows.
- Reading which column class a layout needs at each breakpoint.
- Shipping web fonts with the project.
- Layering a text block over a hero image.

## 🧰 5. Technologies

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure |
| Bootstrap 6.0.0-alpha.2 | Grid and card components |
| CSS3 | Custom styling and fonts |

## 🖼️ 6. Screenshots

| Desktop | Mobile |
| --- | --- |
| ![Desktop](screenshot.jpg) | ![Mobile](mobile.jpg) |

## ▶️ 7. How to Run

Open `index.html` in any modern browser — no install and no build step.

The Bootstrap JavaScript bundle is an ES module, which browsers block on `file://`. The page handles that by falling back to the CDN copy, and if you prefer to serve it locally:

```bash
python3 -m http.server
# then open http://localhost:8000
```

## 👤 Author

**Ahmed Gaber** — Computer Science Student

<p>
  <a href="https://github.com/gaber111"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-gaber111-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ahmed-gaber-0424bb344"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Ahmed%20Gaber-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ahmed.kh.gaber@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ahmed.kh.gaber%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

- GitHub: [github.com/gaber111](https://github.com/gaber111)
- LinkedIn: [ahmed-gaber-0424bb344](https://www.linkedin.com/in/ahmed-gaber-0424bb344)
- Email: [ahmed.kh.gaber@gmail.com](mailto:ahmed.kh.gaber@gmail.com)

---

*Course work for the Creativa Front-End track.*
