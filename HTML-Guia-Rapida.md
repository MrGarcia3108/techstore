# HTML5 — Guía rápida

Sintaxis, función y orden de las etiquetas. Los ejemplos son independientes.

## 1. Estructura básica

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi página</title>
    <link rel="stylesheet" href="./css/estilos.css">
</head>
<body>
    <h1>Hola mundo</h1>
    <p>Buenos días</p>
</body>
</html>
```

| Elemento | Función | Ejemplo |
|---|---|---|
| `<!DOCTYPE html>` | Declaración del documento HTML moderno; no es una etiqueta | `<!DOCTYPE html>` |
| `html` | Raíz del documento | `<html lang="es">...</html>` |
| `head` | Metadatos y recursos | `<head>...</head>` |
| `meta` | Metadatos | `<meta charset="UTF-8">` |
| `title` | Título de la pestaña | `<title>TechStore</title>` |
| `link` | Vincula recursos externos | `<link rel="stylesheet" href="css/estilos.css">` |
| `body` | Contenido del documento | `<body>...</body>` |
| `style` | CSS interno | `<style>p { color: blue; }</style>` |
| `script` | JavaScript | `<script src="app.js" defer></script>` |
| `base` | URL base para rutas relativas; máximo uno con href | `<base href="https://example.com/">` |

```html
<meta name="description" content="Tienda de tecnología">
<meta name="author" content="TechStore">
<link rel="icon" href="./imagenes/favicon.png">
<!-- Para Tailwind CLI, usar el archivo compilado -->
<link rel="stylesheet" href="./css/output.css">
```

### Sintaxis y anidamiento

```html
<p class="mensaje">Hola <strong>mundo</strong></p>
<!-- Comentario: no se muestra en la página -->
```

`p` es la etiqueta, `class` el atributo, `mensaje` su valor. Cierra primero la etiqueta que abriste al final. Las etiquetas vacías no tienen cierre.

## 2. Texto y encabezados

### Encabezados h1 a h6

```html
<h1>Tienda de tecnología</h1>
<h2>Productos</h2>
<h3>Computadores</h3>
<h4>Portátiles</h4>
<h5>Portátiles profesionales</h5>
<h6>Especificaciones adicionales</h6>
```

Representan seis niveles de jerarquía, no tamaños de letra. Normalmente utiliza un h1 principal y organiza los demás por nivel, sin saltarlos innecesariamente.

### Párrafos y separaciones

```html
<p>Buenos días.</p>
<p>Calle 10<br>Medellín, Colombia</p>
<hr>
<p>Nuevo tema.</p>
```

- `p`: párrafo; no contiene secciones, div ni otros párrafos.
- `br`: salto de línea dentro del texto, no para crear márgenes.
- `hr`: separación temática.
- `wbr`: oportunidad de salto de línea en una palabra larga: `super<wbr>computador`.

### Formato y significado del texto

| Etiqueta | Para qué sirve | Ejemplo |
|---|---|---|
| `strong` | Importancia | `<strong>Advertencia</strong>` |
| `b` | Llamar la atención sin importancia adicional | `<b>Producto nuevo</b>` |
| `em` | Énfasis | `<em>Muy importante</em>` |
| `i` | Voz alternativa o término técnico | `<i>Software</i>` |
| `mark` | Resaltar por relevancia | `<mark>Oferta</mark>` |
| `small` | Comentario secundario o letra pequeña | `<small>Aplican condiciones</small>` |
| `u` | Anotación no textual, por ejemplo error ortográfico | `<u>holaa</u>` |
| `s` | Información que ya no es vigente | `<s>$100.000</s>` |
| `del` | Contenido eliminado | `<del>Precio anterior</del>` |
| `ins` | Contenido añadido | `<ins>Precio nuevo</ins>` |
| `sub` | Subíndice | `H<sub>2</sub>O` |
| `sup` | Superíndice | `2<sup>3</sup>` |
| `abbr` | Abreviatura | `<abbr title="HyperText Markup Language">HTML</abbr>` |
| `dfn` | Término que se está definiendo | `<dfn>HTML</dfn> es un lenguaje de marcado.` |
| `q` | Cita corta en línea | `<q>Aprender practicando</q>` |
| `cite` | Título de una obra | `<cite>Don Quijote de la Mancha</cite>` |
| `code` | Fragmento de código | `<code>color: red;</code>` |
| `kbd` | Entrada del usuario | `<kbd>Ctrl</kbd> + <kbd>S</kbd>` |
| `samp` | Salida de un programa | `<samp>Archivo guardado</samp>` |
| `var` | Variable matemática o de código | `<var>x</var> + 2` |
| `pre` | Conserva espacios y saltos | `<pre>Texto    alineado</pre>` |

### Citas extensas y código

```html
<blockquote cite="https://example.com/articulo">
    <p>Una cita extensa de un artículo.</p>
</blockquote>
<p>Fuente: <cite>Artículo de ejemplo</cite></p>

<pre><code>&lt;h1&gt;Hola&lt;/h1&gt;
&lt;p&gt;Buenos días&lt;/p&gt;</code></pre>
```

`blockquote` contiene la cita; `cite` como atributo indica su URL y como etiqueta identifica el título de una obra. `pre` conserva el formato y `code` identifica el código. Escapa los signos HTML para mostrarlos literalmente.

## 3. Enlaces y rutas

```html
<a href="https://example.com">Sitio externo</a>
<a href="./paginas/productos.html">Productos</a>
<a href="../index.html">Volver al inicio</a>
<a href="#contacto">Ir a contacto</a>
<section id="contacto"><h2>Contacto</h2></section>
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Nueva pestaña</a>
<a href="mailto:correo@example.com">Enviar correo</a>
<a href="tel:+573001234567">Llamar</a>
<a href="./archivos/catalogo.pdf" download>Descargar catálogo</a>
<a href="./index.html"><img src="./imagenes/logo.png" alt="Ir al inicio"></a>
```

| Atributo de a | Función |
|---|---|
| `href` | Destino |
| `target="_self"` | Misma pestaña (predeterminado) |
| `target="_blank"` | Nueva pestaña o ventana |
| `rel="noopener"` | Evita acceso a la ventana de origen |
| `rel="noreferrer"` | Omite información de referencia y aplica noopener |
| `rel="nofollow"` | Indica que no se respalda el enlace, entre otros usos |
| `download` | Solicita descarga; sujeto a restricciones del navegador y origen |

| Ruta | Significado |
|---|---|
| `https://example.com/a.html` | URL absoluta |
| `./archivo.html` | Carpeta actual |
| `imagenes/foto.jpg` | Subcarpeta de la actual |
| `../archivo.html` | Subir un nivel |
| `../../archivo.html` | Subir dos niveles |
| `/archivo.html` | Raíz del sitio, no necesariamente del repositorio |
| `#contacto` | Fragmento del documento |
| `index.html#contacto` | Fragmento de otro documento |

## 4. Multimedia

### Imágenes: img

```html
<img src="./imagenes/portatil.jpg" alt="Portátil gris abierto" width="400" height="300" loading="lazy">
```

`src`: ruta; `alt`: alternativa textual (vacío si es puramente decorativa); `width` y `height`: dimensiones numéricas; `title`: información adicional opcional; `loading="lazy"` retrasa la carga, `eager` solicita carga normal inmediata. Conserva la proporción real de la imagen.

### figure y figcaption

```html
<figure>
    <img src="./imagenes/portatil.jpg" alt="Portátil gris">
    <figcaption>Portátil de la colección 2026.</figcaption>
</figure>
```

`figure` agrupa contenido autocontenido; `figcaption` es su leyenda opcional, como primer o último hijo.

### picture y source

```html
<picture>
    <source media="(min-width: 800px)" srcset="./imagenes/grande.webp">
    <source type="image/webp" srcset="./imagenes/pequena.webp">
    <img src="./imagenes/pequena.jpg" alt="Catálogo de productos">
</picture>
```

Orden: `picture` → uno o más `source` opcionales → `img` obligatorio como alternativa. `media` establece condición; `type` indica formato; `srcset` indica candidatos de imagen. En `img` también se pueden usar `srcset` y `sizes` para imágenes responsivas.

### audio

```html
<audio controls preload="metadata">
    <source src="./audio/presentacion.mp3" type="audio/mpeg">
    <source src="./audio/presentacion.ogg" type="audio/ogg">
    Tu navegador no admite audio.
</audio>
```

### video y track

```html
<video controls width="640" poster="./imagenes/portada.jpg" preload="metadata" playsinline>
    <source src="./videos/demo.mp4" type="video/mp4">
    <source src="./videos/demo.webm" type="video/webm">
    <track src="./videos/espanol.vtt" kind="subtitles" srclang="es" label="Español" default>
    Tu navegador no admite video.
</video>
```

```text
WEBVTT

00:00:00.000 --> 00:00:03.000
Bienvenido a TechStore.
```

| Atributo | Función |
|---|---|
| `src` | Archivo multimedia; puede usarse en audio/video en lugar de source |
| `controls` | Controles de reproducción |
| `autoplay` | Solicita reproducción automática, sujeta a bloqueo del navegador |
| `muted` | Silencia inicialmente |
| `loop` | Repite |
| `preload` | `none`, `metadata`, `auto`: sugerencia de precarga |
| `poster` | Portada del video |
| `playsinline` | Solicita reproducción en línea del video |
| `kind` | Tipo de pista: subtitles, captions, descriptions, chapters, metadata |
| `srclang` | Idioma de la pista |
| `label` | Nombre visible de la pista |
| `default` | Pista predeterminada |

Orden habitual: audio/video → source (si no hay src en el padre) → track opcional → texto alternativo. Los atributos booleanos se activan por presencia: `muted="false"` también silencia.

### iframe, embed, map y area

```html
<iframe src="./paginas/productos.html" title="Catálogo" width="600" height="400" loading="lazy"></iframe>
<embed src="./archivos/catalogo.pdf" type="application/pdf" width="600" height="400">

<img src="./imagenes/plano.png" alt="Plano de la tienda" usemap="#plano" width="300" height="200">
<map name="plano">
    <area shape="rect" coords="0,0,150,200" href="./paginas/productos.html" alt="Zona de productos">
</map>
```

`iframe` incrusta otro documento (también reproductores con URL de inserción autorizada); `embed` incrusta un recurso externo; `map` define zonas clicables y `area` cada zona. `shape`: rect, circle, poly, default; `coords`: coordenadas según la forma. Las rutas son ejemplos y requieren archivos reales.

## 5. Listas

### ul y li: lista desordenada

```html
<ul>
    <li>Computadores</li>
    <li>Teclados</li>
</ul>
```

### ol y li: lista ordenada

```html
<ol type="1" start="3">
    <li>Instalar Node.js</li>
    <li>Instalar Tailwind</li>
    <li value="8">Compilar CSS</li>
</ol>
<ol reversed>
    <li>Tercer lugar</li>
    <li>Segundo lugar</li>
</ol>
```

`type`: 1, A, a, I, i; `start`: número inicial; `reversed`: orden descendente; `value` en li de ol cambia su número. Para cambiar viñetas visuales usa CSS.

### Listas anidadas

```html
<ul>
    <li>Computadores
        <ul>
            <li>Portátiles</li>
            <li>Escritorio</li>
        </ul>
    </li>
</ul>
```

La lista interna va dentro del `li`, no como hermana de este.

### dl, dt y dd: lista de descripciones

```html
<dl>
    <dt>RAM</dt>
    <dd>Memoria de acceso aleatorio.</dd>
    <dt>SSD</dt>
    <dd>Unidad de estado sólido.</dd>
</dl>
```

`dl` agrupa términos y descripciones; `dt` es el término y `dd` su descripción. Puede haber varios términos o descripciones por grupo.

## 6. Contenedores y atributos globales

```html
<div class="producto destacado" id="producto-1">
    <p>Precio: <span class="precio">$150.000</span></p>
</div>
```

`div` agrupa contenido sin significado semántico específico; `span` agrupa fragmentos en línea. Prefiere etiquetas semánticas cuando correspondan.

| Atributo global | Ejemplo | Función |
|---|---|---|
| class | `class="producto destacado"` | Clases reutilizables separadas por espacios |
| id | `id="contacto"` | Identificador único en el documento |
| title | `title="Información adicional"` | Información complementaria |
| lang | `lang="es"` | Idioma |
| hidden | `hidden` | Oculta contenido |
| contenteditable | `contenteditable="true"` | Permite edición |
| style | `style="color: red;"` | CSS en línea |
| data-* | `data-producto="123"` | Datos personalizados |
| tabindex | `tabindex="0"` | Incluye en orden natural de foco; -1 permite foco programático |
| dir | `dir="rtl"` | Dirección del texto: ltr, rtl, auto |

```html
<p contenteditable="true">Puedes editar este texto.</p>
<p hidden>Contenido oculto.</p>
```

## 7. HTML semántico

| Etiqueta | Función |
|---|---|
| header | Encabezado de página o sección |
| nav | Navegación importante |
| main | Contenido principal; normalmente uno visible |
| section | Sección temática, normalmente con encabezado |
| article | Contenido independiente, como producto o noticia |
| aside | Contenido complementario |
| footer | Pie de página o sección |
| address | Información de contacto del artículo o documento correspondiente |
| time | Fecha u hora legible por máquinas |
| figure / figcaption | Contenido autocontenido y su leyenda |

```html
<header>
    <h1>TechStore</h1>
    <nav aria-label="Navegación principal">
        <ul>
            <li><a href="#productos">Productos</a></li>
        </ul>
    </nav>
</header>
<main>
    <section id="productos">
        <h2>Catálogo</h2>
        <article>
            <h3>Portátil</h3>
            <p>16 GB de RAM.</p>
            <time datetime="2026-12-06">6 de diciembre de 2026</time>
        </article>
    </section>
    <aside>
        <h2>Ofertas</h2>
        <p>Descuentos disponibles.</p>
    </aside>
</main>
<footer>
    <address><a href="mailto:correo@example.com">Contacto</a></address>
    <p>TechStore &copy; 2026</p>
</footer>
```

Este es un orden habitual, no una estructura obligatoria para todas las páginas. header y footer también pueden pertenecer a un article. No anides main dentro de header, nav, article, aside o footer.

## 8. Tablas

```html
<table>
    <caption>Inventario de productos</caption>
    <colgroup>
        <col>
        <col span="2">
    </colgroup>
    <thead>
        <tr>
            <th scope="col">Producto</th>
            <th scope="col">Cantidad</th>
            <th scope="col">Precio</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Teclado</th>
            <td>2</td>
            <td>$100.000</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <th scope="row" colspan="2">Total</th>
            <td>$200.000</td>
        </tr>
    </tfoot>
</table>
```

| Etiqueta | Función |
|---|---|
| table | Tabla de datos |
| caption | Título de tabla, primer hijo si existe |
| colgroup | Grupo de columnas, antes de las filas |
| col | Columna o grupo mediante span |
| thead | Grupo de filas de encabezado |
| tbody | Grupo de filas de datos |
| tfoot | Grupo de filas de pie |
| tr | Fila |
| th | Celda de encabezado |
| td | Celda de datos |

Orden recomendado: table → caption → colgroup → thead → tbody → tfoot. Dentro de los grupos van tr y dentro de tr van th o td. caption, colgroup, thead y tfoot son opcionales; tbody puede omitirse en ciertos casos, pero conviene escribirlo explícitamente.

### Combinar celdas

`<td colspan="2">Total</td>` combina columnas; `<td rowspan="2">Accesorios</td>` combina filas; `scope` relaciona encabezados con filas, columnas o grupos. Usa CSS para bordes y colores, no atributos visuales antiguos.

## 9. Formularios

### Estructura básica y etiquetas relacionadas

```html
<form action="/registro" method="post">
    <fieldset>
        <legend>Datos personales</legend>
        <label for="nombre">Nombre</label>
        <input type="text" id="nombre" name="nombre" required>
        <label for="correo">Correo</label>
        <input type="email" id="correo" name="correo" required>
    </fieldset>
    <button type="submit">Enviar</button>
    <button type="reset">Restablecer</button>
</form>
```

`form` agrupa controles; `fieldset` agrupa campos relacionados; `legend` es el título del grupo (primer hijo); `label` identifica un control mediante `for` igual a su `id`; `input` captura datos; `button` ejecuta acciones. No anides formularios. `name` identifica el dato enviado al servidor. La ruta /registro es ilustrativa: HTML por sí solo no guarda datos.

| Atributo de form | Función |
|---|---|
| action | URL receptora |
| method="get" | Envía datos en la URL; útil para búsquedas |
| method="post" | Envía datos en el cuerpo de la petición |
| enctype="multipart/form-data" | Necesario para subir archivos mediante POST |
| autocomplete | on u off, sugerencias de autocompletado |
| novalidate | Omite validación nativa al enviar |

### Los 22 tipos de input

Los fragmentos siguientes son ejemplos independientes. En un formulario real añade label asociado, id único y name cuando corresponda.

| Tipo | Función | Ejemplo |
|---|---|---|
| text | Texto corto | `<input type="text" name="nombre">` |
| password | Oculta visualmente caracteres | `<input type="password" name="clave">` |
| email | Correo electrónico | `<input type="email" name="correo">` |
| number | Número | `<input type="number" min="1" max="10" name="cantidad">` |
| tel | Teléfono | `<input type="tel" name="telefono">` |
| url | URL | `<input type="url" name="web">` |
| search | Búsqueda | `<input type="search" name="q">` |
| date | Fecha | `<input type="date" name="fecha">` |
| time | Hora | `<input type="time" name="hora">` |
| datetime-local | Fecha y hora sin zona horaria | `<input type="datetime-local" name="cita">` |
| month | Mes y año | `<input type="month" name="mes">` |
| week | Semana y año | `<input type="week" name="semana">` |
| color | Color | `<input type="color" name="color" value="#2563eb">` |
| range | Deslizador | `<input type="range" min="0" max="100" name="nivel">` |
| checkbox | Selección independiente | `<input type="checkbox" name="acepto" value="si">` |
| radio | Una opción por grupo | `<input type="radio" name="pago" value="efectivo">` |
| file | Selección de archivos | `<input type="file" name="foto" accept="image/*">` |
| hidden | Dato no visible (no secreto) | `<input type="hidden" name="producto" value="123">` |
| submit | Enviar | `<input type="submit" value="Enviar">` |
| reset | Restablecer | `<input type="reset" value="Limpiar">` |
| button | Botón sin acción predeterminada | `<input type="button" value="Abrir">` |
| image | Botón de envío con imagen | `<input type="image" src="enviar.png" alt="Enviar">` |

### Atributos de controles

| Atributo | Función / ejemplo |
|---|---|
| type | Tipo de control: `type="email"` |
| name | Nombre del dato: `name="correo"` |
| value | Valor inicial o de envío: `value="si"` |
| placeholder | Pista, no reemplaza label: `placeholder="Tu nombre"` |
| required | Obligatorio |
| disabled | Deshabilitado; normalmente no se envía |
| readonly | Solo lectura en controles compatibles; sí puede enviarse |
| checked | Selección inicial de radio o checkbox |
| selected | Selección inicial de option |
| min / max | Límites numéricos o temporales |
| step | Incremento: `step="0.5"` |
| minlength / maxlength | Longitud de texto |
| pattern | Patrón de validación: `pattern="[0-9]{5}"` |
| multiple | Varias opciones, archivos o correos según el control |
| accept | Tipos de archivo sugeridos: `accept="image/*"` |
| autocomplete | Sugerencia: `autocomplete="email"` |
| list | ID de un datalist |
| autofocus | Solicita foco inicial; usar con cuidado |
| size | Tamaño visible según el control |
| form | ID del formulario asociado |

### Radio y checkbox

```html
<fieldset>
    <legend>Método de pago</legend>
    <label><input type="radio" name="pago" value="efectivo" checked> Efectivo</label>
    <label><input type="radio" name="pago" value="tarjeta"> Tarjeta</label>
</fieldset>
<label><input type="checkbox" name="acepto" value="si" required> Acepto condiciones</label>
```

Los radio del mismo grupo comparten name; los checkbox permiten selecciones independientes. Los no marcados normalmente no se envían.

### textarea

```html
<label for="mensaje">Mensaje</label>
<textarea id="mensaje" name="mensaje" rows="5" cols="30" maxlength="500" required></textarea>
```

Texto de varias líneas. `rows` y `cols` indican dimensiones iniciales; el valor inicial va entre etiquetas.

### select, option y optgroup

```html
<label for="categoria">Categoría</label>
<select id="categoria" name="categoria" required>
    <option value="" selected disabled>Selecciona una opción</option>
    <optgroup label="Computadores">
        <option value="portatil">Portátil</option>
        <option value="escritorio">Escritorio</option>
    </optgroup>
    <optgroup label="Accesorios">
        <option value="teclado">Teclado</option>
    </optgroup>
</select>
```

Orden: select → option directamente o dentro de optgroup. `multiple` permite varias selecciones; `size` indica opciones visibles; `value` es el dato enviado; `label` nombra el grupo.

### datalist

```html
<label for="ciudad">Ciudad</label>
<input id="ciudad" name="ciudad" list="ciudades">
<datalist id="ciudades">
    <option value="Medellín"></option>
    <option value="Bogotá"></option>
</datalist>
```

Ofrece sugerencias, pero normalmente permite escribir otros valores. El atributo list coincide con el id de datalist.

### button

```html
<button type="submit">Enviar</button>
<button type="reset">Restablecer</button>
<button type="button">Abrir menú</button>
<button type="button" disabled>No disponible</button>
```

Dentro de form, el tipo predeterminado suele ser submit. Especifica type. Un botón de tipo button necesita comportamiento adicional para realizar una acción.

### progress, meter y output

```html
<label for="carga">Descarga</label>
<progress id="carga" value="70" max="100">70%</progress>
<label for="stock">Inventario</label>
<meter id="stock" min="0" max="100" low="20" high="80" optimum="90" value="65">65%</meter>
<output name="total">$150.000</output>
```

`progress` representa avance de una tarea (sin value es indeterminado); `meter` representa una medición dentro de un rango conocido; `output` representa un resultado de cálculo y puede asociarse a controles mediante `for` con sus IDs separados por espacios. No calcula automáticamente.

## 10. Elementos interactivos

### details y summary

```html
<details>
    <summary>¿Cuál es la garantía?</summary>
    <p>Un año de garantía.</p>
</details>
```

summary debe ser el primer hijo de details; open lo muestra expandido inicialmente. Funciona sin JavaScript.

### dialog

```html
<dialog open>
    <h2>Confirmación</h2>
    <p>¿Deseas continuar?</p>
    <form method="dialog">
        <button type="submit">Cerrar</button>
    </form>
</dialog>
```

`dialog` representa un cuadro de diálogo. `open` lo muestra de forma no modal; para abrirlo como modal normalmente se utiliza JavaScript con `showModal()`. El formulario con method="dialog" permite cerrarlo sin enviar datos al servidor.

## 11. Etiquetas sin cierre

`area`, `base`, `br`, `col`, `embed`, `hr`, `img`, `input`, `link`, `meta`, `source`, `track`, `wbr`.

No admiten contenido ni etiqueta de cierre.

## 12. Caracteres especiales y accesibilidad

| Referencia HTML | Resultado |
|---|---|
| `&lt;` | < |
| `&gt;` | > |
| `&amp;` | & |
| `&quot;` | Comillas dobles |
| `&apos;` | Apóstrofo |
| `&nbsp;` | Espacio no separable |
| `&copy;` | © |
| `&reg;` | ® |
| `&trade;` | ™ |
| `&euro;` | € |

```html
<p>La etiqueta &lt;p&gt; representa un párrafo.</p>
<button type="button" aria-label="Cerrar">×</button>
<p id="ayuda">Escribe tu correo personal.</p>
<label for="email">Correo</label>
<input id="email" type="email" name="email" aria-describedby="ayuda">
```

- Usa lang en html, encabezados jerárquicos y etiquetas semánticas.
- Añade alt a imágenes y title descriptivo a iframe.
- Asocia label con los campos; no uses placeholder como sustituto.
- Usa aria-label cuando un control no tenga nombre visible adecuado, aria-labelledby para referenciar un nombre existente y aria-describedby para descripciones adicionales.
- Prefiere controles nativos antes que añadir role a un div. ARIA no agrega comportamiento de teclado.
- No uses tabindex positivo para forzar el orden de navegación.
- Mantén foco visible, contraste adecuado y navegación por teclado.
- Valida el HTML en https://validator.w3.org/nu/.

## Referencias de consulta

- [MDN: HTML](https://developer.mozilla.org/es/docs/Web/HTML)
- [MDN: elementos HTML](https://developer.mozilla.org/es/docs/Web/HTML/Reference/Elements)
- [Estándar HTML](https://html.spec.whatwg.org/)


> Las rutas son ilustrativas. Los formularios requieren un servidor para procesar datos. Ejemplos no ejecutados en navegador.
