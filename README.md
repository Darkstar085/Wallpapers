# Wallpapers

<p align="center">
  <strong>A collection of mobile wallpapers sorted by category.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-CC_BY_4.0-blue?style=flat-square" alt="CC BY 4.0">
  <img src="https://img.shields.io/github/last-commit/Darkstar085/Wallpapers?style=flat-square" alt="Last commit">
</p>

---

## Collection

| Category | Description |
|---|---|
| **Abstract** | Abstract and artistic compositions |
| **Animals** | Wildlife and animal wallpapers |
| **Anime** | Anime and animated artwork |
| **Black** | Dark and black-focused wallpapers |
| **Cars** | Automotive wallpapers |
| **Cartoons** | Classic and 3D cartoon characters |
| **Flowers** | Floral and botanical wallpapers |
| **Gods** | Deities and spiritual artwork |
| **Misc** | Wallpapers outside the main categories |
| **Nature** | Landscapes, scenery, plants, and skies |
| **Space** | Space, planets, and cosmic artwork |

## Mobile

All wallpapers live under `Mobile/<Category>/`.

Supported formats: `JPG` · `JPEG` · `PNG` · `WebP` (original formats are preserved).

## How It Works

1. Add a wallpaper to the right `Mobile/<Category>/` folder.
2. GitHub Actions checks the image format, dimensions, and file size.
3. Optimization runs only when the output file is smaller.
4. The original image format stays unchanged.
5. Each file gets a category-and-hash filename.
6. Duplicate images are rejected.
7. Thumbnails, `api/wallpapers.json`, and folder stats update automatically.

## File Naming

Wallpapers use category-based, content-derived filenames so each name matches the image content.

Example: `Mobile/Anime/anime-0a006fa1.jpg`

## Catalogue API

The generated catalogue lives at `api/wallpapers.json` and includes:

- ID and title
- Category and device
- Width, height, and aspect ratio
- Orientation and format
- Repository path, raw URL, and thumbnail URL (`thumb_url`)
- Filename and file size

Apps can read this JSON directly instead of scanning the repository.

## GitHub Actions

Pushes touching `Mobile/` or `.github/scripts/wallpapers.py` trigger the maintenance workflow. Manual runs use repair mode to rename pending files, sync thumbnails, and refresh the catalog without touching filenames that already match.

## Contribution Guidelines

To add a wallpaper:

- Place it under the right `Mobile/<Category>/` folder.
- Use JPG/JPEG, PNG, or WebP.
- Keep each file at or below 50 MiB.
- Avoid duplicate images.
- Use an existing category when one fits.
- Let GitHub Actions handle naming, optimization, thumbnails, and stats.

## Repository Structure

```
Mobile/
├── Abstract/
├── Animals/
├── Anime/
├── Black/
├── Cars/
├── Cartoons/
├── Flowers/
├── Gods/
├── Misc/
├── Nature/
└── Space/

Thumbnails/
└── Mobile/

api/
└── wallpapers.json
```

<!-- WALLPAPER-STATS:START -->
## Collection Stats

| Folder | Files | Size |
|---|---:|---:|
| Mobile/Abstract | 28 | 44.7 MB |
| Mobile/Animals | 11 | 18.2 MB |
| Mobile/Anime | 38 | 47.5 MB |
| Mobile/Black | 11 | 14.1 MB |
| Mobile/Cars | 8 | 7.2 MB |
| Mobile/Cartoons | 12 | 10.9 MB |
| Mobile/Flowers | 32 | 55.0 MB |
| Mobile/Gods | 12 | 5.6 MB |
| Mobile/Misc | 9 | 23.4 MB |
| Mobile/Nature | 26 | 57.2 MB |
| Mobile/Space | 8 | 29.8 MB |
| **Total** | **195** | **313.6 MB** |

<!-- WALLPAPER-STATS:END -->

## License

See [LICENSE](LICENSE) for ownership, attribution, and third-party licensing terms.
