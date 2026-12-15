# expresAPI

API REST con Node.js y Express 5 que armé para practicar arquitectura en capas, validación y autenticación con JWT. Es un proyecto de aprendizaje: los datos viven en archivos JSON, sin base de datos.

## Stack

- Node.js 18+ (ES modules) y Express 5
- Zod para validar el body de las requests
- bcryptjs para hashear contraseñas y jsonwebtoken para el login
- ESLint + Prettier

## Estructura

```text
routes/        define las rutas y qué middlewares usa cada una
controllers/   recibe la request, valida y responde
models/        lógica de datos (lee/escribe los JSON)
schemas/       esquemas de Zod (película, usuario, reglas de contraseña)
middlewares/   CORS y verificación del token (verifyToken)
API/           archivos .http para probar los endpoints
```

## Cómo correrlo

```bash
npm install
cp .env.example .env   # y cambiá JWT_SECRET
npm run dev            # http://localhost:1234
```

## Endpoints

| Método   | Ruta           | Auth | Descripción                                   |
| :------- | :------------- | :--- | :-------------------------------------------- |
| `POST`   | `/auth/login`  | No   | Devuelve un JWT a partir de email y password  |
| `GET`    | `/movies`      | No   | Lista películas. Filtro opcional `?genre=`    |
| `GET`    | `/movies/:id`  | No   | Detalle de una película                       |
| `POST`   | `/movies`      | Sí   | Crea una película                             |
| `PATCH`  | `/movies/:id`  | Sí   | Actualiza parcialmente una película           |
| `DELETE` | `/movies/:id`  | Sí   | Elimina una película                          |
| `GET`    | `/users`       | Sí   | Lista usuarios                                |
| `GET`    | `/users/:id`   | Sí   | Detalle de un usuario                         |
| `POST`   | `/users`       | No   | Crea un usuario (la contraseña se hashea)     |
| `PATCH`  | `/users/:id`   | Sí   | Actualiza parcialmente un usuario             |
| `DELETE` | `/users/:id`   | Sí   | Elimina un usuario                            |

Las rutas protegidas esperan el header `Authorization: Bearer <token>`.

En la carpeta [`API/`](./API) hay ejemplos listos para ejecutar con la extensión REST Client de VS Code.

## Pendiente

- Tests automatizados
- Base de datos real en lugar de archivos JSON
- Endpoint de registro (`/auth/register`, hoy comentado)

## Autor

Luciano Ariel Gomez · [@LuchoGomez3](https://github.com/LuchoGomez3)
