# The Seerah Project

# The Life of Prophet Muhammad ﷺ
## From Birth to 40 Years of Age

This project presents the early life and character of Prophet Muhammad ﷺ from his birth until the age of forty, immediately before the beginning of his prophetic mission.

The website was developed as a university educational project using HTML5, CSS3, and Vanilla JavaScript. It provides a chronological overview of significant events in the Prophet's early life through a modern, responsive, and accessible user interface.

---

## Project Features

- **Chronological Biography Timeline**: Details key milestones in the early life of the Prophet ﷺ up to the First Revelation in 610 CE at the age of forty.
- **Premium UI/UX Design**: Uses a custom-refined emerald green and sand-gold color palette with clean museum-style typography (Cinzel and Inter).
- **Responsive Navigation**: Features a glassmorphic sticky header that shrinks on scroll and dynamically tracks sections via a custom Scroll Spy algorithm. Includes an accessible mobile hamburger drawer.
- **Subtle Visual Interactions**: Scroll reveal fade animations (Fade Up, Fade Left, Fade Right, Fade In) built via native Intersection Observer API, featuring staggered container displays.
- **Performance Optimized**: Achieves a smooth 60 FPS scrolling experience using `requestAnimationFrame` and throttled event capture. Includes cached selectors and passive listeners.
- **High Accessibility**: Includes focus-visible borders, Escape-key mobile menu closures, keyboard focus loop trapping inside the mobile menu drawer, and reduced motion capabilities using `@media (prefers-reduced-motion: reduce)`.
- **Custom Loading Screen**: A lightweight screen loader that fades out dynamically on page load to prevent content flashing.
- **Scroll Progress & Return**: Locked page reading progress indicator and a floating return-to-top scroll button with focus restoration.
- **Production Ready**: Completely static HTML5/CSS3/ES6 structure equipped with SEO tags, canonical routes, Open Graph metadata, SVG favicon, custom 404 page, robots exclusion, and XML sitemaps.

---

## Technologies Used

- **HTML5**: Semantic tags, accessible attributes, and metadata.
- **CSS3**: Custom theme properties, layouts (flex, grid), smooth viewport transitions, animations, and media triggers.
- **JavaScript (ES6)**: Vanilla DOM manipulation, Intersection Observer API, and throttled event handlers. No external libraries or heavy dependencies.

---

## Folder Structure

```text
seerah/
│
├── index.html          # Main academic biography page
├── 404.html            # Custom error fallback page
├── favicon.svg         # Theme icon (8-point Islamic star & open book)
├── robots.txt          # Search engine crawler indexing parameters
├── sitemap.xml         # Site page prioritization index
├── README.md           # Documentation guide
│
├── css/
│   └── style.css       # Layout variables, animations, and media overrides
│
├── js/
│   └── main.js         # Navigation triggers, reveals, and performance loaders
│
└── assets/
    ├── images/         # Storage for chronological pictures
    └── icons/          # Storage for SVG graphics and layouts
```

---

## Installation & Running Locally

### Direct Viewing
Open the [index.html](index.html) file directly in any modern web browser.

### Local Development Server
To preview the website exactly as it would behave in a production server (with loading states and scroll speeds), run a simple Python server inside the root `seerah/` folder:
```bash
python -m http.server 8000
```
Then navigate to: `http://localhost:8000`.

---

## Deployment on GitHub Pages

The website is fully compatible with GitHub Pages as a static site:

1. Create a repository on GitHub (e.g., `seerah`).
2. Initialize git and commit your files:
   ```bash
   git init
   git add .
   git commit -m "Initial release of The Seerah Project"
   ```
3. Link your local directory to the remote GitHub repository:
   ```bash
   git remote add origin https://github.com/your-username/seerah.git
   git branch -M main
   git push -u origin main
   ```
4. Navigate to the repository settings on GitHub, select **Pages** on the left menu, and set the build source branch to `main` (root folder). Save settings.
5. Your project will be live at: `https://your-username.github.io/seerah/`.

---

## Academic References

- The Holy Quran

- Al-Bukhari, Muhammad ibn Isma'il.
  *Sahih al-Bukhari.*

- Muslim ibn al-Hajjaj.
  *Sahih Muslim.*

- Al-Mubarakpuri, Safi-ur-Rahman.
  *Ar-Raheeq Al-Makhtum (The Sealed Nectar).*

- Ibn Hisham.
  *Sirat Rasul Allah.*

- Lings, Martin.
  *Muhammad: His Life Based on the Earliest Sources.*
  Inner Traditions International.

---

## Credits & License

Designed and developed as a non-profit educational resources project. Created with dedication, academic rigor, and respect.
All code and text materials are distributed under standard educational open-source guidelines.
