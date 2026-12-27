# Mario Kart 64 en la Xbox — la receta, sin código

Cómo llevar la decompilación [SpaghettiKart](https://github.com/HarbourMasters/SpaghettiKart) de
*Mario Kart 64* a una **Xbox Series X o Series S en modo desarrollador**.

*(English: [README.md](README.md))*

Se juega en una Xbox Series X desde el 2026-09-05, y en una Series S desde diciembre de 2026.

## En qué consola se probó

**En una Xbox Series X y en una Xbox Series S**, las dos en modo desarrollador.

- **Series X** — donde se construyó y se midió. Toda cifra de aquí que no nombre una consola sale de
  esta.
- **Series S** — jugado con mando en diciembre de 2026, y **va bien**: es el mismo paquete, sin cambiar
  nada para esta consola. Allí no se ha medido nada. La versión jugada lleva los textos del juego en
  español; el port que hay debajo es este.

## Lee esto primero: aquí no hay casi nada, y es a propósito

**El port UWP no es nuestro.** Es [`dhakaaas1/spaghettikart-xbox`](https://github.com/dhakaaas1/spaghettikart-xbox),
el único fork UWP de este juego, y funciona — dibuja con libultraship por **DX11** en vez de Mesa,
que es raro en esta familia.

**Y ni ese fork ni SpaghettiKart tienen licencia.** Así que este repositorio no contiene **ningún
código**: ni un parche, ni una línea de contexto, nada. Lo que tiene es la parte que nadie escribió
—cómo compilar ese fork, cómo darle al paquete tu propia identidad y qué hace la consola que un
escritorio no hace nunca— más el manifiesto con la identidad en blanco, que es nuestro.

Si suena flaco, lo es: la versión honesta de este repositorio *es* flaca. Hacerla gorda significaría
publicar código ajeno sin licencia.

## Qué hay aquí

| | |
|---|---|
| `docs/INSTALL.es.md` | La secuencia, de punta a punta, con el lado de la consola |
| `docs/HOW-IT-WORKS.es.md` | Por qué DX11 y no Mesa, y qué cambia reempaquetar con tu propia identidad |
| `docs/ASSETS.es.md` | Los cinco mosaicos que puedes cambiar, y sus medidas |
| `package/Package.appxmanifest` | El manifiesto, con la identidad en `CHANGE-ME` |

## Qué hace falta antes

| | |
|---|---|
| El fork de UWP | [dhakaaas1/spaghettikart-xbox](https://github.com/dhakaaas1/spaghettikart-xbox) |
| Tu propia ROM | En un disco USB: el juego saca de ella sus datos él mismo, en la consola |
| Git y Visual Studio 2022 | Con **Desktop development with C++** y **Universal Windows Platform tools** |
| Una Xbox en modo desarrollador | Y un certificado para firmar |

## Lo que hace la consola y no hace un escritorio

- **No reemplaza un paquete por otro de la misma versión**: cada ciclo necesita un número nuevo, o
  instalas y luego ejecutas la compilación vieja.
- **La partida se va con la versión que tienes instalada.** Este juego la guarda en la carpeta de esa
  versión, no en la de datos de la app. En [`docs/INSTALL.es.md`](docs/INSTALL.es.md) §6 está cómo
  conservarla, y por qué no instalar una versión más nueva encima.
- El juego **no ve una carpeta de un disco USB** hasta que las apps de la consola tienen permiso en ella.
- Registrado como **App** y no como **Game**, se queda sin memoria al leer la ROM.
- **Sin usuario conectado**, un paquete se instala y al abrirlo no pasa nada — que se parece
  exactamente a un paquete roto.

## Créditos y licencia

**Casi nada de lo que hace que esto funcione es nuestro.** Este repositorio es una receta que une el trabajo de otros; sin cualquiera de estas piezas no habría port.

| Qué hace | Quién lo hizo | Licencia |
|---|---|---|
| **[SpaghettiKart](https://github.com/HarbourMasters/SpaghettiKart)** — el port a PC de *Mario Kart 64* | **HarbourMasters** | ninguna declarada |
| **[spaghettikart-xbox](https://github.com/dhakaaas1/spaghettikart-xbox)** — el port UWP a Xbox de SpaghettiKart | **dhakaaas1** | ninguna declarada |
| **[libultraship](https://github.com/Kenix3/libultraship)** — lo que hace de Nintendo 64: gráficos, sonido y mandos | **Kenix3** y colaboradores | MIT |
| **[Torch](https://github.com/HarbourMasters/Torch)** — convierte la ROM en el archivo que lee el juego | **Lywx** y colaboradores | MIT |
| **[uwp-dep](https://github.com/worleydl/uwp-dep)** — SDL2, GLFW, libuwp y [Mesa](https://mesa3d.org), hechas para UWP. El paquete lleva Mesa aunque este juego dibuja por DX11 | las reúne **Daniel Worley**; Mesa para UWP, de **aerisarn** | cada una la suya: zlib, zlib, zlib y MIT. Lleva además `dxil.dll`, de Microsoft, con las condiciones de Microsoft |
| **[SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB)** — los mandos que reconoce | sus colaboradores | zlib |
| **[Montserrat](https://github.com/JulietaUla/Montserrat)**, **[Inconsolata](https://github.com/cyrealtype/Inconsolata)** y **[Press Start 2P](https://github.com/codeman38/PressStart2P)** — letras del menú del port | sus autores | SIL OFL 1.1 |
| **Fipps** — otra de sus letras | **Stefanie Koerner** (pheist) | su archivo dice «all rights reserved» |
| **Las bibliotecas con las que se compila el juego** — Dear ImGui, spdlog, fmt, nlohmann-json, libzip, zlib, bzip2, tinyxml2, yaml-cpp, toml++, GLEW, libpng, libogg, libvorbis, SDL2_net, Monocypher, dr_libs, stb, thread-pool y Prism | sus autores | MIT, BSD, zlib, libpng o dominio público; el texto de cada una viene con ella al descargarla |

**La receta de empaquetado, las herramientas y esta documentación** son de **Recompilaciones**.


El port es de **dhakaaas1**, construido sobre **HarbourMasters/SpaghettiKart** y **libultraship**.
Este repositorio es la documentación y el manifiesto en blanco, de **Recompilaciones**, bajo la
[licencia MIT](LICENSE).

*Mario Kart 64* es © Nintendo. Sin afiliación con ellos, ni con Microsoft, ni con los autores de los
proyectos de arriba. El detalle está en [`NOTICE.es.md`](NOTICE.es.md); los titulares de derechos
pueden escribir a **jajdpmail@gmail.com**.
