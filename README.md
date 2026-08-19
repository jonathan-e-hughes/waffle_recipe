# Classic Waffles

A small static web page for a classic waffle recipe. The recipe source is
the DOCX file in this folder, and the page uses `Waffles.jpg` as the hero
image.

Open `index.html` in a browser to view the page locally.

## Files

- `index.html` - recipe page
- `styles.css` - page styling and print layout
- `Waffles.jpg` - recipe photo
- `*.docx` - original recipe notes

## Publish With GitHub Pages

1. Create a new empty repository on GitHub, for example `waffle-recipe`.
2. Install Git for Windows or GitHub Desktop if this machine does not already
   have Git available.
3. From this folder, initialize and push the repository:

   ```powershell
   git init
   git add index.html styles.css Waffles.jpg README.md *.docx
   git commit -m "Create classic waffle recipe page"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/waffle-recipe.git
   git push -u origin main
   ```

4. In the GitHub repository, go to Settings, then Pages.
5. Under Build and deployment, choose `Deploy from a branch`.
6. Select the `main` branch and the `/ (root)` folder, then save.

The published page will usually be available at:

```text
https://YOUR-USERNAME.github.io/waffle-recipe/
```
