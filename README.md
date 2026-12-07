# Studio 21 · Frontend (Storefront)

Proyecto de la materia de **Aplicaciones Web**.

Tienda en línea de Studio 21, donde los clientes exploran el catálogo, compran piezas únicas de merch y siguen sus pedidos. Está hecha con **HTML, CSS y JavaScript vanilla** y consume la API REST del backend únicamente mediante **Fetch API**.

> El backend (API REST y panel de administración) está en otro repositorio: **[Studio21](https://github.com/josmaraquintana/Studio21)**. Este frontend necesita que esté corriendo.

## Tecnologías utilizadas

- HTML5 y CSS3 (diseño responsivo con media queries)
- JavaScript vanilla con módulos ES (`import` / `export`)
- Fetch API con funciones asíncronas (`async` / `await`)
- DOM: generación de contenido, delegación de eventos y formularios
- BOM: `localStorage` para la sesión, `location`, `history` y `URLSearchParams`
- Autenticación con JWT enviado en el header `Authorization: Bearer`

## Requisitos previos

- El **backend corriendo** en `http://localhost:8080` (ver su README).
- Un navegador moderno (Chrome, Edge o Firefox).
- Un servidor local para archivos estáticos. Cualquiera de estos:
  - **Visual Studio Code** con la extensión **Live Server**, o
  - **Python 3**.

> Las páginas no se pueden abrir con doble clic: los módulos de JavaScript solo funcionan servidos por HTTP.

## Configuración del entorno

- La dirección del backend está en `js/services/api.js`, en la constante `BASE_API` (`http://localhost:8080/api/`). Si el backend corre en otra dirección, cámbiala ahí y conserva el `/api/` final.
- El backend solo acepta peticiones desde `http://localhost:5500` y `http://127.0.0.1:5500` (CORS). Si sirves el frontend en otro puerto, configura `STUDIO21_FRONTEND_ORIGINS` en el backend.

## Ejecución

1. Arranca el backend y confirma que `http://localhost:8080/api/productos` responde.
2. Sirve **la raíz de este repositorio** en el puerto **5500**:
   - **VS Code:** abre la carpeta del repositorio, da clic derecho en `catalogo.html` y elige **Open with Live Server**.
   - **Python:** desde la carpeta del repositorio ejecuta
     ```bash
     python -m http.server 5500 --bind 127.0.0.1
     ```
3. Abre `http://127.0.0.1:5500/catalogo.html` (o `login.html` para iniciar sesión).

Usa siempre el mismo origen (`localhost` o `127.0.0.1`) durante la sesión: la sesión se guarda en `localStorage` y cada origen tiene el suyo.

## Credenciales de prueba

| Rol | Correo | Contraseña |
|---|---|---|
| Cliente | `cliente@example.com` | `cliente123` |

Requiere cargar `datos-mock.sql` en el backend. También puedes crear una cuenta nueva desde `registro.html`.

## Páginas

| Página | Qué hace | API que consume |
|---|---|---|
| `catalogo.html` | Lista de piezas con búsqueda, filtros (categoría, artista, condición, talla y rango de precio) y orden; los filtros se guardan en la URL | `GET /productos`, `/categorias`, `/artistas` |
| `producto.html` | Detalle con galería de fotos y botón «Agregar al carrito» | `GET /productos/{id}`, `POST /carrito/items` |
| `registro.html` | Crear cuenta | `POST /auth/registro` |
| `login.html` | Iniciar sesión | `POST /auth/login` |
| `cuenta.html` | Editar datos y cambiar contraseña | `GET` y `PUT /cuenta`, `PUT /cuenta/contrasenia` |
| `direcciones.html` | Agregar, editar y quitar direcciones | `GET`, `POST`, `PUT`, `DELETE /direcciones` |
| `carrito.html` | Piezas del carrito, total y quitar piezas | `GET /carrito`, `DELETE /carrito/items/{productoId}` |
| `checkout.html` | Elegir dirección y método de pago, y confirmar el pedido | `GET /carrito`, `GET /direcciones`, `POST /pedidos` |
| `pedidos.html` | Historial de pedidos con filtro por estado | `GET /pedidos` |
| `pedido.html` | Estado del pedido (línea de tiempo), piezas, dirección, envío y cancelación | `GET /pedidos/{id}`, `PATCH /pedidos/{id}/cancelacion` |

## Flujo de compra

1. Explorar el catálogo y abrir una pieza.
2. Iniciar sesión y agregarla al carrito. **Agregar no aparta la pieza.**
3. Ir al checkout, elegir dirección y método de pago, y confirmar. La pieza queda **apartada** y el pedido **pendiente de pago**.
4. Seguir el pedido en «Mis pedidos». El pago, el envío y la entrega los registra el administrador desde el panel del backend.

## Experiencia de usuario

- Diseño responsivo para celular, tableta y computadora.
- Botones bloqueados mientras se espera la respuesta de la API, para evitar envíos dobles.
- Confirmación antes de acciones importantes (quitar del carrito, confirmar pedido, quitar dirección).
- Mensajes de error claros, tomados de la API.
- Validación de formularios en el navegador con las mismas reglas que el backend.
- Si el token vence, la sesión se cierra y se redirige al login.
- Textos de la base de datos escapados antes de insertarlos en la página, para evitar XSS.

## Estructura del proyecto

```text
Studio21-frontend/
├── *.html               Una página por pantalla
├── css/
│   └── styles.css       Estilos de toda la tienda
├── img/                 Logotipos
└── js/
    ├── services/
    │   ├── api.js       Única función para llamar a la API (agrega el token y maneja errores)
    │   └── storage.js   Sesión en localStorage
    ├── core/
    │   ├── auth-state.js  Inicio y cierre de sesión, cabecera con el nombre del usuario
    │   └── formulario.js  Envío de formularios con bloqueo del botón y mensajes
    ├── templates/
    │   ├── piezas.js    HTML de las piezas del carrito y formato de precios
    │   └── pedidos.js   Nombres de estados y métodos de pago, formato de fechas
    └── pages/           Un archivo por página (catalogo.js, carrito.js, checkout.js, ...)
```