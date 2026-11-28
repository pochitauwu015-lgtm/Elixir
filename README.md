# ELIXIR — Wear your essence.

## Descripción del proyecto

ELIXIR es un concepto de tienda de ropa desarrollado como proyecto web. Busca transmitir una identidad visual minimalista, elegante y moderna, mediante una combinación de colores neutros, imágenes editoriales y una estructura visual sencilla.

El proyecto presenta una página de inicio que muestra la identidad de la marca, una selección de prendas y una sección editorial que comunica su esencia.

## Tecnologías utilizadas

- **HTML5:** para estructurar el contenido de la página.
- **CSS3:** para diseñar, organizar y adaptar la interfaz.
- **BEM:** metodología utilizada para organizar las clases CSS.
- **CSS Orquestador:** archivo central que importa y organiza las hojas de estilos.
- **Media Queries:** utilizadas para adaptar el diseño a diferentes tamaños de pantalla.

## Estructura del proyecto

```text
ELIXIR/
├── index.html
├── css/
│   ├── styles.css
│   ├── base/
│   │   └── global.css
│   └── components/
│       ├── header.css
│       ├── main.css
│       └── footer.css
├── img/
│   └── images/
│       ├── arriba.png
│       ├── essentials.jpeg
│       ├── sudadera.jpeg
│       ├── pantalon.webp
│       ├── chaqueta.jpeg
│       └── encabezado.png
├── figma/
│   ├── desktop-wireframe.svg
│   └── mobile-wireframe.svg
└── README.md
```

### Organización de archivos

- `index.html`: contiene la estructura principal de la página.
- `css/styles.css`: funciona como orquestador de estilos.
- `css/base/global.css`: contiene variables, reglas generales y estilos base.
- `css/components/header.css`: contiene los estilos del encabezado y la navegación.
- `css/components/main.css`: contiene los estilos del Hero, colección, tarjetas y sección editorial.
- `css/components/footer.css`: contiene los estilos del pie de página.
- `img/images/`: almacena las imágenes utilizadas en el proyecto.
- `figma/`: contiene los wireframes vectoriales utilizados como referencia de diseño.

## Metodología BEM

El proyecto utiliza BEM para organizar y nombrar las clases CSS.

- **Bloque:** representa un componente, por ejemplo `product-card`.
- **Elemento:** representa una parte del bloque, por ejemplo `product-card__title`.
- **Modificador:** permite diferenciar una variante de un bloque o elemento.

Esta metodología ayuda a mantener los estilos organizados, comprensibles y fáciles de mantener.

## Orquestador de estilos

El archivo `css/styles.css` centraliza la importación de las hojas de estilos.

Desde este archivo se organizan los estilos globales y los componentes del proyecto, evitando concentrar todo el CSS en un único archivo.

## Características

- Diseño minimalista y moderno.
- Encabezado con navegación.
- Sección Hero de presentación.
- Colección de prendas con tarjetas visuales.
- Sección editorial sobre la identidad de la marca.
- Enlaces de contacto mediante WhatsApp.
- Adaptación a pantallas de escritorio y dispositivos móviles.
- Organización de estilos mediante BEM y CSS Orquestador.
- Estructura desarrollada sin JavaScript.

## Diseño responsive

El proyecto utiliza Media Queries para adaptar su presentación a distintos tamaños de pantalla.

Se realizaron ajustes en la distribución, tamaños, espacios y elementos visuales para mejorar la presentación en dispositivos más pequeños.

## Diseño y wireframes

La carpeta `figma/` contiene wireframes en formato SVG que sirven como referencia visual para la organización de la interfaz.

Estos archivos pueden importarse en Figma para continuar trabajando sobre el diseño. No corresponden a un archivo nativo `.fig`.

## Ejecución del proyecto

1. Descargar o clonar el repositorio.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Abrir `index.html` en el navegador o utilizar la extensión Live Server.
4. Navegar por las secciones de la página y comprobar su presentación.

## Estado del proyecto

ELIXIR es un proyecto web de práctica y presentación académica, desarrollado con HTML5 y CSS3, con una organización modular de estilos y una propuesta visual enfocada en la identidad de marca.

---

**ELIXIR — Wear your essence.**