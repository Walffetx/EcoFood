# EcoFood — CSS optimizado

Esta versión conserva el diseño y las páginas del proyecto original, pero elimina la duplicación de estilos.

## CSS usado

- `01-base.css`: variables, reset y estilos globales.
- `02-layout.css`: header, navegación, estructura principal y footer.
- `03-componentes.css`: botones, tablas, tarjetas y formularios reutilizables.
- `04-paginas.css`: reglas exclusivas de inicio, autenticación y formulario de pedido.
- `05-responsive.css`: Media Queries para tablet y celular.

Antes existían 7 archivos CSS con muchas reglas repetidas para header, navegación, footer y estilos responsive. Ahora hay 5 archivos por responsabilidad, enlazados desde cada HTML. Esto evita modificar lo mismo en varias páginas.

## Nota

El proyecto sigue siendo una maqueta HTML y CSS. Los formularios y botones muestran la navegación visual, sin lógica JavaScript ni base de datos.
