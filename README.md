# Md. Razib Islam – Editable CV

This is an editable, GitHub Pages–ready CV website. The CV content is written directly in `index.html`; the design is in `styles.css`; the profile photo is `assets/profile.jpg`.

## Edit the CV

1. Open `index.html` in a text/code editor (for example, VS Code).
2. Find the section you want to change, such as `Professional Experience`, `Education`, `Address`, or `Personal Information`.
3. Edit the text inside the relevant HTML tags.
4. To add another job, copy one `<div class="card"> ... </div>` block inside the `Professional Experience` section and change its company name and duration. Remove a block to delete an experience.
5. To change the photo, replace `assets/profile.jpg` with your new image and keep the same filename. Alternatively, update the image path in `index.html`. Use a portrait image for best results.
6. Change colors, font sizes, spacing, and layout in `styles.css`.

## Preview / PDF

Open `index.html` in a browser. Press **Download / Save as PDF**, then choose **Save as PDF** in the print dialog. For an A4 CV, keep paper size A4, margins default/none, and enable background graphics.

## Publish with GitHub Pages

Upload the complete contents of this folder to the root of a GitHub repository. In GitHub, open **Settings → Pages**, select **Deploy from a branch**, choose the `main` branch and `/ (root)`, then save. GitHub Pages will publish `index.html`.

## Project structure

- `index.html` – all editable CV text and sections
- `styles.css` – design, colors, font sizes, responsive and print layout
- `assets/profile.jpg` – replaceable profile photo
