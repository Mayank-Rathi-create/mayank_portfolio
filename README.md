# Mayank Rathhi — Portfolio

A calm, technical, high-performance personal portfolio website built with semantic HTML5, modern CSS, and clean accessibility practices. Designed for zero-config static deployment on **Vercel**.

---

## How to Deploy on Vercel

This repository is ready for Vercel out of the box with no build step required:

### Option 1: Deploy via GitHub (Recommended)
1. Push your repository to **GitHub**:
   ```bash
   git add .
   git commit -m "Update portfolio"
   git push origin main
   ```
2. Go to [vercel.com](https://vercel.com) and import your **`mayank_portfolio`** repository.
3. Keep the default settings:
   - **Framework Preset**: *Other* (auto-detected Static Site)
   - **Root Directory**: `./`
   - **Build Command**: *Leave empty*
   - **Output Directory**: *Leave empty*
4. Click **Deploy**.

### Option 2: Deploy using Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

---

## Project Structure

```
mayank_portfolio/
├── index.html            # Production entry point for Vercel (semantic HTML5, SEO & a11y)
├── vercel.json           # Vercel deployment headers and routing configuration
├── build.py              # Generator script to sync data/portfolio.json into index.html
├── .gitignore            # Git ignore rules for Python cache, editors, and Vercel
│
├── data/
│   └── portfolio.json    # Centralized data source for profile, skills, projects, and learning
│
├── css/
│   └── style.css         # High-contrast, responsive dark theme design system
│
└── js/
    └── main.js           # Accessible mobile menu, clipboard email copy & dynamic year
```

---

## Customizing Content

All personal content lives in **`data/portfolio.json`**:
- **`profile`**: Name, headline, bio, about, email, and social profiles.
- **`skills`**: Categorized into Programming, Web & Tools, and Current Focus.
- **`projects`**: Project titles, descriptions, demonstrated focus areas, stack tags, and URLs.
- **`learning_dispatches`**: Ongoing learning topics, active status, and focus descriptions.

After editing `data/portfolio.json`, regenerate `index.html`:
```bash
python build.py
```

---

## Running Locally

- **VS Code**: Install the *Live Server* extension and open `index.html`.
- **Python Built-in Server**:
  ```bash
  python -m http.server 3000
  ```
  Then visit `http://localhost:3000`.

---

## Author
**Mayank Rathhi** — First-year Computer Science Engineering student exploring cybersecurity.
