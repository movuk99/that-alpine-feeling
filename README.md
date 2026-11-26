# That Alpine Feeling

Landing page de mi solicitud a la **Pulp Friction Creative Grant** (Bedrock Foundation, 2026).
Documental de montaña · Perú y Bolivia · 2027.

Página publicada: https://movuk99.github.io/that-alpine-feeling/

Es HTML, CSS y JavaScript sin frameworks ni build. Funciona igual en GitHub Pages que abriendo `index.html` en local.

```
index.html   → estructura de la página (fotos, título, contacto)
styles.css   → diseño (colores, tipografías, tamaños, fundidos)
script.js    → CONFIGURACIÓN: frases, video, contactos
images/      → fotos (01.jpg, 02.jpg…), imagen para compartir (og.jpg) y favicon
```

---

## 1. Cambiar las frases, el video y los contactos

Todo está al principio de **`script.js`**, en el objeto `CONFIG`:

```js
const CONFIG = {
  VIDEO_URL: "video/that-alpine-feeling.mp4", // el vídeo
  VIDEO_POSTER: "video/poster.jpg",   // imagen antes de darle a play
  EMAIL: "",                          // vacío = no se muestra
  PORTFOLIO_URL: "https://movuk.me",
  INSTAGRAM: "matiasmarcin",          // sin la @
  QUESTION: "Have you ever felt minuscule in a place so gigantic?",
  PHRASES: [ "...", "...", ... ],     // una por foto, en orden
  CLOSING_LINE: "...",                // línea pequeña sobre el botón del video
};
```

- **Vídeo:** el botón *Watch the video* está al final, debajo de la última frase.
  - Ahora el vídeo está alojado en la propia página (`video/that-alpine-feeling.mp4`) y se reproduce a pantalla completa sin salir de ella. Se cierra con *Close*, con Esc o tocando fuera.
  - Si algún día lo subes a YouTube/Vimeo/Drive, pega ese link completo (`https://…`) en `VIDEO_URL` y el botón lo abrirá en una pestaña nueva.
  - Si lo dejas vacío (`""`), el botón dice *Video coming soon* y está desactivado.
- **Frases:** cada línea de `PHRASES` corresponde a una foto (el comentario `// 02.jpg` indica cuál). La última va sin foto, debajo del título *That Alpine Feeling*. Mantén las comillas y la coma al final de cada línea.
- **Email:** si lo dejas vacío, no aparece.

> Las mismas frases están también escritas en `index.html`. Solo se usan si el JavaScript no carga (casi nunca). Si quieres que coincidan siempre, cámbialas en los dos sitios.

- **Línea pequeña:** `CLOSING_LINE` es el texto en letra pequeña entre la última frase y el botón del video.

La línea bajo tu nombre y las etiquetas pequeñas bajo los links (*Creative portfolio*, *Instagram*) están directamente en `index.html`.

**Tamaño de las frases:** al principio de `styles.css` está `--phrase-size`, un único tamaño para todas las frases, incluida la pregunta inicial. Las frases usan Helvetica Neue Light (peso `300`). El título del final usa **Bebas Neue** (Google Fonts), alta y condensada, estilo póster de montaña. En Mac e iPhone sale Helvetica; en Windows y Android, que no la traen, se ve Arial, que no tiene versión light y se ve en regular. Para cambiar el grosor de las frases, busca `font-weight: 300` en `styles.css` (`400` = normal, `700` = bold).

**Fundido entre fotos:** al hacer scroll, cada foto aparece con un fundido sobre la anterior. La duración se cambia en `--fade` (por defecto `1.1s`), también al principio de `styles.css`. Si el visitante tiene activada la opción de reducir movimiento en su dispositivo, las fotos pasan con un scroll normal, sin fundidos.

## 2. Reemplazar las fotos

1. Prepara la foto: JPG de unos **2000 px de ancho** y **menos de 400 KB**. Sin instalar nada: [squoosh.app](https://squoosh.app) (Resize → width 2000, MozJPEG, calidad 70–75).
2. Ponle **exactamente el mismo nombre** que la que sustituye (`01.jpg`, `02.jpg`…) y súbela a `images/`.
3. Actualiza el texto `alt="…"` de esa foto en `index.html` (describe lo que se ve; lo usan los lectores de pantalla).

Qué foto va dónde:

Todas las fotos ocupan la pantalla completa, con su frase centrada encima.

| Archivo | Foto actual | Frase |
|---|---|---|
| `01.jpg` | Atardecer analógico en el cráter | La pregunta inicial |
| `02.jpg` | Dos montañeros sobre el Pirineo | `PHRASES[0]` |
| `03.jpg` | Cumbre en blanco y negro | `PHRASES[1]` |
| `04.jpg` | Flores y volcán nevado | `PHRASES[2]` |
| `05.jpg` | Amanecer en la nieve | `PHRASES[3]` |
| `og.jpg` | Vista previa al compartir el link (1200 × 630 px) | — |

**Ajustar el encuadre:** si una foto se recorta mal (sobre todo en móvil, donde se ve en vertical), cambia o añade en su `<img>` un `style="--pos: 70% 50%"`. El primer número mueve el encuadre en horizontal (0% izquierda, 100% derecha) y el segundo en vertical.

**Si una frase no se lee bien sobre su foto:** añade en el `<div class="frame__media">` de esa foto un `style="--veil: .7"`. Oscurece un poco el centro de la foto (por defecto `.46`; más alto = más oscuro). La foto `03.jpg` ya lo lleva.

**Añadir o quitar fotos:** en `index.html`, copia o borra un bloque `<figure class="frame"> … </figure>` completo, cambia el `src` (por ejemplo `images/06.jpg`) y el número de `data-phrase`, y añade la frase en `PHRASES` en esa misma posición.

**Imagen al compartir:** después de cambiar `og.jpg`, WhatsApp y otras apps pueden tardar en refrescar la vista previa porque la guardan en caché.

## 3. Cambiar el vídeo

GitHub no acepta archivos de más de 100 MB, y en móvil un vídeo pesado tarda en cargar. El original (1,16 GB, 4K) se comprimió a 1080×1920 (H.264, ~49 MB).

1. Exporta el vídeo nuevo en **1080×1920 (o 1920×1080), H.264, MP4**, por debajo de **~60 MB** (unos 2 minutos a 3–4 Mbps). Sin instalar nada: [HandBrake](https://handbrake.fr) con el preset *Fast 1080p30* y la calidad bajada hasta que pese lo justo.
2. Llámalo **`that-alpine-feeling.mp4`** y súbelo a la carpeta `video/` sustituyendo el anterior.
3. Opcional: cambia `video/poster.jpg` por un fotograma del vídeo nuevo (1080×1920).
4. Sube el número de versión en `index.html` (`?v=…`) para que nadie vea el vídeo antiguo en caché.

## 4. Editar y publicar desde la web de GitHub (sin instalar nada)

1. Entra en https://github.com/movuk99/that-alpine-feeling.
2. **Editar texto:** abre el archivo (por ejemplo `script.js`), pulsa el lápiz ✏️ (*Edit this file*), cambia lo que quieras y pulsa **Commit changes…**. Escribe un mensaje corto y claro (*Update video link*) y confirma.
3. **Subir fotos:** entra en la carpeta `images`, pulsa **Add file → Upload files**, arrastra las fotos (con el mismo nombre para sustituir) y pulsa **Commit changes**.
4. GitHub Pages vuelve a publicar solo. En 1–2 minutos verás el cambio en la página (si no, recarga con Cmd+Shift+R). El progreso se ve en la pestaña **Actions**.

> **Caché:** los navegadores guardan `script.js` y `styles.css` hasta 10 minutos. Si cambias alguno de los dos, sube también el número de versión en `index.html` (`script.js?v=3` → `?v=4`, `styles.css?v=3` → `?v=4`). Así quien ya visitó la página recibe la versión nueva al momento.

## 5. Conectar un dominio propio (por ejemplo `film.movuk.me`)

1. En el panel de tu proveedor de dominio (donde gestionas `movuk.me`), crea un registro DNS:
   - **Tipo:** `CNAME`
   - **Nombre / host:** `film` (o el subdominio que quieras)
   - **Valor / destino:** `movuk99.github.io`
2. En GitHub: **Settings → Pages → Custom domain**, escribe `film.movuk.me` y pulsa **Save**. GitHub creará un archivo `CNAME` en el repositorio; no lo borres.
3. Cuando el DNS se propague (de minutos a unas horas), marca **Enforce HTTPS**.
4. En `index.html`, cambia las URLs que empiezan por `https://movuk99.github.io/that-alpine-feeling/` (canonical, `og:url`, `og:image` y `twitter:image`) por `https://film.movuk.me/`.

La dirección antigua de GitHub Pages redirigirá sola al dominio nuevo.
