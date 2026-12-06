# API Tienda de Regalos

CRUD de productos con Express y postgres, detrás de nginx como proxy inverso.

## Arquitectura

```
cliente -> nginx (:8080) -> backend (:8080 interno) -> postgres (:5432)
```

Requiere Docker. nginx corre como contenedor con la configuración de `nginx/nginx.conf`. El backend no se publica al host y solo es accesible a través de nginx.

## Levantar

```bash
docker compose up --build -d
```

Para apagar:

```bash
docker compose down
```

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/productos` | Lista todos los productos |
| GET | `/productos/:id` | Obtiene un producto |
| POST | `/productos` | Crea un producto |
| PUT | `/productos/:id` | Actualiza un producto |
| DELETE | `/productos/:id` | Elimina un producto |

## Ejemplos

Listar:

```bash
curl localhost:8080/productos
```

Obtener uno:

```bash
curl localhost:8080/productos/1
```

Crear:

```bash
curl -X POST localhost:8080/productos \
  -H 'Content-Type: application/json' \
  -d '{"nombre":"Llavero","descripcion":"Llavero de madera","precio":12000,"stock":30}'
```

Actualizar:

```bash
curl -X PUT localhost:8080/productos/1 \
  -H 'Content-Type: application/json' \
  -d '{"nombre":"Taza grande","descripcion":"Taza de 500ml","precio":30000,"stock":10}'
```

Eliminar:

```bash
curl -X DELETE localhost:8080/productos/1
```

## Jenkins

El pipeline está definido en `Jenkinsfile` y ejecuta: checkout, validación del compose, build de la imagen, verificación de sintaxis, despliegue con `docker compose` y smoke test contra nginx. Revisa cambios en `main` cada 5 minutos.

Levantar Jenkins:

```bash
cd jenkins
docker compose up --build -d
```

Queda disponible en `http://localhost:8081` (usuario `admin`, contraseña `admin`). El job `backend` se crea automáticamente.

Variables opcionales:

| Variable | Valor por defecto |
|---|---|
| `JENKINS_ADMIN_ID` | `admin` |
| `JENKINS_ADMIN_PASSWORD` | `admin` |
| `REPO_URL` | `https://github.com/Esteban528/TareaIntegracionContinua.git` |

## Travis CI

El pipeline está definido en `.travis.yml` y ejecuta los mismos pasos que Jenkins: validación del compose, build, verificación de sintaxis, despliegue y smoke test contra nginx.
