# Images

## Where they live

All images are in the `images/` folder of the repository.

## Before you upload

- **Size:** compress each photo to **under 250 KB** so the site loads fast on mobile. (`D46.jpg` and `D48.jpg` are currently over this.)
- **File names:** no spaces. Use short, clear names such as `family-room-1.jpg`.
- **Format:** JPG for photos, PNG only when you need transparency (logo).

## Alt text (important for Google)

Alt text tells Google, and screen-reader users, what a photo shows. Pattern:

> `<Room or facility> <what the photo shows> at Seema's Resort Neral near Matheran & Karjat`

Examples:
- `Family Executive Room bedroom at Seema's Resort Neral near Matheran & Karjat`
- `Swimming pool and lawn at Seema's Resort Neral near Matheran & Karjat`

In the HTML, write `&` as `&amp;`.

## Adding a new photo

1. Upload it to `images/`.
2. Add the `<img>` tag in `index.html` with `loading="lazy"` and the alt text above. For a room carousel, add it inside that room's `carousel-track`.
3. Add it to `sitemap.xml`:
   ```xml
   <image:image>
     <image:loc>https://www.seemaresort.in/images/your-file.jpg</image:loc>
     <image:title>Descriptive title with the room name and Neral</image:title>
   </image:image>
   ```
4. Update `lastmod` in `sitemap.xml`.

## Special images

- `images/og-image.jpg` is the link preview picture (WhatsApp, Facebook). Keep it **1200 x 630**.
- `images/pool.jpeg` is the hero background. It is preloaded, so keep it well compressed.
- `images/LogoMainNoBG.png` is the header logo. `favicon-32.png` and `apple-touch-icon.png` are the site icons.

## Current photos in the sitemap

`pool.jpeg`, `hillrooms.jpeg`, `hall.jpeg`, `D47.jpeg`, `D42.jpg`, `D46.jpg`, `D48.jpg`, `S1.jpg`, `C2.png`, `201.jpg`, `compressed_2012.jpg`, `compressed_2013.jpg`, `compressed_2014.jpg`