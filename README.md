# hugosilvam.github.io

Sitio personal de Hugo E. Silva. HTML estático, sin dependencias ni build. Se publica tal cual en
GitHub Pages.

```
index.html        Bio + working papers + artículos + capítulos + work in progress + older papers
simplicity.html   Página de SimpliCity
styles.css        Todos los estilos (compartidos por las dos páginas)
build-cv.ps1      Compila el CV desde cv/main.tex y actualiza pdf/cv.pdf y pdf/cv-es.pdf
cv/               Fuente del CV (main.tex, bilingüe)
images/           Foto de perfil (cuadrada, 600x600; el original de 4480x4480 pesaba 10 MB)
pdf/              CV y PDFs de los papers
```

## El CV (inglés y español desde un solo archivo)

El fuente del CV **vive en este repo**, en `cv/main.tex` (desde noviembre de 2026; `build-cv.ps1`
lo usa por defecto). La copia en `~/Dropbox/Apps/Overleaf/CV - Curriculum/main.tex` quedó
desactualizada (fecha de enero de 2026) y ya no es la fuente: no la edites ni la consultes.

Ese único archivo genera **las dos versiones**:
`pdf/cv.pdf` (inglés) y `pdf/cv-es.pdf` (español). `build-cv.ps1` es lo único que los escribe.

### Flujo

1. Editas `cv/main.tex` y actualizas la línea de fecha.
2. Desde esta carpeta:

   ```
   .\build-cv.ps1
   git add cv/main.tex pdf/cv.pdf pdf/cv-es.pdf
   git commit -m "CV update"
   git push
   ```

Para compilar solo uno: `.\build-cv.ps1 -Language es`.

El script imprime la línea de fecha del CV (`January / Enero 2026`) al terminar, así se nota
enseguida si compilaste una versión vieja.

### Cómo editar el texto bilingüe

Cada string traducible va envuelto en `\tr{inglés}{español}`:

```latex
\section*{\tr{Research grants}{Proyectos de investigación}}
2024--2028 & \tr{Principal Investigator}{Investigador Principal}, ...
```

Reglas:

- **Los títulos de papers, revistas y congresos no se traducen.** Van en inglés en las dos
  versiones, como corresponde en un CV académico. Solo se traducen encabezados, cargos y prosa
  (consultorías, premios, actividades).
- Atajos ya definidos para lo que más se repite: `\cvwith` (with/con), `\cvand` (and/y),
  `\cvpresent` (present/presente).
- **Nunca pongas `&` ni `\\` dentro de un `\tr{}{}`.** Rompe la tabla de `tabularx`.
- Si agregas contenido nuevo y solo escribes el inglés, el español mostrará el inglés. No falla
  silenciosamente en el sentido de romperse, pero queda mezclado: conviene escribir los dos al
  mismo tiempo.

### Detalles de la compilación

- Compila con `pdflatex` directo, dos pasadas por idioma. No usa `latexmk` porque es un script de
  Perl y esta instalación de MiKTeX no tiene Perl. Si el CV alguna vez usa `\ref` o `\cite`, hay
  que agregar una tercera pasada.
- LaTeX corre en una carpeta temporal, así que no quedan `.aux`/`.log` en la carpeta de Overleaf.
  Si quedaran, Overleaf los sincronizaría de vuelta al proyecto.
- `babel` se deja en `spanish` para las dos versiones, igual que antes del cambio bilingüe. Ponerlo
  en `english` para la versión inglesa cambiaría los cortes de línea y el PDF en inglés dejaría de
  ser idéntico al ya publicado.
- Si mueves el proyecto de Overleaf: `.\build-cv.ps1 -Source "ruta\al\archivo.tex"`.

### `CV_esp.tex` ya no existe

El CV en español se mantenía aparte en `CV_esp.tex` y había quedado desactualizado (fecha de julio
2025, cargos en CEDEUS e ISCI que en el inglés estaban comentados, sin la consultoría 2024--2025).
Se borró de Overleaf en julio de 2026, cuando `main.tex` pasó a generar las dos versiones. Queda
copia en `../cv-backup-pre-bilingual/` por si hay que consultar alguna redacción antigua.

En la carpeta de Overleaf queda `temp.tex`, que el script ignora.

## Publicar en GitHub Pages

1. Crea un repositorio llamado `hugosilvam.github.io` en tu cuenta de GitHub.
2. Desde esta carpeta:

   ```
   git init
   git add .
   git commit -m "Sitio personal"
   git branch -M main
   git remote add origin https://github.com/hugosilvam/hugosilvam.github.io.git
   git push -u origin main
   ```

3. En el repositorio, **Settings → Pages → Source: Deploy from a branch → main / (root)**.
4. En unos minutos queda en `https://hugosilvam.github.io`.

Los PDFs quedan en `https://hugosilvam.github.io/pdf/<archivo>.pdf`. Esas URLs no dependen de
Dropbox ni de Google Drive, así que no se vuelven a romper.

Para ver el sitio antes de publicar, abre `index.html` en el navegador, o levanta un servidor local:

```
python -m http.server 8000
```

## Cómo agregar un paper nuevo

Copia un `<li>` de la lista correspondiente en `index.html` y edita el texto. La estructura es:

```html
<li>
  <span class="yr">2027</span>          <!-- año; va en todas las entradas -->
  <div>
    <a class="title" href="pdf/archivo.pdf">Título del paper</a>
    <span class="meta">with Coautor. <i>Revista</i>, 12:345678.</span>
    <span class="filelinks">
      <a href="pdf/archivo.pdf">PDF</a>
      <a href="https://doi.org/...">Journal</a>
    </span>
  </div>
</li>
```

El año se escribe en **todas** las entradas, aunque repita el de la anterior (pedido de Hugo,
15-12-2026). Nunca dejes un `<span class="yr"></span>` vacío.

Cuando un artículo publicado ya tiene enlazado el PDF de la revista, la entrada **no lleva
`filelinks`**: se borran los enlaces `SSRN` y `Journal`. El título enlazado al PDF es el único
enlace. `filelinks` queda solo para apéndices online o slides.

Si un paper todavía no tiene PDF, usa `<span class="title-plain">Título</span>` en vez del `<a>`.
Nunca dejes un `<a>` apuntando a un archivo que no existe.

### La bio va plegada

En `index.html` la bio es un `<details class="bio">` con `<summary>About</summary>`, cerrado por
defecto, para que la lista de papers quede más arriba. Es HTML puro, sin JavaScript.

`simplicity.html` usa `<div class="bio">`, sin `<summary>`. Los estilos del desplegable están
escritos como `.bio > summary`, así que esa página no se ve afectada. Si alguna vez quieres
plegar también esa, cambia el `div` por `details` y agrégale un `summary`.

Al imprimir, el `summary` se oculta y los párrafos se muestran igual, estén plegados o no.

### Working papers: orden por estado, no por fecha

La lista de working papers usa `<ol class="pubs pubs-flow">` y **no lleva columna de año**.
Va ordenada por estado: primero los *revise and resubmit*, después los *submitted*, y al final
los que no tienen estado. Al agregar uno nuevo, ponlo en el grupo que le corresponde.
Hugo confirmó el 15-12-2026 que los working papers no llevan año, aunque las publicaciones sí.

El estado va en la misma línea que los coautores, dentro de un `<span class="status">`:

```html
<span class="meta">with Coautor.
  <span class="status status-rr">Revise and resubmit, <i>Revista</i></span>
</span>
```

Los enlaces (`PDF`, `SSRN`, `Journal`, `Slides`) van en esa misma línea, después de la píldora.
Eso es puro CSS: el título es el único bloque de la entrada y todo lo que va después es inline. En el
HTML `filelinks` sigue siendo un hermano de `meta`, así que la estructura de arriba no cambia.

- `status-rr` pinta la píldora en azul, y es solo para *revise and resubmit*.
- `status` a secas queda gris, y es para `Submitted`.
- No pongas ahí la cita de un paper publicado. Esa va como texto normal después de los
  coautores, sin píldora.

## Pendientes

### 1. PDFs que faltan

Desde el 31-07-2026 **todos los papers publicados tienen PDF**. Los archivos salieron de
`~/Dropbox/4.Bibliografia/Papers`, que es donde están las versiones finales de las revistas.
Si publicas uno nuevo, busca el PDF ahí primero.

El nombre en `pdf/` es corto y descriptivo, sin autores ni año. Por ejemplo
`Ramos-Silva (2023, TR-B) - Evasion and PT pricing and design.pdf` quedó como `fare-evasion.pdf`.

Quedan sin PDF solo cosas que no están publicadas:

| Paper | Nombre de archivo sugerido | Qué pasó |
|---|---|---|
| Welfare-improving taxes in the urban equilibrium | `pdf/welfare-improving-taxes.pdf` | la etiqueta `[pdf]` era texto plano, nunca tuvo enlace |
| Input third-degree price discrimination by congestible facilities | `pdf/input-price-discrimination.pdf` | `economia.uc.cl` lo borró; hay una copia en `website/temp/` sin revisar |
| Information frictions in rental voucher programs | `pdf/rental-vouchers.pdf` | por ahora solo hay slides, publicadas como `pdf/rental-vouchers-slides.pdf` |

Cuando lo único que hay son slides, el título va en `title-plain` y el enlace de `filelinks` dice
`Slides`, no `PDF`.

Ojo con una cosa: los PDFs que se subieron son la **versión tipografiada de la revista**, no el
manuscrito aceptado. Elsevier e INFORMS permiten publicar el manuscrito aceptado en una página
personal, pero no siempre la versión final. El de *Transportation Science* además trae impreso el
sello de descarga con la IP institucional. Si alguna vez llega un reclamo, la solución es
reemplazar ese archivo por el manuscrito aceptado, no bajar el enlace.

### 2. Cosas que conviene que confirmes

- **Dos títulos que actualicé según SSRN.** El sitio de Google tenía versiones viejas:
  - *"...on housing **supply**: the role of land-use regulation"* → en SSRN es *"...on housing **and
    prices**: the role of land-use regulation"*.
  - *"Transport infrastructure and urban form: **a comprehensive review**"* → en SSRN (revisado el
    21 de enero de 2026) es *"...**a review of causal evidence**"*.

  Si prefieres los títulos antiguos, revierte esas dos líneas.
- **Coautores que faltaban.** SSRN lista *"The social divide of urban land use regulatory changes"*
  con Kenzo Asahi, Diego Gil, Andrea Herrera, Javier Peñafiel y tú. El sitio solo mencionaba a Gil y
  Asahi. Usé la lista completa de SSRN.
- **Otros títulos que corregí contra Crossref**, porque el sitio no coincidía con lo publicado:
  *"Public transport and urban **form**"* → *"...urban **structure**"*; *"Public transport subsidies
  and the **shadow** cost of public funds"* → *"...the **marginal** cost of public funds: an
  interpretative review"*; *"**Airlines'** route structure competition"* → *"**Airline** route
  structure competition"*; *"...other urban policies"* → *"...other urban **transport** policies"*.
- **Correo.** Puse `hugosilvam@gmail.com` como pediste. El sitio anterior mostraba `husilva@uc.cl`.
- **Millennium Nucleus in Just Transport** aparece sin enlace porque no encontré un sitio oficial.
  Si existe, agrégalo en el primer párrafo de la bio.

### 3. Posicionamiento en Google: enlaces externos (auditoría del 11-11-2026)

El SEO dentro del sitio está hecho. Lo que falta son enlaces desde otros sitios hacia
`https://hugosilvam.github.io/`. Estado al 11-11-2026:

| Perfil | Estado |
|---|---|
| Google Scholar, ORCID, RePEc/IDEAS | Ya enlazan al sitio nuevo |
| `ing.uc.cl/academicos-e-investigadores/hugo-emilio-silva-montalva/` | Enlaza al Google Sites antiguo. Pedir cambio |
| `ing.uc.cl/transporte-y-logistica/team/hugo-silva/` | Sin enlace al sitio. Pedir que lo agreguen |
| `economia.uc.cl/profesores/hugo-silva/` | "Sitio web" va al Google Sites antiguo y "Descargar CV" a un PDF de 2023. Pedir cambio |
| `catlec.cl/equipo/hugo-silva-2/` y `transportejusto.cl/equipo/hugo-silva/` | Sin enlace directo; enlazan a la ficha de Ingeniería UC. Pedir enlace directo |
| SSRN, ResearchGate, LinkedIn | No se pudieron revisar (bloquean lectura automática). Revisar a mano |
| `sites.google.com/site/hugosilvam/` | Sigue en línea y compite con el sitio nuevo. Despublicar **después** de que las fichas UC estén corregidas |
| `https://www.hugosilva.cl` | Redirige bien, pero el certificado HTTPS de `www` falló en una prueba. Sin confirmar en navegador |

#### Estado al 24-11-2026

Posición en Google (búsquedas hechas ese día desde Chile):

| Búsqueda | Dónde sale `hugosilvam.github.io` |
|---|---|
| "Hugo Silva transporte UC" | Página 1, puesto 7, detrás de las fichas UC y LinkedIn |
| "Hugo E. Silva transport economics" | Puesto 3, **detrás del Google Sites antiguo** y de Economía UC |
| "Hugo Silva Montalva" | No aparece. La página nunca decía "Montalva" (corregido ese día: nombre completo en la bio y en `alternateName`) |

Cambios en los enlaces externos desde el 11-11:

- `economia.uc.cl/profesores/hugo-silva/` **ya enlaza** a `https://hugosilvam.github.io/` y al CV de 2026.
- `ing.uc.cl/academicos-e-investigadores/...` sigue enlazando a `sites.google.com/site/hugosilvam`.
  Es la ficha que Google muestra primero para casi todas las búsquedas, así que es el enlace que más pesa.
- `catlec.cl` y `transportejusto.cl` siguen sin enlace directo (enlazan a la ficha de Ingeniería UC).
- `sites.google.com/site/hugosilvam` ahora redirige a un login de Google (ya no es público), pero
  Google todavía lo tiene indexado y lo muestra arriba del sitio nuevo. Pedir su retiro en Search
  Console (herramienta "Retiros", URL del Google Sites) acelera que desaparezca.

Lo que queda y solo Hugo puede hacer (todo requiere su cuenta):

1. Search Console: confirmar que `sitemap.xml` está enviado y pedir indexación de `https://hugosilvam.github.io/`
   después de cada cambio grande (Inspección de URL → Solicitar indexación).
2. Search Console: pedir el retiro del Google Sites antiguo.
3. Escribir a Ingeniería UC (ficha de académico) y a CATLEC/TJUSTO para que el enlace apunte a
   `https://hugosilvam.github.io/`.
4. Revisar a mano que SSRN, ResearchGate y LinkedIn tengan el sitio nuevo como "website".

Hecho en Search Console el 24-11-2026 (sesión con Claude en el Chrome de Hugo):

- El sitemap llevaba desde el 5-8-2026 en estado "No se pudo obtener" con 0 páginas. Se volvió a enviar
  `sitemap.xml`; el archivo responde 200 en vivo. Revisar en unos días que el estado cambie a "Correcto".
- Inspección de URL de la portada: indexada. Se pidió reindexación (aceptada: "Indexing requested").
- `sites.google.com/site/hugosilvam/` ya no existe (404 incluso para el dueño; anónimo redirige a login).
  No es propiedad de Search Console, así que se usó la herramienta pública "Retirar contenido obsoleto"
  (search.google.com/search-console/remove-outdated-content). Solicitud enviada, estado "Pendiente".
- Panorama: 8 páginas indexadas, 0 con problemas, 21 clics desde búsqueda entre agosto y noviembre de 2026.
- Rendimiento por página (ago–nov 2026): portada 10 clics / 424 impresiones; `pdf/mohring-effect.pdf`
  6 / 658; el resto de los PDFs 0–2 clics. Consultas visibles: "mohring effect" (180 impresiones),
  "hugo silva uc" (24 impresiones, 0 clics: la gente elige las fichas UC).
- `pdf/wfh-migration-gender.pdf` (borrado el 11-2026) seguía recibiendo impresiones y daba 404. Se dejó
  en esa ruta una copia del PDF actual `telework-migration.pdf`. GitHub Pages no permite redirecciones
  de PDF, así que la copia es la única forma de no perder ese tráfico. Si se cambia el PDF del paper
  de teletrabajo, copiarlo a las dos rutas.

#### Estado al 16-12-2026

Revisión hecha por Claude leyendo las páginas públicas (sin entrar a Search Console ni buscar en Google):

- `ing.uc.cl/academicos-e-investigadores/hugo-emilio-silva-montalva/` **ya enlaza** a
  `https://hugosilvam.github.io/`. Era el enlace que más pesaba. `economia.uc.cl` también sigue enlazando.
- Siguen sin enlace directo: `ing.uc.cl/transporte-y-logistica/team/hugo-silva/` y
  `catlec.cl/equipo/hugo-silva-2/`. `transportejusto.cl` respondió 403 a la lectura automática; revisar a mano.
- `hugosilva.cl` y `www.hugosilva.cl` redirigen bien por HTTPS (302, certificado válido).
- `sitemap.xml`: `lastmod` de la portada actualizado al 16-12-2026.
- El SEO dentro del sitio no tiene pendientes. Lo que queda son enlaces externos (CATLEC, TJUSTO,
  ficha del departamento, SSRN, ResearchGate, LinkedIn) y revisar en Search Console que el sitemap
  esté en "Correcto" y que el retiro del Google Sites antiguo se haya aprobado.

Hecho en Search Console el 16-12-2026 (sesión con Claude en el Chrome de Hugo), después de cambiar
el título a "UC Chile":

- Inspección de URL de la portada: indexada (último rastreo: 24-11-2026). Se pidió reindexación
  ("Indexing requested"). No repetir la solicitud: no cambia la prioridad.
- Google Sites antiguo: la solicitud de retiro del 24-11 quedó "Denied: Outdated content not in
  index". Es decir, Google ya no lo tiene indexado. No queda nada que hacer ahí.
- Sitemap: seguía en "Couldn't fetch", sin fecha de última lectura. El archivo en vivo está bien
  (200, `application/xml`, sin BOM, también pidiéndolo como Googlebot). Se volvió a enviar
  ("Sitemap submitted successfully"). Es un problema conocido de Search Console con sitios
  `github.io` y no afecta la indexación: la portada está indexada y son solo dos páginas.
- Clics desde búsqueda en los últimos tres meses: 49.
