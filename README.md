Proyecto Final React – CoderHouse
Venta de Vehículos – Tienda Online

Este proyecto es la entrega final del curso de React JS (CoderHouse), desarrollado por Lucas Mauro.
La aplicación es una tienda online de vehículos, con navegación por categorías, detalle de productos, carrito de compras persistente y deploy productivo en Vercel.

Demo Online

Sitio publicado:
https://entrega-final-react-eight.vercel.app

Repositorio GitHub:
https://github.com/EleMauro/entrega-final-react

Características principales

Listado de vehículos con imágenes reales.

Filtro por categorías (Autos, Pickups, Usados, 0km).

Página de detalle individual de cada producto.

Carrito de compras funcional.

Persistencia de datos mediante localStorage.

Navegación mediante React Router DOM.

Componentes reutilizables.

Deploy productivo en Vercel.

Tecnologías utilizadas

React

Vite

React Router DOM

JavaScript ES6+

CSS

localStorage

Vercel

Git / GitHub

/src
  /assets
  /components
  /context
  /pages
  App.jsx
  main.jsx

/public
  imágenes y archivos estáticos

vite.config.js
package.json
README.md

1. Clonar el repositorio
git clone https://github.com/EleMauro/entrega-final-react.git

2. Instalar dependencias
npm install

3. Ejecutar el entorno de desarrollo
npm run dev

4. Build para producción
npm run build

Los archivos finales se generan en:

/dist

Funcionalidades del carrito

Agregar productos desde la card o desde la página de detalle.

Eliminar productos individualmente.

Vaciar carrito.

Sumar cantidades repetidas.

Cálculo automático del total general.

Persistencia completa en localStorage.

Rutas principales
/                  → Home
/category/:categoryId   → Página filtrada por categoría
/item/:id               → Detalle de vehículo
/cart                   → Carrito de compras


Autor

Lucas Mauro
Proyecto desarrollado como entrega final del curso React JS – CoderHouse.

Licencia

Uso educativo.