# GitHub Pages Deployment Guide

This folder is prepared for GitHub Pages.

## What is here

- `index.html`: the deploy-ready `Aruna-Mahat` digital twin simulator

## Fastest GitHub Pages path

If this project is in a GitHub repository:

1. Push the `docs/` folder to GitHub
2. Open the repository on GitHub
3. Go to `Settings`
4. Open `Pages`
5. Under `Build and deployment`, choose:
   - `Source`: `Deploy from a branch`
   - `Branch`: your main branch
   - `Folder`: `/docs`
6. Save

GitHub will publish the site and give you a URL like:

`https://your-username.github.io/your-repo-name/`

## What to upload

Only the `docs/` folder is needed for GitHub Pages hosting.

## Local structure

- `/docs/index.html`

## Notes

- If you later improve the simulator in `data/binary_exomoon_simulation.html`, copy the updated file into `docs/index.html` before publishing again.
- GitHub Pages can take a minute or two to refresh after changes.
