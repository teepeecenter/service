# Teepee Tuition Centre website

Website for Teepee Tuition Centre, Chalappuram, Nadapuram. Online and offline classes, KG to Class 12.
Available in English and Malayalam. Every enquiry button opens WhatsApp (8113849496) with a prefilled message.

It is a single self-contained file: `index.html` (no build step, no dependencies except Google Fonts).

## Publish with GitHub Pages
1. Create a new repository on GitHub and upload these files (or push them).
2. Go to Settings > Pages.
3. Under "Build and deployment", choose "Deploy from a branch", select `main` and `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Editing
Open `index.html` in any text editor. Phone number, text and Malayalam translations are inside the file.

## Attendance page
The Attendance page saves data in a Google Sheet. Follow SETUP-GUIDE.txt (separate download), then paste the web app URL
into `attendance-config.js`. Do not put the teacher PIN in this repository.

## Sharing preview
`og-image.jpg` is the picture shown when the link https://teepeecenter.github.io/service/ is shared on WhatsApp, Facebook and other apps.
Keep it in the same folder as `index.html`. If you change the picture or text, refresh the preview cache at
https://developers.facebook.com/tools/debug/ (WhatsApp uses the same preview).
