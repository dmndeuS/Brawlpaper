# Brawlpaper

**Cambia el fondo de tus arenas de Brawlhalla en un clic.**

Brawlpaper es una aplicación gratuita para Windows que reemplaza los fondos de las arenas de Brawlhalla sin tener que buscar carpetas, renombrar archivos ni editar imágenes a mano. Elige una imagen, presiona aplicar y listo.

> Proyecto creado por **Blackhalla**. No está afiliado a Blue Mammoth Games ni a Brawlhalla.

---

## Descargar

La descarga oficial está siempre en la web:

👉 **[brawlpaper-7aje.onrender.com](https://brawlpaper-7aje.onrender.com)**

El servidor redirige automáticamente a la última versión publicada en este repositorio (**Releases**). No descargues Brawlpaper desde ningún otro sitio.

- **Sistema operativo:** Windows 10 / 11
- **Precio:** gratis
- **Cuenta:** no necesaria

---

## Qué trae

- **Galería de fondos** lista para aplicar a tus arenas.
- **Mis Fondos:** sube cualquier imagen de tu PC y Brawlpaper la recorta y redimensiona automáticamente.
- **Ajuste de resolución:** original, FHD, 2K, 4K, ultrawide o personalizada.
- **RANDOM MAP:** asigna un fondo distinto al azar a cada arena.
- **MATCH:** cada mapa recibe el fondo más parecido a su original según color dominante, brillo y nombre.
- **Respaldo y reversión:** tus fondos originales quedan guardados para volver atrás cuando quieras.
- **Selección de mapas:** puedes aplicar los cambios solo a los mapas que elijas.

---

## Cómo funciona

1. Abre Brawlpaper.
2. Elige un fondo de la galería o carga uno propio.
3. Selecciona a qué mapas aplicarlo (o usa RANDOM MAP / MATCH).
4. Presiona **Aplicar**.

El programa detecta la carpeta de Brawlhalla de Steam, guarda una copia de los fondos originales y aplica los nuevos automáticamente.

---

## Publicar una versión nueva

Este repositorio usa **GitHub Releases** como fuente de verdad. El servidor de la web consulta la última release para saber la versión actual y a qué archivo redirigir la descarga.

Para publicar una actualización:

1. Cambia `APP_VERSION` en `Brawlpaper.py` (por ejemplo, de `1.0` a `1.1`) y compila el ejecutable.
2. Entra en **Releases → Draft a new release**.
3. Crea el tag correspondiente (por ejemplo `v1.1`).
4. Sube `Brawlpaper.exe` como **asset** de la release.
   - No lo subas al árbol del repositorio: el límite web ahí es de 25 MB.
   - Los assets de Releases admiten hasta 2 GB.
5. Marca **Set as the latest release** y publica.

En menos de un minuto, `/api/version` devuelve la versión nueva y `/downloads/Brawlpaper.exe` redirige al asset actualizado. Los clientes antiguos mostrarán la pantalla de actualización al abrirse.

---

## Enlaces

- **Web oficial:** [brawlpaper-7aje.onrender.com](https://brawlpaper-7aje.onrender.com)
- **Discord / soporte:** [discord.gg/4zJad4Ux4A](https://discord.gg/4zJad4Ux4A)
- **Repositorio:** [github.com/Bakkuggo/brawlpaper-by-blackhalla](https://github.com/Bakkuggo/brawlpaper-by-blackhalla)

---

## Aviso

Brawlpaper modifica archivos locales del juego Brawlhalla. Aunque el programa guarda un respaldo de los fondos originales, usa la herramienta bajo tu propio riesgo. Brawlpaper no está afiliado a Blue Mammoth Games ni a Brawlhalla.
