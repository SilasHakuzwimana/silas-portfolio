# Silas HAKUZWIMANA — Portfolio

Personal portfolio website of Silas HAKUZWIMANA, full-stack software engineer
in Kigali, Rwanda, and Computer Engineering student at the University of
Rwanda — College of Science and Technology.

**Live site:** https://silas-portfolio-sooty.vercel.app

## Contents

```
/
├── index.html                  # Single-page site
├── css/portfolio-css.css       # Styles
├── js/portfolio-js.js          # Mobile menu, case-study tabs, scroll reveal, footer year
├── silas-hakuzwimana-cv.pdf    # CV linked from the site
└── README.md
```

The site is plain HTML, CSS and JavaScript with no build step. The only
external resource is Google Fonts (Syne, DM Sans, JetBrains Mono).

## Sections

| Section          | What it shows                                                            |
| ---------------- | ------------------------------------------------------------------------ |
| Hero             | Name, role, short introduction, links to projects and CV                 |
| About            | Background: studies, current role, teaching experience                   |
| Skills           | Tools grouped by area                                                    |
| Projects         | Selected projects with stack, status and links to live sites and source  |
| Case studies     | Solertia Novarum platform and GS Mareba IMS in more depth                |
| Experience       | Work and education timeline                                              |
| Certifications   | Courses and certificates with issuer and status                          |
| Contact          | Email, phone, GitHub, LinkedIn, CV                                       |

## Content principles

- Every project links to its source code or live site where one exists.
- Team and coursework projects name the people they were built with.
- Numbers are stated with their context (for example, pass rates are for the
  classes taught; time savings are marked as estimates).
- Cisco Networking Academy CCNA courses are described as course certificates,
  not as the Cisco CCNA certification.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

The site is deployed on Vercel as a static site. Any static host works
(GitHub Pages, Netlify): upload the repository contents as they are.

## Accessibility

- Skip link, semantic landmarks and heading order
- Keyboard-operable mobile menu and case-study tabs (ARIA tab pattern)
- Text contrast meets WCAG AA
- Animations are turned off when the visitor prefers reduced motion

## Contact

hakusilas@gmail.com · [GitHub](https://github.com/SilasHakuzwimana) ·
[LinkedIn](https://www.linkedin.com/in/silashakuzwimana)
