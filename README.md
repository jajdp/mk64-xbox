# Mario Kart 64 on Xbox — the recipe, with no code

How to get the [SpaghettiKart](https://github.com/HarbourMasters/SpaghettiKart) decompilation of
*Mario Kart 64* onto an **Xbox Series X or Series S in Developer Mode**.

*(Español: [README.es.md](README.es.md))*

It has been playing on an Xbox Series X since 2026-09-05, and on a Series S since December 2026.

## Which console this was tested on

**An Xbox Series X and an Xbox Series S**, both in Developer Mode.

- **Series X** — where it was built and measured. Any figure here that does not name a console comes
  from this one.
- **Series S** — played with a controller in December 2026, and **it runs well**: the same package, with
  nothing changed for this console. Nothing was measured on it. The build played there has the game's
  text in Spanish; the port underneath is this one.

## Read this first: there is almost nothing here, and that is the point

**The UWP port is not ours.** It is [`dhakaaas1/spaghettikart-xbox`](https://github.com/dhakaaas1/spaghettikart-xbox),
the only UWP fork of this game, and it works — it draws through libultraship with **DX11** rather
than Mesa, which is unusual in this family.

**And neither that fork nor SpaghettiKart itself has a license.** So this repository contains **no
code at all**: not a patch, not a context line, nothing. What it has is the part nobody wrote down —
how to build that fork, how to give the package your own identity, and what the console does that a
desktop never does — plus the manifest with its identity blanked, which is ours.

If that sounds thin, it is: the honest version of this repository *is* thin. Publishing a fat one
would mean publishing someone else's unlicensed code.

## What is here

| | |
|---|---|
| `docs/INSTALL.md` | The sequence, end to end, including the console side |
| `docs/HOW-IT-WORKS.md` | Why DX11 and not Mesa, and what repackaging with your own identity changes |
| `docs/ASSETS.md` | The five tiles you can replace, and their sizes |
| `package/Package.appxmanifest` | The manifest, identity blanked to `CHANGE-ME` |

## What you need first

| | |
|---|---|
| The UWP fork | [dhakaaas1/spaghettikart-xbox](https://github.com/dhakaaas1/spaghettikart-xbox) |
| Your own ROM | On a USB drive: the game makes its data from it itself, on the console |
| Git and Visual Studio 2022 | With **Desktop development with C++** and **Universal Windows Platform tools** |
| An Xbox in Developer Mode | And a certificate to sign with |

## What the console does that a desktop does not

- It **will not replace a package with another of the same version**: every cycle needs a new
  version number, or you install and then run the old build.
- **The save goes away with the version you have installed.** This game keeps it in that version's folder,
  not in the app's data folder. [`docs/INSTALL.md`](docs/INSTALL.md) §6 says how to keep it, and why not
  to install a newer version on top.
- The game **does not see a folder on a USB drive** until the console's apps have permission on it.
- Registered as an **App** and not as a **Game**, it runs out of memory reading the ROM.
- **With no user signed in**, a package installs and then does nothing when opened — which looks
  exactly like a broken package.

## Credits and license

**Almost none of what makes this work is ours.** This repository is a recipe that glues together other people's work; without any one of these pieces there would be no port at all.

| What it does | Who made it | License |
|---|---|---|
| **[SpaghettiKart](https://github.com/HarbourMasters/SpaghettiKart)** — the *Mario Kart 64* PC port | **HarbourMasters** | none declared |
| **[spaghettikart-xbox](https://github.com/dhakaaas1/spaghettikart-xbox)** — the Xbox UWP port of SpaghettiKart | **dhakaaas1** | none declared |
| **[libultraship](https://github.com/Kenix3/libultraship)** — what replaces the Nintendo 64: graphics, sound and controllers | **Kenix3** and contributors | MIT |
| **[Torch](https://github.com/HarbourMasters/Torch)** — turns the ROM into the archive the game reads | **Lywx** and contributors | MIT |
| **[uwp-dep](https://github.com/worleydl/uwp-dep)** — SDL2, GLFW, libuwp and [Mesa](https://mesa3d.org), built for UWP. The package carries Mesa although this game draws through DX11 | put together by **Daniel Worley**; Mesa for UWP, by **aerisarn** | each its own: zlib, zlib, zlib and MIT. It also carries Microsoft's `dxil.dll`, under Microsoft's terms |
| **[SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB)** — the controllers it recognizes | its contributors | zlib |
| **[Montserrat](https://github.com/JulietaUla/Montserrat)**, **[Inconsolata](https://github.com/cyrealtype/Inconsolata)** and **[Press Start 2P](https://github.com/codeman38/PressStart2P)** — typefaces of the port's menu | their authors | SIL OFL 1.1 |
| **Fipps** — another of its typefaces | **Stefanie Koerner** (pheist) | its file says "all rights reserved" |
| **The libraries the game is built with** — Dear ImGui, spdlog, fmt, nlohmann-json, libzip, zlib, bzip2, tinyxml2, yaml-cpp, toml++, GLEW, libpng, libogg, libvorbis, SDL2_net, Monocypher, dr_libs, stb, thread-pool and Prism | their authors | MIT, BSD, zlib, libpng or public domain; the text of each one comes with it when it is downloaded |

**The packaging recipe, the tooling and this documentation** are by **Recompilaciones**.


The port is **dhakaaas1**'s, built on **HarbourMasters/SpaghettiKart** and **libultraship**. This
repository is the documentation and the blanked manifest, by **Recompilaciones**, under the
[MIT License](LICENSE).

*Mario Kart 64* is © Nintendo. Not affiliated with them, with Microsoft or with the authors of the
projects above. Details in [`NOTICE.md`](NOTICE.md); rights holders can write to
**jajdpmail@gmail.com**.
