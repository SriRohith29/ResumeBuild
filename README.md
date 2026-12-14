# Srirohith S - Portfolio Website

A one-page, responsive portfolio built with plain HTML, CSS and JavaScript (no frameworks).

## Sections
Hero, At a glance, About, Skills, Projects, Education, Certifications, Contact.
Includes dark mode, mobile menu, scroll-reveal, animated counters, form validation and a back-to-top button.

## Folder structure
```
portfolio/
  index.html
  css/style.css
  js/main.js
  assets/        (images, icons, resume.pdf)
  robots.txt
  sitemap.xml
  README.md
```

## Run locally
Open `index.html` in a browser, or use the VS Code "Live Server" extension.

## Before you publish (checklist)
1. Add `assets/resume.pdf`, your photo and a CampusSelect screenshot (see `assets/PUT-YOUR-FILES-HERE.txt`).
2. Contact form: create a free form at https://formspree.io, then replace `YOUR_FORM_ID` in the `<form action>` in `index.html`.
   Until then, the form opens the visitor's email app instead.
3. Replace the placeholder domain `srirrohith29.github.io/portfolio` in `index.html` (canonical and Open Graph tags), `robots.txt` and `sitemap.xml` if yours is different.
4. Update the Semester 3 CGPA in the "At a glance" and "Education" sections when the result is out.
5. Keep the Reverse Vending Machine card high-level until the patent is filed.

## Publish on GitHub Pages
```
git init
git add .
git commit -m "Add portfolio website"
git branch -M main
git remote add origin https://github.com/SrirRohith29/portfolio.git
git push -u origin main
```
Then on GitHub: Repository > Settings > Pages > Deploy from branch > `main` / root > Save.
Your site will appear at https://srirrohith29.github.io/portfolio/ within a few minutes.

## Publish on Render (alternative)
New > Static Site > connect the repo > leave the build command empty > publish directory `.`
