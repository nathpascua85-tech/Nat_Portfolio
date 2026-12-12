# Portfolio

A responsive, single-page developer portfolio with a dark navy theme and cyan neon glow. Built with plain HTML, CSS and JavaScript, with no frameworks or build step.

**Live site:** https://nathpascua85-tech.github.io/Nat_Portfolio/

## Features

- Sections: Home, About, Services, Skills, Certificates, Contact
- Certificate gallery with click-to-enlarge
- Typing animation in the hero
- Glowing gradient photo ring
- Animated skill bars and circular progress meters
- Active nav highlighting and smooth scrolling
- Mobile menu and back-to-top button
- Printable resume page (`resume.html`) with Print / Save as PDF
- Contact form that opens the visitor's email app
- Respects `prefers-reduced-motion`

## Project structure

```
.
├── index.html      # the whole site (HTML, CSS, JS)
├── resume.html     # printable resume
├── me.jpg          # profile photo
├── cert-*.jpg      # certificate images
└── README.md
```

## Run locally

Open `index.html` in your browser. No install needed.

## Customize

1. **Name and bio:** edit the text in `index.html`.
2. **Typing roles:** change the `roles` array in the script at the bottom.
3. **Photo:** replace `me.jpg` in the repo root with your own square photo (same file name).
4. **Skills:** change the `data-v` values (0 to 100) on each skill.
5. **Colors:** edit the CSS variables in `:root` at the top of the stylesheet.
6. **Contact form:** it uses `mailto:`. For direct delivery, set the form's `action` to a [Formspree](https://formspree.io) URL and use `method="POST"`.

## Deploy to GitHub Pages

1. Create a repository (this one is named `Nat_Portfolio`).
2. Upload these files to the `main` branch.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://nathpascua85-tech.github.io/Nat_Portfolio/` within a few minutes.

## License

MIT. Free to use and adapt.
