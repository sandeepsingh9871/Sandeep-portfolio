# Local preview and deployment

This folder contains a static portfolio site (`index.html`) and certificate images.

## Quick local preview
Use any of the approaches below to serve files over HTTP (recommended). Browsers may block fetching local files via `file://`, which prevents the certificate viewer from loading images/PDFs/JSON correctly.

- Python (quick):

```bash
python -m http.server 8000 --bind 127.0.0.1
# open http://localhost:8000/index.html
```

- Windows (double-click):

Double-click `serve.bat` in this folder to start the Python server and open `http://localhost:8000/index.html` in your browser.

- macOS / Linux (double-click or terminal):

Make `serve.sh` executable then run it:

```bash
chmod +x serve.sh
./serve.sh
```

- VS Code Live Server extension: right-click `index.html` → "Open with Live Server".

- Node (if you use npm):

```bash
npm install -g http-server
http-server -p 8000
```

## Vercel deployment (static site)
You can deploy this folder as a static site on Vercel. Two simple ways:

1. GitHub + Vercel (recommended)
   - Push this folder to a GitHub repository.
   - Open https://vercel.com/import and import the repo. Vercel will detect a static site and publish it.

2. Vercel CLI (deploy from local)
   - Install the CLI: `npm i -g vercel`
   - Run `vercel login` and then `vercel` from this folder.

Vercel serves static files automatically — you don't need a server for production.

## Filenames
If you rename certificate image files, update the mapping in `index.html` inside the `openCertModal()` function so each cert card points to the correct filename.

## Notes
- Use the Python or Live Server approach for local testing to avoid `file://` restrictions.
- If you want, I can create a GitHub repo and configure the Vercel deployment for you.
