# Package tiles — the five files you can replace

*(Español: [ASSETS.es.md](ASSETS.es.md))*

This repository ships **no artwork**. The tiles on the real console were made from *Mario Kart 64*'s
own art, which belongs to Nintendo, so they are not here and `package/Assets/` is empty on purpose
([`../NOTICE.md`](../NOTICE.md)).

**You do not need any for the game to work**: the fork brings its own. To use yours, replace these
five in `C:\mk64\vs2022-uwp\uwp\UwpAssets\`, **with the same name and the same size**, before you
build:

| File | Size | What the console does with it |
|---|---|---|
| `Square150x150Logo.scale-200.png` | 300×300 | **The tile you actually see** in My games & apps |
| `Square44x44Logo.scale-200.png` | 88×88 | Small icon, in lists |
| `Square44x44Logo.targetsize-24_altform-unplated.png` | 24×24 | Small icon with no plate behind it |
| `StoreLogo.png` | 50×50 | The `<Logo>` in the manifest |
| `LockScreenLogo.scale-200.png` | 48×48 | A console does not use it |

The project names those five one by one, so any other image left in that folder does not go into the
package. There is no loading screen to replace: the fork's manifest does not declare one.

## Making them

Any image editor will do. Two things that are easy to get wrong:

- **PNG, with real transparency where you want it.** `BackgroundColor` in the manifest is
  `transparent`, so the tile shows the dashboard behind whatever is transparent in your image.
- **Exact sizes.** The console does not rescale them for you; an odd size shows up cropped or
  padded.

Do not put EXIF or text chunks in them. A PNG exported by a screenshot tool can carry a path or a
machine name inside, which is a strange thing to publish along with an image.
