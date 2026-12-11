# Navya's Hogwarts-Inspired Portfolio

A responsive, multi-page portfolio built with HTML5, CSS3, and vanilla JavaScript.

## Folder structure

```text
portfolio/
├── index.html
├── about.html
├── skills.html
├── projects.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── castle-silhouette.svg
│   └── profile.jpg  (add your own photograph)
└── README.md
```

## Add your profile photograph

1. Choose a photograph you are comfortable publishing.
2. Copy it into the `images` folder.
3. Rename it exactly `profile.jpg`.
4. The About page will display it automatically.

The site includes a CSS/SVG castle silhouette illustration, so it does not depend on copyrighted Harry Potter character or film images. Replace or supplement it only with imagery you have permission to use.

## Run in VS Code

1. Extract the ZIP file.
2. Open the `navya_hogwarts_portfolio` folder in VS Code.
3. Open `index.html` in your browser, or use the Live Server extension.
4. Navigate between pages using the top navigation.

## Edit your content

- Personal introduction: `about.html`
- Skills: `skills.html`
- Project titles, descriptions, and repository links: `projects.html`
- Social links and contact form: `contact.html`
- Homepage hero: `index.html`
- Colors, fonts, spacing, and responsive layout: `css/style.css`
- Menu, reveal animations, and demo form behavior: `js/script.js`

## Contact form setup

The contact form currently performs browser validation and displays an honest demo message. It does not send email. Before publishing, connect it to a trusted form backend/service or build a secure server-side endpoint. Do not put private API keys in front-end JavaScript.

## Publish with GitHub Pages

1. Create a GitHub repository for the portfolio.
2. Upload all files and folders, preserving the folder structure.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select your main branch and the root folder, then save.
6. Wait for GitHub Pages to publish the site and open the provided URL.

## Notes

- The site uses Google Fonts when internet access is available; fallback fonts are included.
- The cursor is untouched: no custom cursor, cursor trail, or cursor-following effects.
- Motion effects respect `prefers-reduced-motion`.
- All external project and social links open in a new tab with `rel="noopener noreferrer"`.
- Review every page and link before publishing.
