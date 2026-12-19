# AmzMediaPack: Amazon Product Image & 1080p Video Downloader

Official documentation, FAQ, and issue tracker for **AmzMediaPack** (v1.1.0), a local browser extension that downloads original full-resolution Amazon product images, A+ content, variants, review photos, and playable 1080p MP4 videos in one organized ZIP archive.

- **Official Website:** https://amzpack.mifangame.fun/
- **Chrome Web Store:** https://chromewebstore.google.com/detail/fgagmhlabdkojedmmcdnmbfnajhoboga
- **Firefox Add-ons:** https://addons.mozilla.org/en-US/firefox/addon/amz-media-pack-downloader/
- **Privacy Policy:** https://amzpack.mifangame.fun/privacy
- **Support:** support@mifangame.fun

## What AmzMediaPack Does

AmzMediaPack saves verified full-resolution Amazon product images and QuickTime-playable 1080p MP4 videos directly in your browser without login walls, watermarks, or cloud server uploads.

- **Unscaled Master Images:** Strips Amazon resize modifiers (`._AC_SX679_`, `._SL500_`, etc.) to pull original 1500px to 3000px master files and verifies real JPEG, PNG, or WebP binary headers before saving.
- **4 Organized Image Buckets:** Separates `main/`, `variants/` (labeled by variant name), `aplus/` (A+ Content & Brand Story), and `reviews/` automatically inside every ZIP or ASIN download folder.
- **Playable 1080p MP4 Videos:** Separates official Seller product videos from Customer Review (UGC) videos, skips 342x192 `videopreview` hover clips, grabs the highest HLS (`.m3u8`) rendition, and runs local HLS remuxing + MP4 defragmentation so downloaded MP4 files play without black screens in macOS QuickTime and Windows Media Player.
- **Pinned Side Panel:** Dock AmzMediaPack inside Amazon product tabs while browsing variants and A+ modules, with automatic duplicate-download protection.
- **8 Supported Marketplaces:** Amazon `.com`, `.co.uk`, `.de`, `.co.jp`, `.ca`, `.fr`, `.es`, and `.it`.

## ZIP Folder Layout

```text
B09C5RG6KV_Product_Title/
  ├── main/
  │    ├── main_01_1600x2000.jpg
  │    └── main_02_2048x2560.jpg
  ├── variants/
  ├── aplus/
  │    └── aplus_01_2928x1200.jpg
  ├── reviews/
  └── videos/
       └── video_01_1080p.mp4
```

## Guides & Troubleshooting

- [How to Download Amazon Product Images & 1080p Videos](https://amzpack.mifangame.fun/how-to-download-amazon-product-images-and-videos)
- [How to Download Amazon Product Videos in 1080p MP4 (Fix M3U8 & QuickTime Black Screen)](https://amzpack.mifangame.fun/how-to-download-amazon-product-videos-1080p-mp4)
- [How to Download Amazon A+ Content, Variants & High-Res Master Images](https://amzpack.mifangame.fun/how-to-download-amazon-aplus-and-high-res-images)
- [AmzMediaPack vs Chrome DevTools vs Paid Amazon Image Downloaders](https://amzpack.mifangame.fun/amzmediapack-vs-other-amazon-image-downloaders)

## Report an Issue

Open a [GitHub Issue](https://github.com/seu070507/amzmediapack-docs/issues) or email `support@mifangame.fun` with your browser name, AmzMediaPack version, and the Amazon marketplace domain (for example `amazon.com` or `amazon.de`).
