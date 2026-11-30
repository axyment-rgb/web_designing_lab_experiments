# Web Designing Lab Solutions — Sahil Gupta

A collection of 12 Web Designing Lab experiments (JCS 308), organized by experiment folder. This repository is prepared for **Sahil Gupta** (`axyment-rgb`). The project files have been rebranded from the supplied archive; deployment links below are intended destinations and are not claims that the projects are already hosted.

- **GitHub repository (after creation):** https://github.com/axyment-rgb/web-designing-lab-solutions
- **GitHub Pages (after enabling Pages):** https://axyment-rgb.github.io/web-designing-lab-solutions/
- **Contact:** axyment@gmail.com

> **Deployment note:** GitHub Pages serves static files only. Experiments 1–6 and the built React frontend in Experiment 7 can be hosted as static sites. Experiments 8–10 and 12 include Node.js servers; Experiments 9 and 12 can also use MongoDB. Those backends require a Node-capable host and environment variables. See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md).

## Experiment index

| No. | Folder | Experiment | Main technologies |
|---:|---|---|---|
| 01 | `week1-git-pages/` | Gaming Vault Portal | HTML5, CSS3, Flexbox |
| 02 | `week2-portfolio/` | Personal Developer Portfolio | HTML5, CSS3 Grid, responsive UI |
| 03 | `week3-todo-app/` | Dynamic To-Do List | JavaScript, DOM, LocalStorage |
| 04 | `week4-seo-accessibility/` | SEO and Accessibility Audit | Semantic HTML, ARIA, JavaScript |
| 05 | `week5-weather-app/` | Weather Insights Dashboard | Fetch API, async/await, Open-Meteo |
| 06 | `week6-bootstrap-blog/` | Responsive Tech/Cat Blog | Bootstrap 5, CSS |
| 07 | `week7-notes-app/` | React Notes Application | React, Vite |
| 08 | `week8-books-api/` | Books REST API | Node.js, Express |
| 09 | `week9-jwt-auth/` | JWT Authentication Portal | Node.js, Express, MongoDB, bcrypt, JWT |
| 10 | `week10-cloud-deploy/` | Static Game + Dynamic API | HTML, CSS, JavaScript, Express |
| 11 | `week11-web-optimization/` | Web Optimization | Minification, Service Worker, lazy loading |
| 12 | `week12-mern-deploy/` | MERN Snippet Manager | MongoDB, Express, React, Vite, Node.js |

## Run locally

Static experiments (1–6, and the built front-end for 7) can be opened using a local web server. For example, from the repository root:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/` and choose an experiment. For Vite development or backend projects, follow the individual instructions in [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md).

## Repository layout

Each `weekN-*` folder contains the experiment's page, styles, scripts, assets, or server/client source. `week7-notes-app/` and `week12-mern-deploy/` include React source and build assets. `week11-web-optimization/` includes the original source files and minified build outputs.

## Credits and project provenance

This repository is a rebranded continuation of the source project supplied for this reconstruction. Rebranding updates the student-facing identity and account-specific references; it does not imply that third-party libraries, images, APIs, or other externally sourced assets were authored by the repository owner. Retain any applicable third-party license and attribution notices.
