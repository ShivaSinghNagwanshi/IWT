# Experiment 22: GitHub Pages Deployment Steps

Source folder: `experiment-22-deployment-site/` (`index.html` and `assets/`).

1. Create a public repository on GitHub (for example `iwt-lab-site`).
2. Push the static folder contents from PowerShell:

```powershell
cd experiment-22-deployment-site
git init
git add index.html assets/
git commit -m "Deploy CSE portfolio to GitHub Pages"
git branch -M main
git remote add origin https://github.com/shivasinghnagwanshi/iwt-lab-site.git
git push -u origin main
```

3. Open repository **Settings -> Pages**, choose **Deploy from a branch**, select `main` branch and `/ (root)` folder, and save.
4. Verified all relative links (`#overview`, `#projects`, `#stack`, `#deploy-cli`, `#contact`) and images (`assets/campus_walkway.jpg`, `assets/computer_lab.jpg`) load cleanly.
