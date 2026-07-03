# Proyecto EcoFood
## Descripción del proyecto

**EcoFood** es una plataforma web orientada a la reducción del desperdicio de alimentos. El sitio permite visualizar comidas de restaurantes o negocios que se encuentran próximas a vencer y que son ofrecidas a precios accesibles.

La finalidad del proyecto es conectar a usuarios con negocios que desean aprovechar productos aún aptos para el consumo, evitando que sean desechados innecesariamente.

Esta primera entrega fue desarrollada únicamente con **HTML5 y CSS3**. Por ello, los formularios, pedidos, inicio de sesión y registro son visuales; todavía no almacenan información en una base de datos.

---

## Objetivo

Diseñar una interfaz web responsive y organizada que permita a los usuarios:

- Conocer el propósito de la plataforma.
- Visualizar comidas disponibles.
- Revisar ofertas especiales.
- Acceder a formularios de inicio de sesión y registro.
- Seleccionar una comida.
- Completar un formulario de pedido.
- Consultar una tabla visual de pedidos realizados.
- Conocer cómo la plataforma ayuda a reducir el desperdicio alimentario.

---

## Tecnologías utilizadas

| Tecnología | Uso dentro del proyecto |
|---|---|
| HTML5 | Estructura y contenido de las páginas web |
| CSS3 | Diseño visual, colores, tipografía y estilos |
| CSS Grid | Organización de secciones, formularios, tarjetas y estructura general |
| Flexbox | Navegación, botones, precios, acciones y footer |
| Media Queries | Adaptación a celulares, tablets y pantallas pequeñas |
| Transiciones CSS | Efectos visuales en botones, tarjetas, enlaces e inputs |

---

## Funcionalidades de la primera entrega

Actualmente el proyecto incluye las siguientes funciones visuales:

- Navegación entre todas las páginas.
- Botones de **Ingresar** y **Registrarse**.
- Menú de comidas con tarjetas de productos.
- Ofertas especiales con descuentos destacados.
- Páginas individuales de pedido para cada comida.
- Formularios visuales para login, registro y pedidos.
- Tabla de pedidos realizados con información simulada.
- Panel visual de negocio.
- Formulario visual para registrar comidas.
- Formulario visual para editar comidas.
- Footer con información de contacto, redes y explicación del propósito de la plataforma.
- Diseño responsive para dispositivos móviles.

> Nota: En esta entrega no existe conexión a base de datos, autenticación real, CRUD funcional ni actualización de stock. Estas funciones serán implementadas en una siguiente etapa con JavaScript, Node.js, Express y MySQL.

---

## Estructura del proyecto

```text
ProyectoWeb/
│
├── css/
│   ├── 01-base.css
│   ├── 02-layout.css
│   ├── 03-componentes.css
│   ├── 04-paginas.css
│   └── 05-responsive.css
│
├── img/
│   ├── imagenes de comidas
│   ├── imágenes de banners
│   ├── imágenes de ofertas
│   └── recursos visuales del proyecto
│
├── index.html
├── login.html
├── registrar.html
├── menu.html
├── ofertas.html
├── pedidos.html
├── pedido.html
│
├── pedido-pollo-brasa.html
├── pedido-ensalada-premium.html
├── pedido-pasta-alfredo.html
├── pedido-lasagna-casera.html
├── pedido-lomo-saltado.html
├── pedido-arroz-chaufa.html
├── pedido-ceviche-clasico.html
├── pedido-tacos-pollo.html
├── pedido-pizza-especial.html
│
├── panel-negocio.html
├── registrar-comida.html
├── editar-comida.html
│
└── README.md
