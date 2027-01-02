<div align="center">

<img src="https://raw.githubusercontent.com/techygeekshome/PDFGeekExtension/main/icons/icon128.png" alt="PDFGeek logo" width="96" height="96">

# PDFGeek: PDF Tools

**Merge, split, crop, rotate and lock PDFs, and turn pictures into PDFs. Everything runs on your computer, nothing is uploaded.**

[![Version](https://img.shields.io/github/v/release/techygeekshome/PDFGeekExtension?label=version&color=4c9bff)](https://github.com/techygeekshome/PDFGeekExtension/releases)
[![Platform](https://img.shields.io/badge/browser-Chrome%20%7C%20Edge%20%7C%20Firefox-0078d4)](#%EF%B8%8F-download--install)
[![License](https://img.shields.io/badge/license-GPL--3.0-3fb950)](LICENSE)
[![Made by TechyGeeksHome](https://img.shields.io/badge/made%20by-TechyGeeksHome-b191f2)](https://techygeekshome.info/?utm_source=github&utm_medium=referral&utm_campaign=pdfgeekextension)
[![Support on Ko-fi](https://img.shields.io/badge/support-Ko--fi-ff5e5b)](https://ko-fi.com/techygeekshome)

[Download](#%EF%B8%8F-download--install) · [Features](#-what-it-does) · [Privacy](#-privacy) · [Full guide](https://techygeekshome.info/browser-extensions/pdfgeek/?utm_source=github&utm_medium=referral&utm_campaign=pdfgeekextension) · [License](#-license)

</div>

---

## 🎬 See it in action

[![PDFGeek demo video](https://img.youtube.com/vi/LH3UibytoYw/maxresdefault.jpg)](https://www.youtube.com/watch?v=LH3UibytoYw)

---

Merge, split, crop, reorder, rotate and password protect PDFs, and turn pictures into PDFs, all inside your browser. Your files are never uploaded anywhere.

The full guide, with every step explained, is on [TechyGeeksHome](https://techygeekshome.info/browser-extensions/pdfgeek/?utm_source=github&utm_medium=referral&utm_campaign=pdfgeekextension).

## 📸 Screenshots

<p float="left">
  <img src="https://raw.githubusercontent.com/techygeekshome/PDFGeekExtension/main/screenshots/pdfgeek-ext-images.jpg" width="49%" />
  <img src="https://raw.githubusercontent.com/techygeekshome/PDFGeekExtension/main/screenshots/pdfgeek-ext-menu.jpg" width="49%" />
</p>
<p float="left">
  <img src="https://raw.githubusercontent.com/techygeekshome/PDFGeekExtension/main/screenshots/pdfgeek-ext-merge.jpg" width="49%" />
  <img src="https://raw.githubusercontent.com/techygeekshome/PDFGeekExtension/main/screenshots/pdfgeek-ext-organise.jpg" width="49%" />
</p>
<p float="left">
  <img src="https://raw.githubusercontent.com/techygeekshome/PDFGeekExtension/main/screenshots/pdfgeek-ext-password.jpg" width="49%" />
  <img src="https://raw.githubusercontent.com/techygeekshome/PDFGeekExtension/main/screenshots/pdfgeek-ext-private.jpg" width="49%" />
</p>
<p float="left">
  <img src="https://raw.githubusercontent.com/techygeekshome/PDFGeekExtension/main/screenshots/pdfgeek-extension.jpg" width="49%" />
</p>

## ✨ What it does

Click the PDFGeek icon and a PDFGeek tab opens with these tools:

- **Merge**: add two or more PDFs, drag them into order, and join them into one file.
- **Split**: save every page as its own file, pick ranges such as `1-3, 5, 8-`, or start a new file every few pages. Several files come in one ZIP.
- **Organise pages**: see every page, drag pages into a new order, turn them the right way up and remove the ones you do not need.
- **Crop**: cut pages down to the part you need, such as a postage label (Vinted, eBay, Evri, InPost and others) printed in one corner of an A4 page. Drag a box on the page, pick a half or a quarter, or trim the white edges. Save it at the cropped size, or fitted to 4 x 6 inch thermal label paper, A6 or A4, turned to fit. Text and barcodes stay sharp. Cropping hides the rest of the page: it is still inside the file, so use it to tidy pages, not to remove private details.
- **Images to PDF**: JPG, PNG and WebP pictures, one per page, on A4, Letter or a page the same size as the picture, with or without margins. Phone photos are turned the right way up, and JPG photos go in as they are, with no loss of quality.
- **Add a password**: lock a PDF with AES-256, the strongest encryption PDFs support. It opens in any modern PDF reader, and only with the password (tested with the PDF readers built into Chrome, Edge and Firefox, plus poppler and qpdf).
- **Remove a password**: when you know the password, save a copy that opens without it.
- **Shrink**: repacks the file without touching its quality. It only saves the file if it gets smaller.
- **Open in PDFGeek** on the right-click menu of PDF links. PDFGeek asks for your OK to read that one site the first time.

## 🚫 What it won't do

- It never uploads your files. There is no PDFGeek server.
- It does not lower picture quality to make files smaller, so scanned PDFs and photo-heavy files will not shrink much.
- It does not edit the text of a PDF, fill in forms or add signatures.
- It cannot remove a password you do not know.

## ⬇️ Download & install

Pick the download for your browser from the [latest release](https://github.com/techygeekshome/PDFGeekExtension/releases/latest).

| Browser | Download |
|---|---|
| Chrome, Brave, Opera, Vivaldi | `PDFGeek-chrome.zip` |
| Microsoft Edge | `PDFGeek-edge.zip` |
| Firefox (142 or newer) | `PDFGeek-firefox.zip` |

`PDFGeek.zip` is the same package as the Chrome and Edge downloads.

### Chrome, Edge, Brave, Opera and Vivaldi

1. Unzip the download somewhere you'll keep it.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and pick the `pdfgeek` folder.

### Firefox

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** and pick `PDFGeek-firefox.zip`.

Firefox removes temporary add-ons when it closes.

### Build it yourself

The code in this repo is the Chromium version. `manifest.firefox.json` is the Firefox manifest. Run `./build.sh` to make every package in `dist/`.

## 🧭 How to use

1. Click the PDFGeek icon. The PDFGeek tab opens (clicking again takes you back to it).
2. Pick a tool on the left.
3. Drop your files on the box, or click **choose files**.
4. Press the red button. The new file is saved to your Downloads folder with a clear name, such as `report-merged.pdf`, `report-pages-1-3.pdf` or `report-protected.pdf`.

If you add a PDF that has a password, PDFGeek asks for it, unlocks the file for that job, and leaves your original file alone.

## ⚙️ How it works

- `app.html` and `app.js` hold every tool. Files are read with the browser's File API and stay in the memory of that tab.
- Merging, splitting, page changes and pictures use [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1.
- Page previews are drawn with [PDF.js](https://github.com/mozilla/pdf.js) 4.10.38, Mozilla's PDF reader, a few pages at a time as you scroll, so 200-page files open quickly.
- Passwords and shrinking use [qpdf](https://github.com/qpdf/qpdf) 12.2.0 compiled to WebAssembly ([qpdf-wasm](https://github.com/neslinesli93/qpdf-wasm) 0.3.0), running in a worker (`qpdf-worker.js`). Encryption is AES-256 (PDF 2.0, revision 6). WebAssembly needs `'wasm-unsafe-eval'` in the extension's content security policy; scripts still only load from the extension itself.
- All three libraries are bundled, unchanged, in `lib/`. Versions, sources, checksums and licences are in `lib/LICENSES.txt`. Nothing is loaded from the internet.
- `background.js` only opens the PDFGeek tab and adds the right-click menu item.
- Files are saved with a normal browser download, so no downloads permission is needed.

## 🔑 Permissions

- `storage`: remembers the last tool you used and your Images to PDF choices.
- `contextMenus`: adds **Open in PDFGeek** to the right-click menu on PDF links.
- Optional site access: asked for one site at a time, only when you use **Open in PDFGeek** on a link, so PDFGeek can download that PDF. Never asked at install.

## 🔒 Privacy

PDFGeek has no account, no analytics and no server. It never uploads, shares or keeps your files: they are read and written inside your browser tab and are gone when you close it. The only time it goes online is to download a PDF you asked it to open from a link.

Guides and See what's new are links to our website. They are built in, and a page opens only when you click one. The link says which extension it came from, so we can count visits. It says nothing about you, and the extension itself sends nothing to us.

## ☕ Support

PDFGeek is free and always will be. If it saved you some time, you can [buy us a coffee on Ko-fi](https://ko-fi.com/techygeekshome). Welcome, but never expected.

## 🐛 Support & contributing

Found a bug or have a request? [Open an issue](https://github.com/techygeekshome/PDFGeekExtension/issues) or [get in touch](https://techygeekshome.info/contact/?utm_source=github&utm_medium=referral&utm_campaign=pdfgeekextension). Pull requests are welcome.

## 📄 License

GPL-3.0. Free for everyone, including commercial use. The bundled libraries keep their own licences (MIT for pdf-lib, Apache-2.0 for PDF.js and qpdf, ISC for qpdf-wasm).

PDFGeek is an independent tool made by [TechyGeeksHome](https://techygeekshome.info/?utm_source=github&utm_medium=referral&utm_campaign=pdfgeekextension).

© 2026 TechyGeeksHome.

---

<div align="center">

Made with ❤️ by [**TechyGeeksHome**](https://techygeekshome.info/?utm_source=github&utm_medium=referral&utm_campaign=pdfgeekextension)

[Website](https://techygeekshome.info/?utm_source=github&utm_medium=referral&utm_campaign=pdfgeekextension) · [YouTube](https://www.youtube.com/channel/UCtEuFj1SMLiuRoucD1hv8dA) · [X](https://x.com/TechyGeeks1) · [Instagram](https://www.instagram.com/andrewarmstrongtgh/)

</div>
