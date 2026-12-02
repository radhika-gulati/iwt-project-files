# Practical 22: GitHub Pages Deployment Guide

1. Create a public GitHub repository (e.g., `iwt-portfolio`).
2. Initialize Git inside `Practical_22_GitHub_Pages_Deploy`:
   ```bash
   git init
   git add .
   git commit -m "Deploy IWT static website"
   git branch -M main
   git remote add origin https://github.com/radhikagulati/iwt-portfolio.git
   git push -u origin main
   ```
3. Open **Repository Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`)** and save.
4. Access your live site at `https://<username>.github.io/iwt-portfolio/`.
