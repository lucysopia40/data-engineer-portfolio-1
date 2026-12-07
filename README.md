# Lucy Sopia | Portfolio

Personal portfolio for Lucy Sopia, a BI and data analyst/Engineer in Nairobi, Kenya. It shows selected analytics and applied AI work, skills, experience and education.

Live site: https://data-engineer-portfolio-1.netlify.app/

## What's in this folder

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: content, styles and layout in one file. No build step. |
| `Lucy-Sopia-CV.pdf` | The CV linked from the "Download CV" buttons. |
| `README.md` | This file. |

## Run it locally

Open `index.html` in a browser. Nothing needs installing.

The page loads the Archivo font from Google Fonts, so it needs an internet connection to look right. Offline, it falls back to a system font.

## Deploy

The site is plain HTML, so it can be hosted anywhere that serves static files.

On Netlify, drag the folder onto https://app.netlify.com/drop. To update the site later, open the project's **Deploys** page and drop the updated folder again.

## Update the content

All text is in `index.html`. Search for the section you want to change:

- **Selected work:** each project is an `<article class="case">` block.
- **Experience:** each job is an `<li class="job">` block.
- **Skills:** the `<dl class="skills">` list.
- **Career route in the hero:** the `<ol class="route">` list.
- **Colours:** the variables at the top of the `<style>` block, under `:root`.
- **CV:** replace `Lucy-Sopia-CV.pdf` with the new file, keeping the same name so the links still work.

## Notes

- Dashboards and models built at BasiGo used internal company data, so they are described but not shown.
- Contact is by email and LinkedIn. There is no contact form.
