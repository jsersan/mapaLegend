# 🗺️ Mapa Legend

Aplicación web de ejemplo que muestra un mapa de Google centrado en Euskadi con una leyenda interactiva de categorías.

[![GitHub](https://img.shields.io/badge/GitHub-jsersan%2FmapaLegend-181717?logo=github)](https://github.com/jsersan/mapaLegend)
[![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Google Maps](https://img.shields.io/badge/Google%20Maps-API-4285F4?logo=googlemaps&logoColor=white)](https://developers.google.com/maps)

## 📋 Descripción

**Mapa Legend** es una aplicación web estática que sirve como base para crear mapas de Google con una leyenda de categorías. El mapa está centrado en Euskadi y muestra una leyenda flotante con diferentes tipos de recursos: capitales, museos, aeropuertos, restaurantes y turismo destacado.

El proyecto se centra en la creación y gestión de la leyenda. Cada categoría se representa con un icono y un enlace que añade un parámetro `tipo` a la URL. La aplicación lee ese parámetro y lo utiliza para determinar qué categoría se ha seleccionado.

Actualmente, la función `cargarDatos` solo registra la categoría en la consola. El proyecto está pensado como plantilla o ejercicio práctico para añadir después la carga de datos y la creación de marcadores.

## ✨ Características

- 🗺️ Mapa interactivo centrado en Euskadi.
- 🎛️ Leyenda flotante integrada en el mapa.
- 🏛️ Categoría de capitales.
- 🖼️ Categoría de museos.
- ✈️ Categoría de aeropuertos.
- 🍽️ Categoría de restaurantes.
- 📷 Categoría de turismo destacado.
- 🔗 Navegación por categorías mediante el parámetro `?tipo=`.
- 📍 Estructura preparada para añadir marcadores y datos.
- 🚀 Sin dependencias, sin instalación de paquetes y sin build.

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la página, mapa y leyenda |
| CSS3 | Estilos del mapa y de la leyenda |
| JavaScript (ES6+) | Inicialización del mapa, leyenda y lectura de parámetros |
| Google Maps JavaScript API | Renderizado del mapa y controles personalizados |
| URLSearchParams manual | Lectura del parámetro `tipo` desde la URL |

## 📁 Estructura del proyecto

```text
mapaLegend/
├── css/
│   └── styles.css       # Estilos del mapa y de la leyenda
├── script/
│   └── app.js           # Mapa, leyenda, parámetros y categorías
├── index.html           # Página principal y carga de Google Maps
├── LICENSE              # Licencia GPL-3.0
└── README.md            # Documentación del proyecto
```

## 🚀 Puesta en marcha

### Requisitos previos

- Un navegador web moderno (Chrome, Firefox, Edge o Safari).
- Una clave válida de Google Maps JavaScript API.
- Python 3, Node.js o cualquier servidor HTTP local para servir los archivos.

> No es necesario instalar dependencias ni ejecutar `npm install`.

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/mapaLegend.git
cd mapaLegend
```

### 2. Configurar la clave de Google Maps

Abre `index.html` y sustituye `APIKEY` por tu clave real:

```html
<script
  src="https://maps.googleapis.com/maps/api/js?key=TU_API_KEY&callback=initMap"
  async
  defer>
</script>
```

Es recomendable restringir la clave en Google Cloud Console por:

- Dominios o direcciones IP desde las que se va a utilizar.
- API de Maps JavaScript.
- Cuotas y alertas de facturación.

No publiques una clave sin restricciones en un repositorio público.

### 3. Arrancar un servidor local

Con Python:

```bash
python3 -m http.server 8000
```

Con Node.js:

```bash
npx serve .
```

Después abre:

```text
http://localhost:8000
```

## 🔧 Cómo funciona

1. `index.html` carga la hoja de estilos, el script `script/app.js` y la API de Google Maps.
2. Al cargarse la página, `app.js` inicializa el mapa centrado en Euskadi.
3. Se crea la leyenda con las categorías disponibles y sus iconos.
4. La leyenda se añade como control personalizado en la esquina inferior derecha del mapa.
5. Cada categoría es un enlace con el formato `index.html?tipo=nombre`.
6. Al recargar la página, `getGET` lee el parámetro `tipo` de la URL.
7. `cargarDatos` recibe la categoría seleccionada.
8. En la versión actual, `cargarDatos` solo escribe la categoría en la consola; no carga datos ni crea marcadores.

## 🎛️ Categorías de la leyenda

La leyenda se define en `colocarLeyenda`:

| Categoría | Icono | Parámetro |
|---|---|---|
| Capital | `capital_big_highlight.png` | `?tipo=capital` |
| Museos | `museum_maps.png` | `?tipo=museos` |
| Aeropuerto | `airports_maps.png` | `?tipo=aeropuerto` |
| Restaurante | `dining_maps.png` | `?tipo=restaurante` |
| Top turismo | `camera_maps.png` | `?tipo=topturismo` |

Cada elemento genera un enlace con una imagen y el nombre de la categoría:

```javascript
var enlace =
    '<a href="' +
    "index.html?tipo=" +
    name +
    '"><img src="' +
    icon +
    '">' +
    name +
    "</a>";
```

## 🔗 Parámetro de URL

La categoría seleccionada se pasa mediante el parámetro `tipo`:

```text
index.html?tipo=museos
index.html?tipo=restaurante
index.html?tipo=capital
```

La función `getGET` extrae los parámetros de la URL y devuelve un objeto con sus valores. Después, `window.onload` llama a `cargarDatos` con el tipo seleccionado.

## 🗺️ Configuración del mapa

El mapa se inicializa en `script/app.js` con las siguientes coordenadas y nivel de zoom:

```javascript
const LatLong = {
    lat: 43.2603479,
    lng: -2.933411
};

this.mapa = new google.maps.Map(document.getElementById("mapa"), {
    center: LatLong,
    zoom: 9
});
```

Puedes modificar `lat`, `lng` y `zoom` para centrar la vista en otra zona o ampliar el área visible.

## 🎨 Personalización

### Añadir una nueva categoría

Añade una entrada al objeto `icons` dentro de `colocarLeyenda`:

```javascript
var icons = {
    capital: {
        name: "capital",
        icon: iconBase + "capital_big_highlight.png"
    },
    nuevaCategoria: {
        name: "nuevaCategoria",
        icon: iconBase + "icono.png"
    }
};
```

La leyenda se genera automáticamente a partir de las claves del objeto.

### Cambiar los iconos

Sustituye las URLs de `iconBase` por iconos propios, marcadores SVG o imágenes alojadas en el proyecto:

```javascript
var iconBase = "https://maps.google.com/mapfiles/kml/shapes/";
```

### Implementar la carga de datos

La función `cargarDatos` es el punto de entrada para añadir la lógica de cada categoría:

```javascript
function cargarDatos(tipo) {
    switch (tipo) {
        case "restaurante":
            // Cargar restaurantes y crear marcadores
            break;
        case "museos":
            // Cargar museos y crear marcadores
            break;
    }
}
```

Puedes utilizar `fetch` o `XMLHttpRequest` para leer un JSON y después reutilizar una función común de creación de marcadores.

### Cambiar la posición de la leyenda

La leyenda se añade en la esquina inferior derecha:

```javascript
this.mapa.controls[google.maps.ControlPosition.RIGHT_BOTTOM].push(legend);
```

Puedes cambiarla por `LEFT_BOTTOM`, `RIGHT_TOP` o `LEFT_TOP`.

## 🌐 Despliegue

Al tratarse de una web estática, puede publicarse en cualquier servicio de alojamiento de archivos estáticos:

- GitHub Pages.
- Netlify.
- Vercel.
- Cloudflare Pages.
- Un servidor web propio con Nginx o Apache.

Pasos generales para GitHub Pages:

1. Sube los cambios a la rama principal.
2. Entra en **Settings → Pages** del repositorio.
3. Selecciona la rama y la carpeta raíz.
4. Guarda la configuración y espera a que se publique el sitio.
5. Restringe la clave de Google Maps al dominio de GitHub Pages.

## ⚠️ Limitaciones y notas técnicas

- La aplicación depende completamente de Google Maps JavaScript API.
- La clave incluida en el código debe sustituirse antes de usar el proyecto.
- La versión actual no carga datos reales ni crea marcadores.
- `cargarDatos` solo muestra mensajes en la consola.
- La leyenda se genera una sola vez mediante la variable `inicio`.
- El proyecto no incluye pruebas automatizadas ni proceso de compilación.
- La aplicación está pensada como base o ejercicio, no como un mapa de datos completo.

## 🧭 Posibles mejoras

- [ ] Implementar la carga de datos para cada categoría.
- [ ] Crear marcadores con iconos según la categoría seleccionada.
- [ ] Añadir ventanas de información con datos de cada recurso.
- [ ] Mantener la categoría activa visualmente en la leyenda.
- [ ] Cargar los datos mediante `fetch`.
- [ ] Añadir gestión de errores y estados de carga.
- [ ] Mostrar el número de resultados por categoría.
- [ ] Añadir búsqueda y filtros adicionales.
- [ ] Incorporar geolocalización del usuario.
- [ ] Agrupar marcadores para mejorar el rendimiento.
- [ ] Externalizar la clave de API y la configuración.
- [ ] Añadir pruebas y validación de los datos.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para proponer una mejora:

1. Haz un fork del repositorio.
2. Crea una rama con un nombre descriptivo:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza los cambios y prueba la aplicación en local.
4. Haz commit de tus cambios:

```bash
git commit -m "Añade nueva funcionalidad"
```

5. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

6. Abre una pull request describiendo el cambio.

También puedes abrir una issue para reportar errores, sugerir mejoras o comentar cualquier aspecto del proyecto.

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0**. Consulta el fichero [LICENSE](LICENSE) para obtener el texto completo.

## 👤 Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [jsersan/mapaLegend](https://github.com/jsersan/mapaLegend)

## ⚖️ Aviso legal

Este proyecto es una herramienta independiente y no está afiliado al Gobierno Vasco ni a Google. Los datos e iconos utilizados pertenecen a sus respectivos titulares y deben verificarse siempre en las fuentes oficiales.

---

Hecho con ❤️ como base para crear mapas con leyenda en Google Maps.
