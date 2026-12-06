M4NU CLIENT website - final package
Made for Prakhar Sahu / Loners

FOLDER
  index.html          The finished, protected site. Upload this (plus favicon.png and robots.txt).
  favicon.png         Site icon.
  robots.txt          Lets search engines in.
  source/
    m4nu-site-source.html     Readable copy of the whole site. KEEP THIS SAFE. Edit this, never index.html.
    m4nu-site-template.html   Same page with image slots ({{play}}, {{host}} ...) instead of embedded images.
    assets/                   Your upscaled screenshots and logo (2400px WebP).
  tools/
    protect.py, stage.js, obf.js   Rebuild the protected index.html from the source.

PUBLISH
  Drag the folder onto Netlify Drop, or use GitHub Pages / Vercel / Cloudflare Pages.
  Open the site over https (a hosted site). The protected page needs https to start.

TWO THINGS STILL TO FILL IN (edit source/m4nu-site-source.html)
  1. Download link: in the script, find   const DL='';
     Put your MediaFire / GitHub Releases link between the quotes, e.g.  const DL='https://...';
     All Download buttons then start the download.
  2. Gmail: on the About page, replace the text "M4NU CLIENT" in the Gmail row with your full address.

REBUILD AFTER EDITING
  Needs: Python 3 + "pip install cryptography", Node.js + "npm i javascript-obfuscator html-minifier-terser"
  Run from the tools folder:
     python3 protect.py ../source/m4nu-site-source.html ../index.html
  Then re-upload index.html.

NOTE
  The protection makes copying harder; it cannot make a web page uncopyable.
