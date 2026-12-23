# QR Scanner

Scan QR codes in the browser with your camera, or from a saved image. Made with HTML, CSS and JavaScript.

**[Open the scanner](https://renugangwar1.github.io/QR-scanner/QR%20scanner/)**

## How to use it

1. Open the page and allow the camera, or choose an image file.
2. Hold the QR code inside the box.
3. The text or link in the code appears below the scanner.

## Run it yourself

Browsers only allow the camera on `https://` pages or `localhost`, so start a small local server in the project folder:

```bash
npx serve
```

Then open the address it shows and go to the `QR scanner` folder.

## Built with

[html5-qrcode](https://github.com/mebjas/html5-qrcode) reads the codes. It is loaded from unpkg.com, so the page needs an internet connection.
