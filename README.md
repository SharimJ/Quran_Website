# Hafiz Sharim

A responsive, single-page Quran / Hadith / Dua reading website.

## Run locally
Open `index.html` in a modern browser, or serve the folder with a static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Online content sources
- Quran text, Surah list, page metadata and translations: [AlQuran Cloud API](https://alquran.cloud/api)
- Hadith lookup: [UmmahAPI](https://ummahapi.com/hadith-api)

An internet connection is required for live Quran and Hadith content. Theme, last-read page, bookmarks and saved duas are stored locally in the browser. There is no PDF upload control.

## Notes
- Quran reader uses the API's Uthmani text grouped by Madinah Mushaf page (1–604); it is not a scanned facsimile PDF. The page transition is a lightweight book-like animation, not a full physical page-curl engine.
- Hadith API response fields may change. Verify narrations and grading against recognized editions before publication or scholarly use.
- This is a front-end static prototype. Deploy the folder to Netlify, Vercel static hosting, or GitHub Pages.
"# Quran_Website" 
