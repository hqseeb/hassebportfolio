# Abdul Haseeb — Professional IT Portfolio

A professional, immersive IT portfolio website for **Abdul Haseeb** — Web Developer (HTML · CSS · JavaScript), built as part of the *Professional IT Portfolio Development & Web Deployment* additional learning activity (Parallel and Distributed Computing, Department of Software Engineering, University of Sindh, Jamshoro).

🔗 **Live website:** https://hassebportfolio-haseeb-6cda.vercel.app/

## 🚀 How to Run

No build step or dependencies are required — the site is a **single self-contained `index.html`**:

```bash
# Option 1: just open it
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux

# Option 2: serve it (recommended)
python -m http.server 8000
# then visit http://localhost:8000
```

## 📦 What's Inside

Everything is embedded inside `index.html` — the CV PDF and all three project pages are included as base64 data, so the single file works offline and needs no extra assets:

| Embedded asset | How visitors use it |
|---|---|
| CV (`CV_Abdul_Haseeb.pdf`) | "View CV" opens it; "Download CV" saves it |
| **card.html** — Tash, Play On-Chain (card game with playable Teen Patti & Andar Bahar) | "Open live project" → fullscreen viewer + open-in-new-tab |
| **emerald-ruby-story.html** — Emerald & Ruby (3D scroll-told gemstone story) | Same |
| **usmonia.html** — Sultana-e-Usmonia (immersive Ottoman Empire journey) | Same |

## 🧭 Portfolio Sections

All 14 required sections from the task brief are included:

1. **Home / Hero** — name, headline, introduction, avatar, navigation
2. **About Me** — biography, motivation, strengths, interests, career direction
3. **Career Objective** — professional goals and preferred specialization
4. **Education** — University of Sindh, Jamshoro (BS Software Engineering)
5. **Technical Skills** — HTML5, CSS3, JavaScript, three.js/WebGL, GSAP, Git, deployment tools
6. **Projects Portfolio** — 3 live projects, each opening directly from the site
7. **Project Case Study** — featured deep dive on Tash
8. **Experience / Training** — academic experience and self-directed project work
9. **Certifications & Courses** — professional CV access; ongoing learning stated honestly
10. **Achievements & Awards** — authentic milestones
11. **Resume / CV** — clearly labeled View / Download CV buttons
12. **GitHub & Professional Profiles** — repository and deployment links
13. **Contact Section** — email, contact form (mailto), invitation to connect
14. **Navigation & Footer** — consistent menu, working links, copyright

## 🛠 Tech Stack

- **HTML5, CSS3, JavaScript (ES6+)** — vanilla, no frameworks, no build pipeline
- Liquid glassmorphism design (backdrop-filter glass surfaces, navy/brown/silver palette)
- Google Fonts (Montserrat, Poppins)
- Responsive layout for desktop, tablet and mobile
- Accessibility: semantic headings, alt text, keyboard-friendly navigation
- Projects use three.js, GSAP, anime.js and Lenis via CDN for motion

## 🌐 Deployment

The repository is deployed on **Vercel** — the live production website is publicly accessible over HTTPS.

## 📄 Submission Links

- **GitHub repository:** https://github.com/hqseeb/hassebportfolio
- **Live website:** https://hassebportfolio-haseeb-6cda.vercel.app/

## 👤 Author

**Abdul Haseeb**
Software Engineering Student · University of Sindh, Jamshoro
- GitHub: [hqseeb](https://github.com/hqseeb)
- Email: hahaseeb74@gmail.com
