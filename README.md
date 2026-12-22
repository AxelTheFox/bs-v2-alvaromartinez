# Librería - Catálogo de libros
Aplicación web de catálogo de libros desarrollada con **Vue 3, Vite y Bootstrap 5**.

## Características
- Catálogo de 12 libros cargados desde un archivo JSON.
- Búsqueda por título y autor.
- Filtro por género y ordenación por precio.
- Carrito lateral con Bootstrap Offcanvas.
- Añadir, eliminar y modificar cantidades de libros.
- Cálculo automático del total.
- Guardado del carrito mediante `localStorage`.
- Paginación del catálogo.
- Diseño responsive para móviles, tablets y ordenadores.

## Tecnologías
- Vue 3
- Vite
- Bootstrap 5
- JavaScript
- CSS3

## Instalación y ejecución
Clonar el repositorio:
```bash
git clone https://github.com/AxelTheFox/bs-v2-alvaromartinez.git
cd bs-v2-alvaromartinez
```

Instalar dependencias:
```bash
npm install
```

Iniciar el proyecto:
```bash
npm run dev
```

## Estructura de componentes
- **App.vue:** gestiona el catálogo, los filtros y el carrito.
- **Buscador.vue:** búsqueda y filtros de libros.
- **ListaLibros.vue:** muestra el listado de libros.
- **TarjetaLibro.vue:** muestra la información de cada libro.
- **Carrito.vue:** gestiona el carrito lateral.
