# AmzMediaPack — Amazon Product Image & 1080p Video Downloader

Official documentation, FAQ, and bug/feature tracker for **AmzMediaPack** (v1.0.1).

- **Website:** https://amzpack.mifangame.fun/
- **Chrome Web Store:** https://chromewebstore.google.com/detail/fgagmhlabdkojedmmcdnmbfnajhoboga
- **Privacy Policy:** https://amzpack.mifangame.fun/privacy
- **Support:** support@mifangame.fun

## What AmzMediaPack Does

AmzMediaPack is a free, local browser extension that saves verified full-resolution Amazon product images and QuickTime-playable 1080p MP4 videos into a clean ZIP archive without login or cloud uploads.

- **Unscaled Master Images:** Strips Amazon resize modifiers (`._AC_SX679_`, `._SL500_`, etc.) to pull original 1500px–3000px master files and verifies real JPEG/PNG/WebP binary headers before saving.
- **4 Organized Image Buckets:** Separates `main/`, `variants/` (labeled by variant name), `aplus/` (A+ Content & Brand Story), and `reviews/` automatically inside every ZIP.
- **Playable 1080p MP4 Videos:** Separates official Seller product videos from Customer Review (UGC) videos, skips 342×192 `videopreview` clips, grabs the highest HLS (`.m3u8`) rendition, and runs local HLS remuxing + MP4 defragmentation so downloaded MP4 files play cleanly without black screens in macOS QuickTime and Windows Media Player.
- **Supported Marketplaces:** Amazon `.com`, `.co.uk`, `.de`, `.co.jp`, `.ca`, `.fr`, `.es`, and `.it`.
- **Local-First Privacy:** Zero login, zero watermark, and no media files ever touch an external server.

## ZIP Folder Layout

```text
B09C5RG6KV_Product_Title/
  ├── main/
  │    ├── main_01_1600x2000.jpg
  │    └── main_02_2048x2560.jpg
  ├── variants/
  ├── aplus/
  │    └── aplus_01_2928x1200.jpg
  └── videos/
       └── video_01_1080p.mp4
```

## Guides

- [How to Download Amazon Product Images & 1080p Videos](https://amzpack.mifangame.fun/how-to-download-amazon-product-images-and-videos)
- [How to Download Amazon Product Videos in 1080p MP4 (Fix M3U8 & QuickTime Black Screen)](https://amzpack.mifangame.fun/how-to-download-amazon-product-videos-1080p-mp4)
- [How to Download Amazon A+ Content, Variants & High-Res Master Images](https://amzpack.mifangame.fun/how-to-download-amazon-aplus-and-high-res-images)
- [AmzMediaPack vs Chrome DevTools vs Paid Amazon Image Downloaders](https://amzpack.mifangame.fun/amzmediapack-vs-other-amazon-image-downloaders)

## Report an Issue

If a specific ASIN fails to detect A+ images or a 1080p video, open an issue in this repository with the marketplace (e.g. `amazon.com`, `amazon.de`), ASIN, and browser version.
