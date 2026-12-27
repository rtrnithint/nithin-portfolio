# Nithin T - Data Analyst Portfolio

A static portfolio site (plain HTML, CSS, and JavaScript). No build step.

## Structure
- `index.html`: the whole site (styles and scripts included)
- `assets/images/`: dashboard screenshots shown in each project gallery
- `assets/Nithin_T_Data_Analyst_Resume.pdf`: the file behind the "Download CV" buttons
- `vercel.json`: caching rules for Vercel

## Deploy on Vercel
1. Push this folder to a GitHub repository (or use `vercel` from the CLI inside it).
2. In Vercel choose **Add New > Project** and import the repository.
3. Framework Preset: **Other**. Build Command: leave empty. Output Directory: leave empty (root).
4. Deploy.

## Editing
- To replace the resume, overwrite the PDF in `assets/` and keep the same file name.
- The contact form sends through Web3Forms. The access key is inside `index.html` (search for `access_key`).
