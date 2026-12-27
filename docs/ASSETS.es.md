# Los mosaicos del paquete — los cinco archivos que puedes cambiar

*(English: [ASSETS.md](ASSETS.md))*

Este repositorio **no lleva arte**. Los mosaicos de la consola de verdad se hicieron con el arte de
*Mario Kart 64*, que es de Nintendo, así que no están aquí y `package/Assets/` está vacía a
propósito ([`../NOTICE.es.md`](../NOTICE.es.md)).

**No te hace falta ninguno para que el juego funcione**: el fork trae los suyos. Para poner los tuyos,
cambia estos cinco en `C:\mk64\vs2022-uwp\uwp\UwpAssets\`, **con el mismo nombre y la misma medida**,
antes de compilar:

| Archivo | Medida | Qué hace la consola con él |
|---|---|---|
| `Square150x150Logo.scale-200.png` | 300×300 | **El mosaico que se ve de verdad** en Mis juegos y aplicaciones |
| `Square44x44Logo.scale-200.png` | 88×88 | Icono pequeño, en listas |
| `Square44x44Logo.targetsize-24_altform-unplated.png` | 24×24 | Icono pequeño sin placa detrás |
| `StoreLogo.png` | 50×50 | El `<Logo>` del manifiesto |
| `LockScreenLogo.scale-200.png` | 48×48 | Una consola no lo usa |

El proyecto nombra esos cinco uno por uno, así que cualquier otra imagen que dejes en esa carpeta no
entra en el paquete. No hay pantalla de carga que cambiar: el manifiesto del fork no declara ninguna.

## Cómo hacerlos

Con cualquier editor de imágenes. Dos cosas que es fácil equivocar:

- **PNG, con transparencia de verdad donde la quieras.** El `BackgroundColor` del manifiesto es
  `transparent`, así que por donde tu imagen sea transparente se ve el panel de la consola.
- **Las medidas exactas.** La consola no te las reescala: una medida rara sale recortada o con
  márgenes.

No les metas EXIF ni fragmentos de texto. Un PNG exportado por una herramienta de capturas puede
llevar dentro una ruta o el nombre de una máquina, que es una cosa rara que publicar junto a una
imagen.
