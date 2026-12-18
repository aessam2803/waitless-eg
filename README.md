# Waitless

One-page restaurant waitlist. A diner scans the QR code at the entrance, enters name, number of guests and WhatsApp number, and taps **Notify me on WhatsApp**. WhatsApp opens with that information pre-filled and addressed to the restaurant, so the diner only has to press send. The restaurant replies on WhatsApp when the table is ready.

No server, no database, no app to install. Hosted on GitHub Pages.

## Set up a venue

In `index.html`, edit the `VENUES` list near the bottom:

```js
const VENUES = {
  labsh: { en: "Labsh · City Centre Alexandria", ar: "لبش · سيتي سنتر الإسكندرية", wa: "201012345678" }
};
```

`wa` is the restaurant's WhatsApp number, international format, digits only.

Each venue's link is `https://<your-site>/?v=labsh`. Add `&lang=ar` to open in Arabic.

## QR code

Live page: https://aessam2803.github.io/waitless-eg/?v=labsh

`qr.png` points to that address. Print it on the sign at the restaurant entrance.
