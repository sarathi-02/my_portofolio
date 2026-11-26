# Sarathi L – Portfolio

A responsive, single-page portfolio website.

## Files

- `index.html` – the full website (HTML and CSS in one file)
- `sarathi_photo_v2.jpg` – profile photo, loaded by `index.html`

Keep both files in the same folder.

## Option 1: Upload through the GitHub website (easiest)

1. Sign in to https://github.com and click **New** (or go to https://github.com/new).
2. Name the repository, for example `portfolio`. Set it to **Public** and click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Drag `index.html` and `sarathi_photo_v2.jpg` into the box.
5. Scroll down, add a commit message such as "Add portfolio", and click **Commit changes**.

## Option 2: Use the command line

```bash
cd sarathi-portfolio
git init
git add .
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Publish with GitHub Pages (free live link)

1. Open your repository on GitHub and click **Settings**.
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/ (root)**, then click **Save**.
5. Wait about a minute and refresh the page. Your live link will appear at the top:

   `https://YOUR-USERNAME.github.io/portfolio/`

Add this link to your resume.

## Making changes later

Edit `index.html` on GitHub (open the file and click the pencil icon) or locally, then commit. GitHub Pages updates the live site automatically within a few minutes.
