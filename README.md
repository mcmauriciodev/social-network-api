# Social Network API

API REST desarrollada con Node.js, Express y MongoDB para una aplicación de red social.

Incluye autenticación con JSON Web Tokens, gestión de usuarios y perfiles, sistema de seguidores, publicaciones con imágenes, mensajes privados y likes.

## Tecnologías

- Node.js y Express
- MongoDB y Mongoose
- JWT para autenticación
- Bcrypt para el cifrado de contraseñas
- `connect-multiparty` para la carga de imágenes
- Body Parser para procesar JSON y formularios
- CORS habilitado

## Requisitos

- Node.js
- npm
- Una instancia de MongoDB

El proyecto fue creado con Node.js 9.4.0, aunque también puede probarse con versiones compatibles modernas.

## Instalación

1. Clona el repositorio:

```bash
git clone https://github.com/mcmauriciodev/social-network-api.git
cd social-network-api
```

2. Instala las dependencias:

```bash
npm install
```

3. Configura la conexión a MongoDB en `index.js` y, opcionalmente, el puerto mediante la variable de entorno `PORT`.

4. Inicia el servidor:

```bash
npm start
```

Por defecto, la API se ejecuta en `http://localhost:3800`.

## Estructura principal

- `controllers/`: lógica de los usuarios, seguidores, publicaciones, mensajes y likes.
- `routes/`: definición de los endpoints HTTP.
- `models/`: esquemas de Mongoose.
- `middlewares/`: autenticación y validación de solicitudes.
- `services/`: utilidades de autenticación y tokens.
- `uploads/`: archivos e imágenes enviados a la API.

## Endpoints

Todas las rutas están disponibles bajo el prefijo `/api`.

| Recurso | Ejemplos de endpoints |
| --- | --- |
| Usuarios | `/register`, `/login`, `/user/:id`, `/users/:page?`, `/update-user/:id` |
| Seguidores | `/follow`, `/unfollow/:id`, `/following/:id?/:page?`, `/followed/:id?/:page?` |
| Publicaciones | `/publication`, `/publications2/:page?`, `/publications-user/:user/:page?` |
| Mensajes | `/message`, `/my-messages/:page?`, `/messages/:page?` |
| Likes | `/like`, `/unlike/:liked` |

La mayoría de las operaciones requieren un token JWT enviado mediante el encabezado `Authorization`.
