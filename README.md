# cjdekker.github.io

Claire Dekker's academic website: one page (`index.html`), a stylesheet (`assets/style.css`), a photo, and a CV.
Plain HTML and CSS: no build step, no framework, no cookies, analytics, or trackers.
GitHub Pages serves the `main` branch at https://cjdekker.github.io/. Anything pushed to `main` is live within a few minutes.

## Preview on your computer

From this folder:

```
python3 -m http.server 8002
```

Then open http://localhost:8002/ in a browser. Stop with Control + C.

## Edit the page

Open `index.html` in a text editor. Each part of the page is a `<section>` with a heading (About, Policy work, Projects, Presentations, Research in progress, News, CV, Contact). Copy an existing `<li>` to add an entry in the same style.

- Hidden slots for Google Scholar, Bluesky, and X are at the end of the Contact section, inside `<!-- ... -->`. To use one, put in the address and delete the `<!--` and `-->` around it.
- Change the "Last updated" date in the footer when you edit.
- Use "State University of New York at Binghamton", not "Binghamton University" or "SUNY Binghamton".

## Replace the photo

1. Save the new photo as `assets/photo.jpg`, about 480 × 600 pixels (portrait, 4:5).
2. Remove location and camera data before committing it. On a Mac, Preview's **Tools > Show Inspector** shows it; the safest way is to export a copy (File > Export, JPEG), which drops most of it, and then check again in the Inspector.
3. Keep the `alt="Claire Dekker"` text in `index.html`.

## Replace the CV

Export the Word CV as a PDF, name it `cv.pdf`, and put it in this folder (next to `index.html`), replacing the old one. The CV link on the page points to `cv.pdf`.

## Privacy

University email only. No home address, phone number, location, or personal accounts. Never commit API keys, `.env` files, or anything from the research repositories. Commits from this folder use GitHub's private noreply address, not a personal email.

## French version

A French page can go in `fr/index.html` later, with a link between the two languages.
