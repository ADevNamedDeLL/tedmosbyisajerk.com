![Ted Mosby Is a Jerk — Website](assets/images/site.png)

# Ted Mosby Is a Jerk

A preservation-focused reconstruction of the archived *Ted Mosby Is a Jerk* website associated with the television series *How I Met Your Mother*.

**Click <a href="https://adevnameddell.github.io/tedmosbyisajerk.com/" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

This project preserves the recovered website pages, original imagery, navigation graphics, and presentation while correcting markup issues that interfere with modern browsers. The obsolete Flash audio player has been replaced with native HTML audio playback.

## Project pages

- `index.html` — Home page and original website audio player
- `letter.html` — The letter left by Ted
- `portraits.html` — Portrait gallery
- `pornstar.html` — The related image gallery
- `style.css` and `jerk.css` — Recovered stylesheets
- `images/` — Recovered website images, backgrounds, and navigation graphics
- `audio.mp3` — Recovered website audio
- `preservation/2008/03/` — Preserved March 2008 page copies, including the archived post and comments
- `preservation/original-extraction/` — Unmodified source extraction retained for reference

The original page layout, imagery, navigation, text, and content have been retained. The audio player now uses the browser's native HTML audio support because Flash is no longer supported by modern browsers.

## Or Run locally

No build tools, package manager, or external framework is required. The project can be served with Python's built-in HTTP server.

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in a browser.

You can also open `index.html` directly, although using a local server is recommended for consistent browser behaviour.

## Preservation and ownership notice

This is an independent, unofficial preservation project created for historical, archival, and educational purposes. It is not an official *How I Met Your Mother* website and is not affiliated with, endorsed by, or sponsored by the series' creators, production companies, studios, networks, or broadcasters.

*How I Met Your Mother*, Ted Mosby Is a Jerk, and all associated names, characters, dialogue, logos, artwork, photographs, video, audio, and other original material remain the property of their respective rights holders. No ownership of, or claim to, those materials is made by this project. The reconstructed website is provided to document and preserve the historical presentation of the original site; it does not imply permission, endorsement, or transfer of rights.

If you are a rights holder and have a concern about material included in this preservation project, please contact the project maintainer.

## Notes

- The reconstruction uses locally stored copies of recovered website assets wherever available.
- The original website relied on legacy technology and external resources that may no longer function. The Flash audio player has been replaced with native HTML audio; the rest of the recovered presentation has been retained.
- The `preservation/original-extraction/` directory is kept as a reference copy and has not been modified.
