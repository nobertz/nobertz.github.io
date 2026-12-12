# Nathan Roberts Builds

My portfolio site. It's one page (`index.html`) plus an `assets` folder.

## Put it online

1. Create a public GitHub repo named exactly `nobertz.github.io`.
2. Upload everything in this folder (keep the `assets` folder structure).
3. Settings → Pages → Deploy from a branch → `main` / root → Save.
4. In a minute or two it's live at https://nobertz.github.io

## Add your photos and icons

Drop files in with these exact names and they show up automatically:

- Profile photo: `assets/profile.jpg` (square works best)
- App icons (square PNG, about 512×512):
  - `assets/icons/streaks.png`
  - `assets/icons/map-master.png`
  - `assets/icons/codewords.png`
  - `assets/icons/caveman-poetry.png`
  - `assets/icons/covenant-colors.png` (already added)

## Add screenshots and screen recordings

Open `index.html`, find `PROJECTS` near the bottom, and fill in each `media` list.
Each entry is one slide. `""` shows a placeholder.

```js
media:["assets/streaks/1.mp4", "assets/streaks/2.jpg", "assets/streaks/3.jpg"],
```

- Videos: `.mp4`. They play muted on a loop when on screen. Put a `.jpg` with the same name next to each video (e.g. `1.mp4` + `1.jpg`) as its still frame. Keep them short (10–20 s) and under about 10 MB each.
- Images: `.jpg` or `.png`. Phone screenshots fit the phone frame as-is.
- Add or remove entries to change how many slides a project has.

## Change links or text

Each project in `PROJECTS` has `name`, `kind`, `desc` and `link`.
Leave out `href` in `link` to show a greyed-out "coming soon" button.
