# Guía de Docker en Windows (CMD)

Estructurada por conceptos, de básico a avanzado. Cada concepto se explica por separado y en profundidad (qué es, cómo se crea, cómo se usa, cómo se gestiona), y al final se ve cómo se combinan todos.

* **Entorno:** Docker Desktop / CMD de Windows
* **Nivel:** Básico → Intermedio (con ejemplos prácticos)

---

## Introducción

La idea es que cada concepto se explique **por separado y en profundidad** (qué es, cómo se crea, cómo se usa, cómo se gestiona), y **al final** ver cómo se combinan todos. Así el aprendizaje es acumulativo: no usas volúmenes hasta entender imágenes y contenedores, no usas Compose hasta entender redes y volúmenes.

La guía sigue este orden:

1. **Imágenes** (la base de todo)
2. **Contenedores** (ejecutar imágenes)
3. **Volúmenes** (persistir datos)
4. **Redes** (comunicar contenedores)
5. **Dockerfile** (crear tus propias imágenes)
6. **Docker Compose** (orquestar todo junto)
7. **Combinación final** (proyecto integrador)

---

## Concepto 1: Imágenes

### 1.1 ¿Qué es una imagen?

Una imagen es una **plantilla de solo lectura** que contiene un sistema de archivos completo: sistema operativo base, dependencias, código y configuración. No se ejecuta por sí sola; es el "molde" a partir del cual se crean contenedores.

Piensa en una imagen como una **clase** en programación, y en un contenedor como una **instancia** de esa clase.

Una imagen se compone de **capas**. Cada instrucción de un Dockerfile genera una capa. Docker reutiliza capas idénticas entre imágenes, por eso las imágenes comparten espacio en disco.

### 1.2 ¿De dónde salen las imágenes?

Hay tres fuentes:

* **Docker Hub** (registro público oficial): `nginx`, `postgres`, `node`, `alpine`...
* **Registros privados** (Docker Hub privado, GitHub Container Registry, Azure ACR, AWS ECR...).
* **Construidas por ti** a partir de un Dockerfile (lo verás en el Concepto 5).

### 1.3 Cómo obtener una imagen

```cmd
docker pull nginx
docker pull nginx:alpine
docker pull postgres:16
```

* `docker pull nginx` descarga la etiqueta `latest` (la más reciente, no siempre la más estable).
* `docker pull nginx:alpine` descarga una variante basada en Alpine Linux, mucho más pequeña.
* `docker pull postgres:16` fija una versión concreta. **Buena práctica:** fija siempre versiones explícitas en proyectos reales para evitar sorpresas.

### 1.4 Cómo listar y examinar imágenes

```cmd
docker images
docker image inspect nginx:alpine
docker history nginx:alpine
```

* `docker images` muestra las imágenes locales con su etiqueta, ID, tamaño y fecha.
* `docker image inspect` devuelve un JSON con toda la configuración: variables de entorno, comando por defecto, puertos expuestos, capas...
* `docker history` muestra las capas que componen la imagen y qué instrucción las generó.

### 1.5 Cómo gestionar imágenes

**Etiquetar** (asignar un nombre/versión distinto a una imagen existente):

```cmd
docker tag nginx:alpine mi-nginx:1.0
```

Esto no duplica la imagen en disco; solo crea otra referencia a la misma.

**Eliminar** una imagen:

```cmd
docker rmi mi-nginx:1.0
```

Si la imagen está siendo usada por un contenedor (aunque esté detenido), `rmi` falla. Debes eliminar primero el contenedor.

**Buscar** imágenes en Docker Hub desde CMD:

```cmd
docker search postgres
```

**Limpiar imágenes huérfanas** (dangling: sin etiqueta, restos de builds):

```cmd
docker image prune
docker image prune -a
```

* `prune`: borra solo las imágenes dangling.
* `-a`: borra **todas** las imágenes no usadas por ningún contenedor. **Cuidado**: puede borrar cosas que querías conservar.

### 1.6 Resumen del concepto Imagen

| Acción | Comando |
| :--- | :--- |
| Descargar | `docker pull nombre:tag` |
| Listar | `docker images` |
| Inspeccionar | `docker image inspect nombre:tag` |
| Ver capas | `docker history nombre:tag` |
| Etiquetar | `docker tag origen destino:tag` |
| Eliminar | `docker rmi nombre:tag` |
| Limpiar huérfanas | `docker image prune -a` |

---

## Concepto 2: Contenedores

### 2.1 ¿Qué es un contenedor?

Un contenedor es una **instancia en ejecución** de una imagen. Es un proceso aislado en el sistema (no una máquina virtual completa), con su propio sistema de archivos efímero, su propia red y sus propios procesos.

**Efímero** significa que si eliminas el contenedor, cualquier cambio en su sistema de archivos se pierde. Para persistir datos necesitarás volúmenes (Concepto 3).

### 2.2 Cómo crear y ejecutar un contenedor

El comando central es `docker run`. Hace tres cosas: descarga la imagen si no existe, crea el contenedor y lo arranca.

**Ejemplo mínimo** (se ejecuta, imprime y termina):

```cmd
docker run alpine echo "Hola"
```

**Ejemplo de servidor web en segundo plano:**

```cmd
docker run -d --name mi-nginx -p 8080:80 nginx:alpine
```

Desglose de cada opción:

* `-d` (detach): ejecuta en segundo plano y te devuelve el prompt de CMD.
* `--name mi-nginx`: nombre legible. Sin esto Docker genera uno aleatorio.
* `-p 8080:80`: mapea el puerto **8080 del host Windows** al **80 del contenedor**. Sin `-p`, el servicio no es accesible desde fuera del contenedor.
* `nginx:alpine`: imagen de la que se crea el contenedor.

### 2.3 Cómo listar contenedores

```cmd
docker ps
docker ps -a
```

* `docker ps`: solo los que están **corriendo**.
* `docker ps -a`: **todos**, incluidos los detenidos. Ahí verás el estado (`Up`, `Exited`).

### 2.4 Ciclo de vida del contenedor

Un contenedor puede estar en estos estados: **created → running → paused → stopped → removed**.

```cmd
docker stop mi-nginx
docker start mi-nginx
docker restart mi-nginx
docker pause mi-nginx
docker unpause mi-nginx
docker rm mi-nginx
```

* `stop`: envía SIGTERM y espera; si no termina, SIGKILL tras 10 segundos.
* `start`: arranca un contenedor detenido.
* `restart`: reinicia.
* `pause` / `unpause`: congela los procesos (útil para debug).
* `rm`: elimina el contenedor. Si está corriendo, falla; usa `-f` para forzar.

### 2.5 Interactuar con un contenedor en ejecución

**Ver logs:**

```cmd
docker logs mi-nginx
docker logs mi-nginx --tail 50
docker logs mi-nginx -f
```

* `--tail 50`: últimas 50 líneas.
* `-f`: sigue en tiempo real (como `tail -f`). Sal con `Ctrl+C`.

**Ejecutar comandos dentro** (abrir una shell):

```cmd
docker exec -it mi-nginx sh
```

* `exec`: ejecuta un comando en un contenedor ya corriendo.
* `-it`: interactivo + terminal. Sin esto no tendrías prompt.
* `sh`: la shell disponible en Alpine. En imágenes basadas en Debian/Ubuntu puedes usar `bash`. Sal con `exit`.

**Comando suelto sin abrir shell:**

```cmd
docker exec mi-nginx ls /usr/share/nginx/html
```

### 2.6 Inspeccionar un contenedor

```cmd
docker inspect mi-nginx
docker stats
docker top mi-nginx
docker port mi-nginx
```

* `inspect`: JSON con IP, mounts, variables de entorno, comando, etc.
* `stats`: CPU/memoria/red de todos los contenedores en tiempo real. Sal con `Ctrl+C`.
* `top`: procesos del contenedor vistos desde el host.
* `port`: mapeos de puertos activos.

### 2.7 Copiar archivos entre host y contenedor

```cmd
docker cp C:\archivo.txt mi-nginx:/tmp/archivo.txt
docker cp mi-nginx:/etc/nginx/nginx.conf C:\nginx.conf
```

Útil para inspeccionar configuración o pasar archivos sin reconstruir la imagen.

### 2.8 Cómo eliminar contenedores

```cmd
docker rm mi-nginx
docker rm -f mi-nginx
docker container prune
```

* `rm`: elimina uno detenido.
* `-f`: fuerza aunque esté corriendo.
* `container prune`: elimina **todos** los detenidos de golpe.

### 2.9 Resumen del concepto Contenedor

| Acción | Comando |
| :--- | :--- |
| Crear y ejecutar | `docker run [opciones] imagen [cmd]` |
| Listar corriendo | `docker ps` |
| Listar todos | `docker ps -a` |
| Detener / arrancar | `docker stop / start nombre` |
| Reiniciar | `docker restart nombre` |
| Ver logs | `docker logs [-f] [--tail N] nombre` |
| Shell dentro | `docker exec -it nombre sh` |
| Inspeccionar | `docker inspect nombre` |
| Copiar archivos | `docker cp origen destino` |
| Eliminar | `docker rm [-f] nombre` |
| Limpiar detenidos | `docker container prune` |

---

## Concepto 3: Volúmenes

### 3.1 ¿Por qué existen?

Los contenedores son **efímeros**. Si corres una base de datos y eliminas el contenedor, los datos desaparecen. Los volúmenes resuelven esto: almacenamiento **gestionado por Docker**, fuera del ciclo de vida del contenedor.

Hay dos mecanismos de persistencia:

* **Volumen** (`-v nombre:/ruta`): Docker gestiona dónde se guarda (en Windows, dentro del disco virtual de Docker Desktop). Recomendado para producción y bases de datos.
* **Bind mount** (`-v C:\ruta:/ruta`): montas una carpeta concreta del host. Recomendado para desarrollo, porque editas en Windows y ves los cambios al instante en el contenedor.

### 3.2 Cómo crear un volumen

```cmd
docker volume create datos-postgres
docker volume ls
```

`docker volume create` crea un volumen vacío. No necesitas crearlo antes de usarlo: si en `docker run` referencias un volumen inexistente, Docker lo crea automáticamente.

### 3.3 Cómo usar un volumen en un contenedor

```cmd
docker run -d --name db -e POSTGRES_PASSWORD=secreto -v datos-postgres:/var/lib/postgresql/data postgres:16
```

* `-v datos-postgres:/var/lib/postgresql/data`: monta el volumen `datos-postgres` en la ruta donde PostgreSQL guarda sus datos.
* `-e POSTGRES_PASSWORD=secreto`: variable de entorno requerida por la imagen de Postgres.

Si ahora haces `docker rm -f db` y vuelves a crear el contenedor con el mismo `-v`, **los datos siguen ahí**.

### 3.4 Cómo usar un bind mount

```cmd
docker run -d --name web-dev -p 8082:80 -v C:\mi-proyecto\html:/usr/share/nginx/html nginx:alpine
```

Cualquier cambio en `C:\mi-proyecto\html` se refleja inmediatamente dentro del contenedor. Ideal para desarrollo.

> **Nota para Windows:** usa rutas absolutas con `C:\...` o `//c/...`. Evita rutas relativas con `-v ./carpeta:...` desde CMD, porque a veces no se resuelven como esperas. Si necesitas rutas relativas, usa `docker compose` (que sí las resuelve bien) o `%cd%`:
>
> ```cmd
> docker run -d -v %cd%\html:/usr/share/nginx/html nginx:alpine
> ```

### 3.5 Cómo inspeccionar y gestionar volúmenes

```cmd
docker volume ls
docker volume inspect datos-postgres
docker volume rm datos-postgres
docker volume prune
```

* `inspect`: muestra la ruta real en el host donde Docker guarda el volumen (`Mountpoint`).
* `rm`: elimina uno. Falla si está en uso por un contenedor.
* `prune`: elimina **todos** los volúmenes no usados. **Peligro**: si tienes datos importantes en un volumen sin contenedor activo, se borran.

### 3.6 Volúmenes anónimos

Si usas `-v /ruta` (sin nombre a la izquierda), Docker crea un volumen anónimo con nombre aleatorio. Se elimina con `docker rm -v` o con `docker volume prune`. **Evítalos** en proyectos: no los puedes referenciar de forma legible.

### 3.7 Resumen del concepto Volumen

| Acción | Comando |
| :--- | :--- |
| Crear | `docker volume create nombre` |
| Listar | `docker volume ls` |
| Inspeccionar | `docker volume inspect nombre` |
| Usar en contenedor | `docker run -v nombre:/ruta ...` |
| Bind mount | `docker run -v C:\ruta:/ruta ...` |
| Eliminar | `docker volume rm nombre` |
| Limpiar no usados | `docker volume prune` |

---

## Concepto 4: Redes

### 4.1 ¿Por qué existen?

Por defecto, un contenedor vive aislado en su propia red virtual (`bridge` por defecto). Puede salir a Internet, pero otros contenedores **no pueden resolverlo por nombre**. Si tienes una app y una base de datos en contenedores separados, necesitas una **red definida por el usuario** para que se resuelvan por nombre (`db`, `api`...).

Tipos de red en Docker:

* **bridge** (por defecto): aislada, con NAT a Internet. Sin resolución DNS por nombre entre contenedores.
* **user-defined bridge**: igual, pero **con DNS automático** por nombre de contenedor. Es la que usarás en el 90% de los casos.
* **host**: el contenedor comparte la red del host. En Windows Desktop no está totalmente soportado.
* **none**: sin red. Aislamiento total.

### 4.2 Cómo crear una red

```cmd
docker network create mi-red
docker network ls
```

### 4.3 Cómo conectar contenedores a una red

Dos formas. **Al crear el contenedor:**

```cmd
docker run -d --name db --network mi-red -e POSTGRES_PASSWORD=secreto postgres:16
docker run -d --name api --network mi-red -p 3000:3000 mi-node-app
```

**Conectando uno ya existente:**

```cmd
docker network connect mi-red api
docker network disconnect mi-red api
```

### 4.4 Cómo se comunican los contenedores

Dentro de `api`, puedes conectarte a la base de datos usando `db` como **hostname**. Docker resuelve ese nombre a la IP interna del contenedor `db` dentro de la red `mi-red`. No necesitas saber IPs.

Si estás dentro de un contenedor, puedes comprobar la resolución con:

```cmd
docker exec -it api ping db
```

*(En imágenes `alpine` con `ping` instalado; si no, usa `getent hosts db` o `nslookup db`.)*

### 4.5 Cómo inspeccionar y gestionar redes

```cmd
docker network inspect mi-red
docker network rm mi-red
docker network prune
```

* `inspect`: muestra los contenedores conectados y sus IPs internas.
* `rm`: elimina una red sin contenedores conectados.
* `prune`: elimina todas las redes no usadas (excepto las del sistema: bridge, host, none).

### 4.6 Resumen del concepto Red

| Acción | Comando |
| :--- | :--- |
| Crear | `docker network create nombre` |
| Listar | `docker network ls` |
| Conectar al crear | `docker run --network nombre ...` |
| Conectar después | `docker network connect nombre contenedor` |
| Desconectar | `docker network disconnect nombre contenedor` |
| Inspeccionar | `docker network inspect nombre` |
| Eliminar | `docker network rm nombre` |
| Limpiar | `docker network prune` |

---

## Concepto 5: Dockerfile (crear tus propias imágenes)

### 5.1 ¿Qué es un Dockerfile?

Un archivo de texto (normalmente llamado `Dockerfile`, sin extensión) con instrucciones para construir una imagen. Cada instrucción crea una **capa**. Docker reutiliza capas idénticas entre builds, por eso el orden importa.

### 5.2 Estructura y ciclo de trabajo

1. Escribes `Dockerfile` y (opcionalmente) `.dockerignore`.
2. Ejecutas `docker build -t nombre:tag .` desde la carpeta del Dockerfile.
3. Docker produce una imagen local.
4. La ejecutas con `docker run`.

### 5.3 Instrucciones esenciales

| Instrucción | Cuándo se ejecuta | Propósito |
| :--- | :--- | :--- |
| `FROM` | Build | Imagen base obligatoria. Debe ser la primera instrucción. |
| `WORKDIR` | Build | Define el directorio de trabajo para las siguientes instrucciones. |
| `COPY` | Build | Copia archivos del host a la imagen. |
| `ADD` | Build | Como `COPY`, pero además descomprime `.tar` y descarga URLs. **Prefiere `COPY`.** |
| `RUN` | Build | Ejecuta un comando dentro de la imagen (instalar paquetes, compilar). |
| `ENV` | Build | Variable de entorno persistente en la imagen. |
| `ARG` | Build | Variable de build (solo durante la construcción). |
| `EXPOSE` | Build | Documenta el puerto. **No abre el puerto por sí sola**; solo informa. |
| `USER` | Build | Usuario con el que se ejecutarán `CMD`/`ENTRYPOINT` y `RUN` posteriores. |
| `CMD` | Run | Comando por defecto al arrancar el contenedor. Sobrescribible por `docker run ... comando`. |
| `ENTRYPOINT` | Run | Comando fijo del contenedor. Los argumentos de `docker run` se añaden como argumentos. |
| `HEALTHCHECK` | Run | Comando que comprueba si el contenedor está sano. |

**`CMD` vs `ENTRYPOINT`:**

* `CMD ["node","index.js"]` → si ejecutas `docker run imagen sh`, se sustituye por `sh`.
* `ENTRYPOINT ["node","index.js"]` → `docker run imagen sh` se convierte en `node index.js sh` (se **añade**, no se sustituye).
* Patrón común: `ENTRYPOINT ["node"]` + `CMD ["index.js"]` → por defecto ejecuta `node index.js`, pero puedes hacer `docker run imagen otro.js`.

### 5.4 Ejemplo 1 — Nginx sirviendo un HTML estático

`Dockerfile`:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

`index.html`:

```html
<!DOCTYPE html>
<html>
<body><h1>Hola desde mi imagen</h1></body>
</html>
```

Build y ejecución:

```cmd
docker build -t mi-web:v1 .
docker run -d --name web -p 8080:80 mi-web:v1
```

Abre `http://localhost:8080`.

### 5.5 Ejemplo 2 — App Node.js (con cacheo de dependencias)

`Dockerfile`:

```dockerfile
FROM node:20-alpine

WORKDIR /app

# Copia primero las dependencias → capa cacheada si no cambian
COPY package*.json ./
RUN npm install

# Luego el resto del código
COPY . .

ENV NODE_ENV=production

EXPOSE 3000
CMD ["node", "index.js"]
```

`package.json`:

```json
{
  "name": "miapp",
  "version": "1.0.0",
  "main": "index.js",
  "dependencies": { "express": "^4.19.0" }
}
```

`index.js`:

```javascript
const express = require('express');
const app = express();
app.get('/', (req, res) => res.send('Hola desde Node en Docker'));
app.listen(3000, () => console.log('Escuchando en 3000'));
```

Build y run:

```cmd
docker build -t mi-node-app:v1 .
docker run -d --name api -p 3000:3000 mi-node-app:v1
```

### 5.6 El archivo `.dockerignore`

Evita copiar archivos innecesarios al contexto de build (más rápido y más seguro):

```text
node_modules
.git
*.log
Dockerfile
.dockerignore
```

Se coloca junto al `Dockerfile`, en la raíz del contexto.

### 5.7 Reconstruir y etiquetar versiones

```cmd
docker build -t mi-node-app:v2 .
docker build --no-cache -t mi-node-app:v2 .
docker tag mi-node-app:v2 mi-node-app:latest
```

* `--no-cache`: ignora la caché de capas y reconstruye desde cero. Útil si sospechas que una capa está corrupta o que la caché te engaña.
* `tag`: agrega una etiqueta adicional a una imagen existente.

### 5.8 Buenas prácticas rápidas

* Usa imágenes base pequeñas (`alpine`, `slim`).
* Fija versiones: `node:20.11-alpine`, no `node:latest`.
* Ordena las instrucciones de **menos cambiante a más cambiante** (dependencias → código).
* Un contenedor = un proceso principal. No metas Node + Nginx en la misma imagen; usa dos servicios (Compose lo resuelve).
* Combina `RUN` con `&&` para reducir capas: `RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*`.
* No ejecutes como root: crea un usuario con `USER appuser` si es viable.
* `EXPOSE` es documentación; el mapeo real se hace con `-p` al ejecutar.

### 5.9 Resumen del concepto Dockerfile

| Acción | Comando |
| :--- | :--- |
| Construir | `docker build -t nombre:tag .` |
| Construir sin caché | `docker build --no-cache -t nombre:tag .` |
| Etiquetar | `docker tag origen destino:tag` |

---

## Concepto 6: Docker Compose

### 6.1 ¿Qué es y por qué existe?

Hasta aquí, para levantar app + base de datos has tenido que escribir varios `docker run` con `--network`, `-v`, `-e`, `-p`... y recordarlos en orden. **Docker Compose** define todos los servicios en un solo archivo `compose.yaml` (o `docker-compose.yml`) y los levanta con un comando.

**Ventaja clave:** los servicios se comunican por nombre automáticamente porque Compose crea una red interna. Y los volúmenes, redes y variables se declaran una sola vez.

### 6.2 Estructura del proyecto

```text
C:\proyecto\
├── compose.yaml
├── Dockerfile
├── package.json
├── index.js
└── (opcional) .env
```

### 6.3 Archivo `compose.yaml` con todos los conceptos combinados

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secreto
      POSTGRES_DB: miapp
    volumes:
      - datos-db:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_PASSWORD: secreto
    depends_on:
      - db
    restart: unless-stopped

volumes:
  datos-db:
```

### 6.4 Explicación línea por línea

* **`services:`** → bloque de contenedores de la aplicación.
* **`db:`** → nombre del servicio. Los otros servicios lo resuelven con `db` como hostname.
* **`image: postgres:16`** → usa una imagen ya existente.
* **`build: .`** → construye la imagen desde el `Dockerfile` de la carpeta actual. Combínalo siempre con `image:` si quieres nombre fijo:
  ```yaml
  app:
    build: .
    image: miapp:v1
  ```
* **`ports:`** → mapeo `host:contenedor`. Usa string con comillas: `"3000:3000"`.
* **`environment:`** → variables de entorno. Alternativa con archivo `.env`:
  ```yaml
  environment:
    POSTGRES_PASSWORD: ${DB_PASS}
  ```
* **`volumes:`** → `nombre:/ruta`. El volumen nombrado debe estar declarado en el bloque `volumes:` de abajo. Si quieres bind mount: `- ./html:/usr/share/nginx/html`.
* **`depends_on:`** → orden de arranque. **Ojo:** no espera a que el servicio esté *listo*, solo a que arranque. Para esperar a que la BD acepte conexiones, usa `healthcheck` + `depends_on: {db: {condition: service_healthy}}`.
* **`restart:`** → política de reinicio: `no`, `always`, `on-failure`, `unless-stopped`. Usa `unless-stopped` en producción.
* **`volumes:`** (bloque final) → declara los volúmenes nombrados que se usarán arriba.

### 6.5 Ejemplo con healthcheck

Para que `app` espere a que `db` esté **realmente** lista:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secreto
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
```

`healthcheck` ejecuta `pg_isready` periódicamente; `app` no arranca hasta que `db` esté `healthy`.

### 6.6 Comandos de Compose (crear, usar, gestionar)

**Levantar:**

```cmd
docker compose up
docker compose up -d
docker compose up -d --build
```

* `up`: construye (si hay `build`) y arranca todo. Sin `-d` muestra logs en primer plano (`Ctrl+C` detiene).
* `-d`: segundo plano.
* `--build`: fuerza reconstrucción antes de arrancar.

**Ver estado y logs:**

```cmd
docker compose ps
docker compose logs
docker compose logs -f app
docker compose logs --tail 50 db
```

**Ejecutar comandos dentro de un servicio:**

```cmd
docker compose exec app sh
docker compose exec db psql -U postgres
docker compose run --rm app npm test
```

* `exec`: dentro de un contenedor **en marcha**.
* `run`: crea un contenedor **temporal** (por eso `--rm` para borrarlo al terminar). Útil para tareas puntuales (tests, migraciones).

**Reiniciar / reconstruir un servicio concreto:**

```cmd
docker compose restart app
docker compose build app
docker compose up -d app
```

**Detener sin borrar:**

```cmd
docker compose stop
docker compose start
```

**Bajar todo (destruir contenedores + red):**

```cmd
docker compose down
docker compose down -v
docker compose down --rmi all
```

* `down`: detiene y elimina contenedores y la red creada por Compose. **Los volúmenes nombrados NO se borran**.
* `-v`: **también** borra los volúmenes. Úsalo solo si quieres perder los datos.
* `--rmi all`: además borra las imágenes construidas.

**Escalar (varias instancias del mismo servicio):**

```cmd
docker compose up -d --scale app=3
```

*(Requiere que el servicio no tenga `ports` fijos, o dará conflicto; usa un balanceador delante.)*

### 6.7 Resumen del concepto Compose

| Acción | Comando |
| :--- | :--- |
| Levantar (foreground) | `docker compose up` |
| Levantar (detached) | `docker compose up -d [--build]` |
| Estado | `docker compose ps` |
| Logs | `docker compose logs [-f] [servicio]` |
| Shell dentro | `docker compose exec servicio sh` |
| Comando puntual | `docker compose run --rm servicio cmd` |
| Reconstruir | `docker compose build [servicio]` |
| Detener | `docker compose stop` |
| Arrancar | `docker compose start` |
| Destruir | `docker compose down [-v]` |

---

## Concepto 7: Combinación final — proyecto integrador

Ahora juntamos **todo**: imagen construida con Dockerfile, contenedores orquestados con Compose, volumen para persistir la BD, red interna de Compose, y gestión de logs/ejecución.

### 7.1 Estructura

```text
C:\proyecto-final\
├── compose.yaml
├── Dockerfile
├── .dockerignore
├── package.json
├── index.js
└── public\
    └── index.html
```

### 7.2 Archivos

`Dockerfile`

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE 3000
CMD ["node", "index.js"]
```

`.dockerignore`

```text
node_modules
.git
*.log
```

`compose.yaml`

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secreto
      POSTGRES_DB: miapp
    volumes:
      - datos-db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  app:
    build: .
    image: miapp:v1
    ports:
      - "3000:3000"
    environment:
      DB_HOST: db
      DB_PASSWORD: secreto
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

volumes:
  datos-db:
```

`package.json` (resumido):

```json
{
  "name": "miapp",
  "main": "index.js",
  "dependencies": { "express": "^4.19.0", "pg": "^8.11.0" }
}
```

`index.js` (ejemplo mínimo que usa la BD):

```javascript
const express = require('express');
const { Client } = require('pg');
const app = express();

const client = new Client({
  host: process.env.DB_HOST,
  user: 'postgres',
  password: process.env.DB_PASSWORD,
  database: 'miapp',
});

client.connect().then(() => console.log('Conectado a Postgres'));

app.get('/', async (req, res) => {
  const r = await client.query('SELECT NOW() as ahora');
  res.json({ ok: true, ahora: r.rows[0].ahora });
});

app.listen(3000, () => console.log('Escuchando en 3000'));
```

### 7.3 Flujo de uso

```cmd
cd C:\proyecto-final
docker compose up -d --build
docker compose ps
docker compose logs -f app
```

Abre `http://localhost:3000`. Debe responder `{ ok: true, ahora: "..." }`.

Entrar al contenedor:

```cmd
docker compose exec app sh
docker compose exec db psql -U postgres -d miapp
```

Comprobar persistencia:

```cmd
docker compose down
docker compose up -d
```

Los datos de la BD siguen ahí (volumen `datos-db`).

Comprobar que borrando el volumen se pierde:

```cmd
docker compose down -v
docker compose up -d --build
```

Ahora la BD está vacía.

### 7.4 Qué conceptos acabas de usar

* **Imagen**: construida por `Dockerfile` (`build: .`), reutilizada en cada `up`.
* **Contenedor**: creado por Compose para `app` y `db`.
* **Volumen**: `datos-db` persistente entre `down`/`up`.
* **Red**: Compose creó una red interna automáticamente; `app` resuelve `db` por nombre.
* **Dockerfile**: define cómo se construye la imagen de `app`.
* **Compose**: orquesta todo, incluyendo `depends_on` + `healthcheck`.
* **Gestión**: `ps`, `logs`, `exec`, `down`, `down -v`.

---

## Limpieza periódica (recomendado al final de cada sesión)

```cmd
docker system df
docker system prune
docker system prune -a --volumes
```

* `df`: cuánto ocupan imágenes, contenedores, volúmenes y caché de build.
* `prune`: borra contenedores detenidos, redes no usadas e imágenes dangling.
* `prune -a --volumes`: borra **todo** lo no usado, incluidos volúmenes. **Usar solo cuando estés seguro.**

---

## Ruta de aprendizaje sugerida

Para consolidar cada concepto en orden:

1. **Imágenes**: haz `pull` de `nginx`, `postgres`, `alpine`; usa `images`, `inspect`, `history`.
2. **Contenedores**: levanta `nginx` con `-p`, entra con `exec`, revisa `logs`, para y elimina.
3. **Volúmenes**: corre `postgres` con un volumen; borra el contenedor; vuelve a crearlo y comprueba que los datos siguen.
4. **Redes**: crea dos contenedores (app Node sencilla + Postgres) en una red propia; conéctalos por nombre.
5. **Dockerfile**: escribe uno para una app Node o un HTML estático; construye, ejecuta, versiona (`:v1`, `:v2`).
6. **Compose**: pasa el paso 4 a `compose.yaml`; añade `healthcheck` y `depends_on`.
7. **Proyecto integrador**: combina todo como en el Concepto 7.

Con este orden, cada bloque nuevo se apoya en lo que ya dominas y al final ves la sinergia completa.
