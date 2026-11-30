# Guía de la página web del consultorio

Esta guía tiene dos partes. La **Parte A** explica la página de forma sencilla, sin tecnicismos. La **Parte B** explica cómo se construyó, qué herramientas se usaron y cómo funciona el código por dentro.

---

# PARTE A: Explicación sencilla

## 1. ¿Qué es esta página?

Es el sitio web del consultorio de Cirugía Cardiotorácica del Dr. Orlando Ayca Mamani, en Cochabamba. Funciona como una tarjeta de presentación en internet: los pacientes pueden conocer al equipo, revisar los servicios, ver videos informativos, leer artículos, ubicar el consultorio y solicitar una cita.

Se adapta al tamaño de la pantalla, así que se ve bien en computadora, tablet y celular.

## 2. ¿Qué encuentra el paciente?

- **Inicio:** nombre del consultorio, especialidad y botón para pedir cita.
- **Nosotros:** historia, misión, visión, valores y objetivos.
- **Equipo:** foto y currículum del Dr. Orlando Ayca Mamani, y tarjetas del resto del personal.
- **Servicios:** las ocho áreas de tratamiento, cada una con una breve explicación.
- **Agendar cita:** calendario, horarios disponibles y formulario de datos.
- **Contacto:** teléfono, WhatsApp, correo, dirección, mapa y enlaces a redes sociales.
- **Educación:** dos videos y dos artículos de divulgación que se leen dentro de la página.
- **Pie de página:** datos de contacto, derechos reservados y aviso de privacidad.

## 3. ¿Cómo funciona la cita?

1. El paciente elige un día en el calendario. Los domingos no hay atención, y los días pasados o muy lejanos aparecen desactivados.
2. Aparecen los horarios libres. Los que ya están ocupados no se pueden elegir.
3. El paciente llena su nombre, teléfono, correo y motivo de consulta.
4. La página muestra un **código de cita** y un botón para enviar el mensaje por WhatsApp al consultorio.

**Importante:** en la versión actual, la cita se guarda solo en el navegador donde se llenó el formulario. Todavía no llega automáticamente al consultorio. Ver la sección 11.

## 4. ¿Cómo se hizo, en pocas palabras?

La página usa tres lenguajes que trabajan juntos. Se pueden comparar con la construcción de una casa:

- **HTML (la estructura):** define qué hay en la página, como los muros y las habitaciones: títulos, textos, fotos y botones.
- **CSS (el diseño):** define cómo se ve todo: colores, letras, espacios y la forma de las tarjetas. También adapta la página a cada pantalla.
- **JavaScript (el comportamiento):** da vida a la página: el calendario, la revisión del formulario, los videos, el menú del celular y la lectura de artículos.

Todo está en **un solo archivo**, `index.html`, más una carpeta `fotos` con el logo y la foto del doctor.

## 5. ¿Cómo se cambia la información?

Toda la información editable está en un bloque llamado **DATOS**, al inicio del código. Ahí se cambia el nombre, cargo, fotos, currículum, videos, artículos, teléfono, WhatsApp, correo, dirección y redes. Se modifica solo el texto entre comillas y se guarda el archivo.

Los textos entre corchetes, como `[Universidad]`, deben completarse con datos reales.

## 6. ¿Cómo se publica?

Para tener una dirección pública se sube el archivo `index.html` y la carpeta `fotos` a un servicio de alojamiento gratuito, como **GitHub Pages** o **Netlify**. También se puede comprar un dominio propio, como `www.nombre.com`.

---

# PARTE B: Explicación técnica

## 7. Herramientas y tecnologías usadas

| Herramienta | Para qué sirve | ¿Por qué se eligió? |
|---|---|---|
| **HTML5** | Estructura y contenido | Es el estándar de todas las páginas web. |
| **CSS3** | Diseño, colores, animaciones y adaptación a pantallas | Permite diseño moderno sin imágenes ni programas externos. |
| **JavaScript (ES2020+)** | Lógica: calendario, formulario, videos, artículos, administración | Es el lenguaje que entienden todos los navegadores. |
| **SVG** | Iconos y el ECG animado | Son gráficos vectoriales: se ven nítidos en cualquier tamaño y pesan muy poco. |
| **localStorage** | Guardar las citas en el navegador | Es una función del navegador que no requiere servidor ni base de datos. |
| **YouTube (modo privado)** | Reproducir videos dentro de la página | Se usa el dominio `youtube-nocookie.com`, que no guarda cookies de seguimiento. |
| **Google Maps (embed)** | Mapa integrado | Se incrusta con un enlace público, sin necesidad de una clave de API. |
| **WhatsApp (wa.me)** | Botón que abre un chat con mensaje escrito | Funciona en celular y computadora sin programación adicional. |
| **VS Code** | Editor donde se escribe y revisa el código | Es gratuito y muestra colores que facilitan la lectura. |
| **Herramientas de desarrollador del navegador (F12)** | Revisar errores y probar cambios | Vienen incluidas en Chrome, Edge y Firefox. |

**Lo que NO se usó:** no hay frameworks como React, Vue o Bootstrap, ni librerías externas. Esto hace que la página:

- Cargue rápido, porque pesa poco y no depende de otros archivos.
- No se rompa cuando una librería cambia de versión.
- Sea fácil de mantener, porque todo está en un solo lugar.

**Fuentes:** se usan las letras que ya tiene el sistema (Segoe UI en Windows, o Inter, Roboto y otras de respaldo). No se descargan fuentes de internet.

## 8. Estructura del archivo

El archivo `index.html` tiene cuatro bloques principales, en este orden:

1. **`<head>`:** título de la pestaña, descripción para buscadores, adaptación al celular y todo el CSS dentro de `<style>`.
2. **`<body>` con el sprite de iconos:** un bloque SVG oculto que guarda todos los iconos. Luego se reutilizan con `<use href="#i-heart"/>`. Así no se repite el código de cada icono.
3. **Contenido visible:** encabezado con menú, secciones (`<section id="...">`), pie de página y la ventana emergente (modal) que se usa para artículos, aviso de privacidad y panel de administración.
4. **`<script>`:** el bloque `DATOS` y toda la lógica.

Cada sección tiene un `id` (por ejemplo `id="citas"`). Por eso los enlaces del menú como `href="#citas"` llevan directo a esa parte de la página.

## 9. El CSS por dentro

**Variables de color.** Al inicio hay una lista de colores con nombres:

```css
:root{
  --navy:#0b2545; --celeste:#8ecae6; --red:#c62828; ...
}
```

Cada vez que se usa `var(--navy)`, se toma ese color. Si quieres cambiar el azul de toda la página, basta con modificar una línea.

**Diseño en cuadrícula (grid).** Las tarjetas de servicios, valores y contacto se acomodan con `display:grid`. Por ejemplo, `repeat(4,1fr)` significa cuatro columnas del mismo tamaño.

**Adaptación a pantallas (responsive).** Las reglas `@media` cambian el diseño según el ancho de la pantalla:

- Menos de 960 px: el menú se vuelve un botón de tres rayas.
- Menos de 900 px: las columnas se apilan.
- Menos de 600 px: las tarjetas ocupan una sola columna.

**Animaciones.**

- El **ECG** del inicio usa `stroke-dasharray` y `stroke-dashoffset` para simular que una línea se dibuja sola.
- Las secciones aparecen con suavidad gracias a la clase `.reveal`, que JavaScript activa cuando el elemento entra en pantalla.

**Detalle importante:** la clase `js` se agrega desde JavaScript. Por eso las secciones solo se ocultan para animarse cuando el script funciona. Si el navegador no ejecuta JavaScript, todo el contenido sigue visible.

## 10. El JavaScript por dentro

### 10.1 El bloque DATOS

Es un objeto que agrupa toda la información editable:

```js
const DATOS = {
  medico: { nombre: "...", foto: "fotos/orlando.jpeg", ... },
  equipo: [ ... ],
  videos: [ ... ],
  articulos: [ ... ],
  contacto: { ... },
  adminPin: "1234",
  endpoint: ""
};
```

El resto del código **lee** estos datos y los coloca en la página. Por eso cambiar un dato aquí se refleja en todo el sitio.

### 10.2 Cómo se rellenan los datos

- **`aplicarDatos()`** busca los elementos con el atributo `data-b` (por ejemplo `data-b="medico.nombre"`) y les escribe el valor correspondiente. Así el nombre aparece en varios lugares sin repetirlo a mano.
- **`avatar(foto)`** crea la imagen del perfil. Si la ruta está vacía, muestra la silueta.
- **`idVideo(texto)`** toma un enlace de YouTube, como `youtu.be/7PpidBmoA4c`, y extrae solo el código de 11 caracteres usando una expresión regular. Así se puede pegar el enlace completo.
- **`renderVideos()`** y **`renderArticulos()`** crean las tarjetas a partir de los arreglos `videos` y `articulos`.

### 10.3 El calendario de citas

Es la parte más compleja del código. Funciona con tres piezas:

**a) Generar los horarios de un día:**

```js
function horariosDia(date) {
  if (date.getDay() === 0) return [];   // domingo: no hay atención
  // recorre de 30 en 30 minutos: 08:00–12:00 y 14:00–17:00
}
```

Los sábados solo se atiende por la mañana.

**b) Decidir si un día está disponible:** un día es elegible si no es pasado, no supera 60 días hacia adelante y tiene al menos un horario libre.

**c) Dibujar el calendario:** `renderCal()` calcula en qué día de la semana cae el primero del mes (la semana empieza en lunes) y crea un botón por cada día. Los días no disponibles se marcan como desactivados.

El estado se guarda en variables sencillas:

```js
let sel = { fecha: null, hora: null };
```

Cuando el paciente elige una fecha u hora, se actualiza `sel` y se vuelve a dibujar lo necesario.

### 10.4 Validación del formulario

Cada campo tiene una regla:

```js
correo: [v => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v.trim()), "Ingresa un correo válido."]
```

La expresión regular revisa que el correo tenga la forma `texto@texto.texto`. Si algún campo no pasa, se muestra el mensaje en rojo debajo de él.

Antes de guardar, el código vuelve a revisar que el horario siga libre, por si otra persona lo eligió hace unos segundos.

### 10.5 Guardar la cita

La cita es un objeto con esta forma:

```js
{ codigo: "CIT-…", fecha: "2026-12-03", hora: "09:30",
  nombre: "...", telefono: "...", correo: "...", motivo: "...", detalle: "...", creado: "..." }
```

Se guarda en `localStorage`, una especie de cajón del navegador, bajo la clave `cardio_citas`. Los datos se convierten a texto con `JSON.stringify` y se leen de vuelta con `JSON.parse`.

Si en `DATOS.endpoint` se pone la dirección de un servicio externo, la cita también se envía con `fetch` (una petición de envío). Esa es la conexión pendiente con Google Sheets.

### 10.6 Panel de administración

Se abre al escribir `#admin` al final de la dirección. Pide la clave, compara el texto con `DATOS.adminPin` y, si coincide, muestra una tabla con las citas guardadas en ese navegador.

El botón **Descargar CSV** crea un archivo que Excel puede abrir. El texto se inserta con `textContent`, que trata cualquier contenido como texto normal, así que nadie puede colar código dañino en la tabla.

### 10.7 Ventana emergente (modal)

Un solo elemento `#modal` se reutiliza para tres cosas: artículos, aviso de privacidad y panel de administración. Se muestra agregando la clase `show` y se cierra con el botón, haciendo clic fuera o presionando Escape.

### 10.8 Menú del celular

El botón de tres rayas alterna las clases `open` del menú y del encabezado. En el CSS, esas clases cambian la posición del menú para que aparezca con una transición suave.

## 11. Limitaciones actuales

- **Las citas solo se guardan en el navegador que las creó.** Para que lleguen al consultorio se necesita un servidor o un servicio externo, como Google Apps Script con una hoja de Google Sheets.
- **La clave del panel (`1234`) está visible para cualquiera que mire el código.** Un panel de verdad necesita inicio de sesión en un servidor.
- **La validación ocurre en el navegador.** Cualquiera puede saltarla, por eso el servidor también debe revisar los datos cuando exista.
- **No hay protección contra spam.** Alguien podría llenar el formulario muchas veces. Se puede agregar un captcha más adelante.
- **Los enlaces de redes y la dirección de correo son de ejemplo** hasta confirmar los datos definitivos.

## 12. Cómo ampliar la página

- **Conectar las citas a Google Sheets:** crear una hoja, abrir Apps Script, escribir una función que reciba el dato y lo agregue como fila, publicarla como aplicación web y pegar la dirección en `DATOS.endpoint`.
- **Agregar un nuevo servicio:** copiar una tarjeta de la sección `servicios`, cambiar el icono y el texto.
- **Agregar un artículo:** añadir un bloque nuevo dentro de `articulos` con título, fecha, resumen y párrafos.
- **Cambiar colores:** modificar las variables `:root` del CSS.

## 13. Glosario técnico

- **Sprite SVG:** conjunto de iconos guardados en un solo lugar y reutilizados.
- **Expresión regular (regex):** patrón de texto que sirve para validar formatos, como el de un correo.
- **Evento:** algo que ocurre en la página, como un clic o el cambio de tamaño de pantalla.
- **Clase CSS:** etiqueta que agrupa estilos y que JavaScript puede activar o desactivar.
- **API / endpoint:** dirección a la que la página envía datos para que otro servicio los reciba.
- **Hosting estático:** alojamiento que sirve archivos tal cual, sin necesidad de un servidor programado.
