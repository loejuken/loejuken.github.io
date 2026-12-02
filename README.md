# Georgia Tech Electrical Engineering Portfolio — Joseph Luken

Personal portfolio website for **Joseph Luken** (Georgia Institute of Technology, B.S. in Electrical Engineering, Planned Graduation: Spring 2029).

---

## Repository Structure

```text
loejuken.github.io/
├── index.html            <-- Main portfolio page
├── discovery.html        <-- Standalone Discovery Project page
├── .nojekyll             <-- Tells GitHub Pages to serve all files directly
├── README.md             <-- Setup instructions
├── portfolio-data.json   <-- Content backup
└── assets/
    ├── profile.jpg       <-- Profile photo
    ├── resume.pdf        <-- Resume PDF
    └── discovery/        <-- Hardware photos for the TrackPoint Keyboard
```

---

## How to Host on GitHub Pages

1. Create a public repository named `loejuken.github.io` on GitHub.
2. Open a terminal inside this extracted folder and run:

```bash
git init
git add .
git commit -m "Deploy portfolio and discovery project page"
git branch -M main
git remote add origin https://github.com/loejuken/loejuken.github.io.git
git push -u origin main
```

3. Visit **https://loejuken.github.io** (and **https://loejuken.github.io/discovery.html** for your Discovery Project page).
