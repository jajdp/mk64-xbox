# Instalación — del fork de UWP al juego en la consola

*(English: [INSTALL.md](INSTALL.md))*

En este repositorio no hay código ([`../NOTICE.es.md`](../NOTICE.es.md) dice por qué). Esto es el
procedimiento.

> **¿Ya tienes el juego instalado y quieres una versión más nueva?** Lee antes el
> [§6](#6-una-versión-más-nueva-y-tu-partida): la partida se va con la vieja.

Los pasos 1 a 3 se siguieron así, desde una carpeta vacía, el 2026-12-27, antes de publicar esta página. El paquete que salió no se
ha instalado en una consola: el de las nuestras se compiló desde el mismo commit.

## Qué necesita el PC

| | |
|---|---|
| **Windows** | 10 u 11, de 64 bits, y unos 4 GB libres en `C:` |
| **[Git](https://git-scm.com/downloads/win)** | Cualquier versión reciente |
| **[Visual Studio 2022](https://visualstudio.microsoft.com/vs/older-downloads/)** | Basta la Community, que es gratis. En su instalador: la carga **Desktop development with C++** y, en **Individual components**, **Universal Windows Platform tools** |
| **Tu propia ROM** | *Mario Kart 64*. La pide la consola, no el PC |

## 1. Clonar el fork de UWP

> **Dónde se escribe:** en **PowerShell** —pulsa la tecla **Windows**, escribe `powershell` y pulsa **Enter**—, en una
> ventana **normal**, no «como administrador». Desde cualquier carpeta.

```powershell
git clone https://github.com/dhakaaas1/spaghettikart-xbox.git C:\mk64
git -C C:\mk64 checkout 86be3b8
git -C C:\mk64 submodule update --init --recursive
```

Es el único fork UWP de SpaghettiKart, y dibuja con libultraship por **DX11** en vez de Mesa —raro
en esta familia, y la razón de que aquí funcione—. `86be3b8` es el commit del que salió el paquete de
las consolas. La segunda orden contesta con una nota larga en inglés sobre un *detached HEAD*: es lo
que tiene que decir.

## 2. Darle al paquete tu propia identidad

De fábrica, el paquete lleva el publicador del fork. Cambiarlo por el tuyo hace que la consola lo
trate como tu app. Se hace **antes** de compilar:

- En `C:\mk64\vs2022-uwp\uwp\Package.appxmanifest`, pon tu `Name` y tu `Publisher` en `Identity`. El
  `package/Package.appxmanifest` de este repositorio es como queda ese archivo dentro del paquete
  terminado, con los dos en `CHANGE-ME`: está para comparar, no para copiarlo encima.
- El `Publisher` tiene que ser **exactamente** el sujeto de tu certificado de firma, con el `CN=`.
- Los mosaicos, si quieres los tuyos: [`ASSETS.es.md`](ASSETS.es.md).

El certificado se crea una vez. La última línea enseña su huella, que se pide en el paso 3:

> **Dónde se escribe:** en **PowerShell** —pulsa la tecla **Windows**, escribe `powershell` y pulsa **Enter**—, en una
> ventana **normal**, no «como administrador». Desde cualquier carpeta.

```powershell
$c = New-SelfSignedCertificate -Type Custom -Subject "CN=<tu nombre>" -KeyUsage DigitalSignature `
  -FriendlyName "<tu nombre> UWP dev" -CertStoreLocation "Cert:\CurrentUser\My" `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}")
$c.Thumbprint
```

## 3. Compilarlo

> **Dónde se escribe:** en el **Developer PowerShell for VS 2022** —pulsa la tecla **Windows**, escribe `developer powershell` y
> pulsa **Enter**—, en una ventana **normal**, no «como administrador». Es la que encuentra `cmake` y `msbuild`, y la primera línea
> entra en la carpeta.

```powershell
cd C:\mk64
$env:VCPKG_ROOT = ''
cmake -S . -B build\x64 -G "Visual Studio 17 2022" -T v143 -A x64 -DSPAGHETTIKART_UWP=ON -DVCPKG_INSTALL_OPTIONS=--x-buildtrees-root=C:\vb
cmake --build build\x64 --config Release --target Spaghettify
cmake --build build\x64 --config Release --target GenerateO2R
msbuild vs2022-uwp\uwp\uwp.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\mk64\vs2022-uwp\ /p:PackageCertificateKeyFile= /p:PackageCertificateThumbprint=<tu huella>
```

- La línea de `VCPKG_ROOT` hace que el proyecto se baje su propio vcpkg. Esa ventana le señala la copia
  de Visual Studio, que no le sirve: sin la línea se para en «Could not clone vcpkg».
- El primer `cmake` compila las bibliotecas, y es el largo: aquí, unos dieciocho minutos. Las cinco órdenes tardaron 37 en un PC de
  24 hilos que a la vez compilaba otros dos juegos. En `C:\vb` deja sus
  archivos intermedios: con una ruta más larga, uno falló con `C1083`.
- Los dos siguientes hacen el juego, como DLL, y los recursos del propio port.
- `msbuild` lo empaqueta y lo firma con tu certificado. El `PackageCertificateKeyFile` vacío es a
  propósito: el proyecto nombra un archivo de certificado que el fork no trae.

Tu ROM no se usa aquí: el juego la pide en la consola. El paquete queda en
`vs2022-uwp\AppPackages\SpaghettiKart\`, en una carpeta con su versión en el nombre, y el appx de
`Microsoft.VCLibs` que necesita está en `Dependencies\x64\`, dentro de esa misma carpeta.

## 4. Instalarlo y abrirlo por primera vez

**El paquete.** Device Portal (`https://<ip de la consola>:11443`, con el usuario y la contraseña de
Dev Home): **Add** → el paquete → con el appx de `Microsoft.VCLibs` para x64 como dependencia, y **un
usuario conectado** en la consola.

**La ROM.** No hay nada que subir a la consola. Pon tu ROM en un disco USB, en una carpeta llamada
`SpaghettiKart`, y dale a esa carpeta el permiso que necesitan las apps de la consola. Con el disco en
tu PC, y cambiando `E:` por la letra que tenga ahí:

> **Dónde se escribe:** en **PowerShell** —pulsa la tecla **Windows**, escribe `powershell` y pulsa **Enter**—, en una
> ventana **normal**, no «como administrador». Desde cualquier carpeta.

```powershell
icacls "E:\SpaghettiKart" /grant "*S-1-15-2-1:(OI)(CI)(F)" /t
```

**La primera vez.** Conecta el disco a la consola y abre el juego con el mando. Pregunta dónde guardar
sus archivos —`D:\` es el disco interno de la consola y `E:\` el USB— y después pide la ROM, y ahí
mismo saca de ella sus datos. A partir de entonces entra directo al juego.

## 5. Lo que parece un fallo y no lo es

| Lo que ves | Qué es |
|---|---|
| Se instala, lo abres y no pasa nada | No hay usuario conectado en la consola |
| Se instala pero el juego es el viejo | **No subió la versión.** La consola no reemplaza un paquete por otro de la misma versión |
| «Game assets not found», con la ROM en su sitio | La carpeta del disco USB no tiene el permiso del paso 4. Dáselo, y cierra y vuelve a abrir el juego: solo mira al arrancar |
| «Extraction Failed», con `bad allocation` | La consola lo tiene registrado como **App**, que recibe menos memoria. Cámbialo a **Game** en Dev Home y vuelve a abrirlo |

## 6. Una versión más nueva, y tu partida

⚠ **Este juego no guarda la partida en la carpeta de datos de la app**, sino en la de la versión que
tienes instalada, al lado del ejecutable: `default.sav`, y los ajustes en `spaghettify.cfg.json`. En el
**File explorer** del Device Portal eso es **DevelopmentFiles** → **WindowsApps** → tu paquete.
**Cuando esa versión se va, se van con ella.**

Y **no instales la versión nueva encima de la vieja**. La vez que se hizo aquí, el juego se cerraba
solo a los pocos segundos de abrirlo, sin enseñar nada; instalado limpio, abrió. Así que, con el juego
cerrado:

1. Bájate esos dos archivos.
2. Desinstala el juego.
3. Instala la versión nueva, pero no la abras todavía.
4. Sube los dos archivos a la carpeta de la versión nueva, **antes de abrirla por primera vez**: al
   abrirse, el juego crea los suyos.

Así pasó aquí una partida de una consola a otra, y los récords estaban. Los datos que el juego sacó de
tu ROM están en el disco que elegiste, no en esa carpeta, y desinstalar no los toca.
