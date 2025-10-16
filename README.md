# Auto-Built App

**Summary:** Create a captcha solver that reads ?url= and shows OCR text within 15s.

## Usage
Open the GitHub Pages URL (see repo About). Pass `?url=` pointing to a CAPTCHA image, for example:
`?url=https://upload.wikimedia.org/wikipedia/commons/4/4b/Example.png`

## Code Structure
- `index.html` + `styles.css`: minimal OCR web app using Tesseract.js (via CDN)
- `.github/workflows/pages.yml`: GitHub Actions workflow that deploys the site to Pages

## Development
Static site; open `index.html` locally or via GitHub Pages. OCR runs in-browser.

## License
MIT
