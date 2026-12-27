# Install — from the UWP fork to the game on the console

*(Español: [INSTALL.es.md](INSTALL.es.md))*

There is no code in this repository ([`../NOTICE.md`](../NOTICE.md) says why). This is the
procedure.

> **Already have the game installed and want a newer version?** Read [§6](#6-a-newer-version-and-your-save)
> first: the save goes away with the old one.

Steps 1 to 3 were followed this way, from an empty folder, on 2026-12-27, before publishing this page. The package that came out has
not been installed on a console: the one on ours was built from the same commit.

## What the PC needs

| | |
|---|---|
| **Windows** | 10 or 11, 64-bit, and some 4 GB free on `C:` |
| **[Git](https://git-scm.com/downloads/win)** | Any recent version |
| **[Visual Studio 2022](https://visualstudio.microsoft.com/vs/older-downloads/)** | Community is enough, and free. In its installer: the **Desktop development with C++** workload, and under **Individual components**, **Universal Windows Platform tools** |
| **Your own ROM** | *Mario Kart 64*. The console asks for it, not the PC |

## 1. Clone the UWP fork

> **Where to type this:** in **PowerShell** — press the **Windows** key, type `powershell` and press **Enter** — in a
> **normal** window, not “as administrator”. From any folder.

```powershell
git clone https://github.com/dhakaaas1/spaghettikart-xbox.git C:\mk64
git -C C:\mk64 checkout 86be3b8
git -C C:\mk64 submodule update --init --recursive
```

It is the only UWP fork of SpaghettiKart, and it draws through libultraship with **DX11** rather
than Mesa — unusual in this family, and the reason it works here. `86be3b8` is the commit the
package on the consoles was built from. The second command answers with a long note about a
*detached HEAD*: that is what it has to say.

## 2. Give the package your own identity

Out of the box the package carries the fork's publisher. Replacing it with yours means the console
treats it as your app. It is done **before** building:

- In `C:\mk64\vs2022-uwp\uwp\Package.appxmanifest`, put your own `Name` and `Publisher` in
  `Identity`. The `package/Package.appxmanifest` of this repository is how that file ends up inside
  the finished package, with both blanked to `CHANGE-ME`: it is there to compare, not to copy over.
- `Publisher` must be **exactly** the subject of your signing certificate, `CN=` included.
- The tiles, if you want your own: [`ASSETS.md`](ASSETS.md).

Create the certificate once. The last line shows its thumbprint, which step 3 asks for:

> **Where to type this:** in **PowerShell** — press the **Windows** key, type `powershell` and press **Enter** — in a
> **normal** window, not “as administrator”. From any folder.

```powershell
$c = New-SelfSignedCertificate -Type Custom -Subject "CN=<your name>" -KeyUsage DigitalSignature `
  -FriendlyName "<your name> UWP dev" -CertStoreLocation "Cert:\CurrentUser\My" `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}")
$c.Thumbprint
```

## 3. Build it

> **Where to type this:** in the **Developer PowerShell for VS 2022** — press the **Windows** key, type `developer powershell` and
> press **Enter** — in a **normal** window, not “as administrator”. It is the one that finds `cmake` and `msbuild`, and the first
> line goes into the folder.

```powershell
cd C:\mk64
$env:VCPKG_ROOT = ''
cmake -S . -B build\x64 -G "Visual Studio 17 2022" -T v143 -A x64 -DSPAGHETTIKART_UWP=ON -DVCPKG_INSTALL_OPTIONS=--x-buildtrees-root=C:\vb
cmake --build build\x64 --config Release --target Spaghettify
cmake --build build\x64 --config Release --target GenerateO2R
msbuild vs2022-uwp\uwp\uwp.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\mk64\vs2022-uwp\ /p:PackageCertificateKeyFile= /p:PackageCertificateThumbprint=<your thumbprint>
```

- The line with `VCPKG_ROOT` makes the project fetch its own vcpkg. That window points it at Visual
  Studio's copy, which it cannot use: without the line it stops at «Could not clone vcpkg».
- The first `cmake` builds the libraries, and it is the long one: about eighteen minutes here. All five took 37 on a
  24-thread PC that was building two other games at the same time. `C:\vb` is where it
  leaves its intermediate files: with a longer path, one of them failed with `C1083`.
- The next two make the game, as a DLL, and the port's own resources.
- `msbuild` packages it and signs it with your certificate. The empty `PackageCertificateKeyFile` is
  deliberate: the project names a certificate file that the fork does not include.

Your ROM is not used here: the game asks for it on the console. The package ends up in
`vs2022-uwp\AppPackages\SpaghettiKart\`, in a folder with its version in the name, and the
`Microsoft.VCLibs` appx it needs is in `Dependencies\x64\`, inside that same folder.

## 4. Install it and open it for the first time

**The package.** Device Portal (`https://<console ip>:11443`, with your Dev Home username and
password): **Add** → the package → with the `Microsoft.VCLibs` x64 appx as a dependency, and **a
user signed in** on the console.

**The ROM.** There is nothing to upload to the console. Put your ROM on a USB drive, in a folder
called `SpaghettiKart`, and give that folder the permission the console's apps need. With the drive
in your PC, and changing `E:` for the letter it gets there:

> **Where to type this:** in **PowerShell** — press the **Windows** key, type `powershell` and press **Enter** — in a
> **normal** window, not “as administrator”. From any folder.

```powershell
icacls "E:\SpaghettiKart" /grant "*S-1-15-2-1:(OI)(CI)(F)" /t
```

**The first time.** Plug the drive into the console and open the game with the controller. It asks
where to keep its files —`D:\` is the console's internal disk and `E:\` the USB drive— and then for
the ROM, and makes its data from it right there. After that it goes straight into the game.

## 5. What looks like a bug and is not

| What you see | What it is |
|---|---|
| It installs, you open it, nothing happens | No user signed in on the console |
| It installs but the game is the old build | **The version did not go up.** The console will not replace a package with another of the same version |
| «Game assets not found», with the ROM in its place | The folder on the USB drive does not have the permission from step 4. Give it, and close and reopen the game: it only looks when it starts |
| «Extraction Failed», with `bad allocation` | The console has it registered as an **App**, which gets less memory. Change it to **Game** in Dev Home and open it again |

## 6. A newer version, and your save

⚠ **This game does not keep its save in the app's data folder**, but in the one of the version you
have installed, next to the executable: `default.sav`, and the settings in `spaghettify.cfg.json`. In
the Device Portal's **File explorer** that is **DevelopmentFiles** → **WindowsApps** → your package.
**When that version goes away, they go with it.**

And **do not install the new version on top of the old one**. The time it was done here, the game
closed by itself a few seconds after opening, without showing anything; installed clean, it opened.
So, with the game closed:

1. Download those two files.
2. Uninstall the game.
3. Install the new version, but do not open it yet.
4. Upload the two files to the new version's folder, **before opening it for the first time**: when it
   opens, the game creates its own.

That is how a save went from one console to another here, and the records were there. The data the
game made from your ROM is on the disk you chose, not in that folder, and uninstalling does not
touch it.
