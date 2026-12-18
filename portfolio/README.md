# My Portfolio Website

A single-page, scroll-down portfolio built with plain HTML, CSS and JavaScript.

## Folder structure

```
portfolio/
├── index.html
├── style.css
├── script.js
├── images/
│   └── profile.jpg      <-- put your photo here (create the images folder)
└── README.md
```

## 1. Edit your content (in VS Code)

1. Install VS Code: https://code.visualstudio.com
2. Open the `portfolio` folder (File > Open Folder).
3. Install the **Live Server** extension, then right-click `index.html` > **Open with Live Server** to preview.
4. In `index.html`, search (Ctrl+F) for these and replace them:
   - `YOUR NAME`, `YOUR FULL NAME`
   - `YOUR-USERNAME` (GitHub and LinkedIn links)
   - `youremail@example.com`, the phone number, the location
   - School names, dates, skills, projects, work experience
5. In `script.js`, edit the `roles` list at the top (the typing effect in the hero).
6. Add your photo as `images/profile.jpg`. Project screenshots can go in `images/` too; replace the `<div class="project-img">` text with `<img src="images/project1.jpg" alt="Project 1">`.

## 2. Contact form (optional but nice)

1. Sign up free at https://formspree.io and create a form.
2. Copy your form ID and replace `YOUR_FORM_ID` in the `action` of the form in `index.html`.

## 3. Deploy free with GitHub Pages

1. Create a GitHub account and a new **public** repository named `YOUR-USERNAME.github.io` (this gives you the clean URL `https://YOUR-USERNAME.github.io`).
2. Upload your files:
   - Easiest: on the repo page click **Add file > Upload files**, drag in everything inside the `portfolio` folder, then **Commit changes**.
   - Or with Git in VS Code's terminal:
     ```
     git init
     git add .
     git commit -m "Add portfolio"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
     git push -u origin main
     ```
3. In the repo go to **Settings > Pages**, set Source to **Deploy from a branch**, choose **main** and **/(root)**, then **Save**.
4. Wait 1-2 minutes. Your site is live at `https://YOUR-USERNAME.github.io`.

Alternatives: Netlify Drop (https://app.netlify.com/drop) or Vercel also work by uploading the folder.

## Requirements checklist

- [ ] GitHub account (profile link)
- [ ] LinkedIn profile completed (profile link)
- [ ] Portfolio deployed online (live link)
