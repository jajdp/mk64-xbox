# Changelog

All notable changes to this recipe. Dates are `YYYY-MM-DD`.

## 1.0.5 — 2026-12-27

### Fixed

- **The guide was wrong about where things go, and following it could cost you your save.** It is not in
  the app's data folder but in the one of the version you have installed, so it goes away with that
  version. There is a new section on how to keep it, and on why not to install a newer version on top of
  the old one.
- **The ROM is not uploaded to the console.** It goes on a USB drive, in a folder that apps have permission
  on, and the game asks for it the first time. The guide said to upload the data to a folder that this game
  never reads.
- **The tiles are five, not thirteen**, and they replace the fork's. The guide named a packaging script that
  this repository has never had.
- The clone did not bring the submodules, without which nothing builds. It does now, and it is on the
  commit the package on the consoles was built from, `86be3b8`.

### Added

- The build commands, including how to sign the package with your own certificate, and what the PC needs. The guide used to
  send you to the fork's instructions for all of that. Followed on 2026-12-27 from an empty folder up to the finished package,
  which has the same files as the one on the consoles. It has not been installed on one.
- In the credits, everything that travels in the package: libultraship, Torch, SDL2, GLFW, libuwp, `dxil.dll`, the list of
  controllers, the typefaces of the menu and the libraries the game is built with, each with its license.

## 1.0.4 — 2026-12-26

### Changed

- **It has now been played on an Xbox Series S, and it runs well.** The README used to say that console
  had never been tried, because it had not. It is the same package as on the Series X, with nothing
  changed for it. The build played there has the game's text in Spanish, and nothing was measured
  on it. The recipe is the same as in 1.0.3.

## 1.0.3 — 2026-11-03

### Changed

- **This repository no longer explains itself by pointing at other repositories of this
  catalogue.** Comments and documentation introduced a decision, a trap or a default as "the same
  as in such-and-such other port of ours" — which asked anyone who came here for this game to go
  and read about a different one first. Each of those comparisons carried a fact that reads better
  stated outright, so that is what is written now.

  What is still cited is everything that is **not** ours: the upstream project, the third-party
  forks the recipe is built on, and the files taken from them under their own license.

## 1.0.2 — 2026-10-20

### Changed

- **The README now says which console this was tested on, and which one it was not.** Everything here
  was built and measured on an **Xbox Series X** in Developer Mode; a **Series S has never been tried**,
  so nothing here says anything about one. The wording used to say "Xbox Series", which reads as if it
  covered both, and it does not.

## 1.0.1 — 2026-10-16

### Fixed

- **`LICENSE`: the explanatory block named the wrong project.** Everything after the MIT text had
  been copied from another repository in this catalogue and never adapted: it said this was a
  derivative of a different project altogether, denied granting rights in a game that is not this
  one, quoted "the 57 lines of the upstream project", and listed folders this repository does not
  have. The MIT grant itself was correct all along, and `NOTICE.md` always had the right figures.
  The block now names SpaghettiKart and its UWP fork, neither of which publishes a license and Mario
  Kart 64, and points at `NOTICE.md` for the measurements instead of repeating a number.

## 1.0.0 — 2026-10-14

First release. The package built this way has been on two Xbox Series X consoles since 2026-09-05.

### Included

- The procedure, end to end, in English and Spanish: building the UWP fork, giving the package your
  own identity, and the console behaviours that look like bugs in your build.
- `package/Package.appxmanifest` with `CHANGE-ME` identity.
- **No code**, on purpose: see `NOTICE.md`.

### Verified before release

The package built this way has been playing on two consoles since 2026-09-05, with the HD texture
pack.

There is nothing else to verify here: this repository publishes documentation and one manifest. The
port is the fork's, and its build is the fork's to verify.
