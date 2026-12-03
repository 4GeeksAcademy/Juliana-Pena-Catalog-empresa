# MAISON ÉLÉGANCE
**Una experiencia de moda francesa, elegante y contemporánea.**

MAISON ÉLÉGANCE es un prototipo de tienda online de moda femenina inspirado en la estética francesa. El proyecto ofrece una experiencia de navegación sencilla, elegante y adaptable a dispositivos móviles.

## Características

- Página de inicio con presentación de la marca.
- Catálogo de productos con 20 artículos.
- Página de detalle de producto.
- Carrito de compras con resumen de precios.
- Página de checkout con formulario de información y opciones visuales de pago.
- Diseño responsive para móviles, tablets y escritorio.
- Navegación compartida entre las páginas.
- Metadatos SEO y favicon de marca.
- Datos estructurados Schema.org en la página de producto.

> **Nota:** Este proyecto es un prototipo académico. El carrito, los filtros, el procesamiento de pedidos y los pagos no cuentan con funcionalidad dinámica ni procesamiento real.

## Tecnologías utilizadas

- HTML5 semántico.
- Tailwind CSS.
- CSS personalizado.
- Python y Flask para el servidor local.
- Git y GitHub para el control de versiones y colaboración.

## Estructura del proyecto

```
Juliana-Pena-Catalog-empresa/
├── assets/
│   ├── css/
│   │   ├── styles.css
│   │   ├── tailwind-input.css
│   │   └── tailwind.css
│   └── img/
│       └── favicon.svg
├── index.html
├── catalogo.html
├── producto.html
├── carrito.html
├── checkout.html
├── server.py
├── package.json
└── tailwind.config.js
```

## Cómo ejecutar el proyecto localmente

### 1. Clonar el repositorio

```
git clone https://github.com/4GeeksAcademy/Juliana-Pena-Catalog-empresa.git
cd Juliana-Pena-Catalog-empresa
```

### 2. Instalar las dependencias

```
npm install
pip3 install flask
```

### 3. Compilar Tailwind CSS

```
npx tailwindcss -i ./assets/css/tailwind-input.css -o ./assets/css/tailwind.css --minify
```

### 4. Iniciar el servidor

```
python3 server.py
```
Abre el puerto 3000 desde la sección **Ports** de GitHub Codespaces para visualizar el sitio.

## Páginas del sitio

Página | Archivo

Inicio | `index.html`

Catálogo | `catalogo.html`

Producto | `producto.html`

Carrito | `carrito.html`

Checkout | `checkout.html`

## Identidad visual

- **Negro:** `#171717`
- **Marfil:** `#F8F6F2`
- **Beige:** `#D8C9B6`
- **Marrón:** `#8A7460`
- **Tipografías:** Montserrat y Playfair Display.

## Autora
Proyecto desarrollado como parte del programa **AI Engineering / Web Development de 4Geeks Academy**.

Repositorio: [Juliana-Pena-Catalog-empresa](https://github.com/4GeeksAcademy/Juliana-Pena-Catalog-empresa)
