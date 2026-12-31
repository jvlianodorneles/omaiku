# Omaiku

A BeOS / Haiku-inspired **Vintage Machines** theme for [Omarchy](https://omarchy.org) — golden window titlebars, crisp 1px/2px bevels, official Haiku HVIF icons, custom `OMARCHY` leaves wallpaper with a native animated intro video, and Haiku-style boot/shutdown splash screens.

> **Companion Plugin:** Designed to pair with **[Haiku Deskbar (`dorneles.deskbar`)](https://github.com/jvlianodorneles/deskbar)** for the full BeOS/Haiku desktop experience (compact top-right Deskbar, live Haiku status icons, grouped open windows, horizontal desktop icons with disk-usage gauge, and dynamic Trash):
> ```bash
> omarchy plugin install https://github.com/jvlianodorneles/deskbar
> omarchy bar use dorneles.deskbar
> ```

![Omaiku Desktop Preview](preview.png)

## Installation

Install directly with the Omarchy CLI:

```bash
omarchy theme install https://github.com/jvlianodorneles/omaiku
omarchy theme set "Omaiku"
```

## Highlights

- **Palette & Chrome**: Light steel-blue `#336698` accent, golden `#ffd026` active window titlebars with custom BeOS/Haiku SVG close & zoom buttons, crisp 1px/2px beveled controls, popups, tooltips (`#fff8cc`), launcher, and menus.
- **Haiku HVIF Icons**: Bundled desktop & app icons (`drive-harddisk`, `user-home`, empty & full `user-trash`/`user-trash-full`, `omarchy-terminal`, `omarchy-browser`, `preferences-system`, and more).
- **Wallpapers & Native Intro Video**:
  - `backgrounds/1-omarchy-haiku.png` (`1920×1080`) with glowing `OMARCHY` typography and official Haiku leaves.
  - `backgrounds/intros/1-omarchy-haiku.mp4` (`1920×1080`, 30 fps H.264) native Omarchy animated intro where the leaves glide into place.
  - `backgrounds/2-haiku-leaf-outline.png` and `backgrounds/3-haiku-default.png`.
- **Boot / Unlock & Shutdown Splash Screens**: Custom `splash/unlock.png` and `splash/shutdown.png` featuring the `OMARCHY` leaves wordmark and the classic 7 Haiku hardware boot icons.

## Companion Plugin: Haiku Deskbar

Pair **Omaiku** with the companion compact top-right Haiku Deskbar plugin for Omarchy Shell (with live status icons, grouped open windows, horizontal desktop icons with the Haiku disk-usage gauge, dynamic empty/full Trash, and Haiku behind-windows + Auto-raise layering):

![Haiku Deskbar preview](https://raw.githubusercontent.com/jvlianodorneles/deskbar/main/preview.png)

👉 **[jvlianodorneles/deskbar](https://github.com/jvlianodorneles/deskbar)**

## License

Licensed under the [MIT License](LICENSE).
