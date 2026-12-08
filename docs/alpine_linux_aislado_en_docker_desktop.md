# Crear un contenedor Alpine Linux aislado en Docker Desktop

Esta es una guía práctica para crear un archivo `Dockerfile` en nuestro sistema anfitrión dentro de una carpeta específica. Posteriormente, desde **Docker Desktop**, construiremos una *build* a partir de ese archivo para generar nuestra propia imagen (la *build* tomará el nombre de la carpeta donde reside el `Dockerfile`) y, finalmente, lanzaremos un contenedor a partir de ella.

En este ejemplo utilizaremos **Alpine Linux**, creando una imagen sin volumen persistente que no tenga ningún vínculo ni acceso al sistema anfitrión, logrando un entorno totalmente aislado, sin conexión a internet y seguro para realizar pruebas. Además, durante la creación de la imagen dejaremos instalados `bash` y `nano`.

---

## 1. Creación del archivo Dockerfile

1. Crea una carpeta en tu ordenador para este proyecto (por ejemplo: `Dockerfile para Alpine Linux - sin internet y con bash`).
2. Dentro de ella, crea un archivo sin extensión llamado exactamente **`Dockerfile`**.

> **Truco en Windows para crear un archivo sin extensión:**
> Crea un documento de texto normal (`.txt`). En el Explorador de archivos de Windows, ve a la pestaña **Ver** > **Mostrar** > **Extensiones de nombre de archivo**. Una vez visible la extensión `.txt`, cambia el nombre del archivo a `Dockerfile` borrando por completo el `.txt`.

![Carpeta y archivo Dockerfile](img/docker/alpine_01.png)

Ahora abre el archivo `Dockerfile` con Visual Studio Code (o tu editor preferido) y añade el siguiente contenido:

```dockerfile
# Usa Alpine Linux como base
FROM alpine:latest

# Instala Bash y Nano
RUN apk add --no-cache bash nano

# Configura Bash como el comando predeterminado al iniciar
CMD ["/bin/bash"]
```

![Contenido del Dockerfile en VS Code](img/docker/alpine_02.png)

---

## 2. Construcción de la imagen (Build)

Inicia **Docker Desktop** y abre su terminal integrada (o usa PowerShell / CMD) navegando hasta la ruta exacta donde guardaste el archivo `Dockerfile`:

![Terminal en la ruta del proyecto](img/docker/alpine_03.png)

Ejecuta el siguiente comando para construir la imagen:

```bash
docker build -t alpine-scripts .
```

**Desglose del comando:**

* `-t`: sirve para asignar un nombre (etiqueta) a la imagen que se va a crear.
* `alpine-scripts`: es el nombre elegido para nuestra imagen.
* `.`: indica a Docker que busque el archivo `Dockerfile` dentro de la carpeta actual.

![Proceso de build finalizado](img/docker/alpine_04.png)

Con esto ya hemos completado la construcción. Si vas al apartado **Builds** en Docker Desktop, aparecerá registrada con el nombre de la carpeta donde estaba ubicado el `Dockerfile`:

![Apartado Builds](img/docker/alpine_05.png)

![Build creada en Docker Desktop](img/docker/alpine_06.png)

Del mismo modo, si entras en la pestaña **Images**, verás nuestra nueva imagen creada bajo el nombre `alpine-scripts`:

![Apartado Images](img/docker/alpine_07.png)

![Imagen creada en Docker Desktop](img/docker/alpine_08.png)

---

## 3. Lanzar el contenedor totalmente aislado

Ahora lanzamos un contenedor basado en nuestra nueva imagen `alpine-scripts` ejecutando:

```bash
docker run -it --name alpine-pruebas --network none alpine-scripts
```

**Desglose de las opciones:**

* `-it`: ejecuta el contenedor en modo interactivo con una terminal asignada.
* `--name alpine-pruebas`: asigna el nombre `alpine-pruebas` al contenedor.
* `--network none`: desactiva por completo el acceso a la red, garantizando que el contenedor esté totalmente desconectado de internet y de la red local.
* `alpine-scripts`: nombre de la imagen que acabamos de crear.

![Comando docker run aislado](img/docker/alpine_09.png)

Una vez creado y arrancado el contenedor `alpine-pruebas`, aparecerá activo en la pestaña **Containers** de Docker Desktop:

![Apartado Containers](img/docker/alpine_10.png)

![Contenedor en ejecución en Docker Desktop](img/docker/alpine_11.png)

Al haber usado `-it`, entrarás automáticamente en la terminal interna del contenedor (verás el prompt con su ID, por ejemplo `199bd3368367:/#`):

![Prompt interno del contenedor](img/docker/alpine_12.png)

---

## 4. Formas de acceder a la terminal del contenedor

### Opción A: Desde la interfaz gráfica de Docker Desktop
1. En la pestaña **Containers**, haz clic en los tres puntos (**Show container actions**) a la derecha de `alpine-pruebas`.
2. Selecciona **Open in terminal**:

![Menú de acciones del contenedor](img/docker/alpine_13.png)

Se abrirá la pestaña **Exec** integrada dentro de Docker Desktop:

![Pestaña Exec en Docker Desktop](img/docker/alpine_14.png)

Si prefieres trabajar en una ventana independiente más cómoda, haz clic en **Open in external terminal** (arriba a la derecha de la consola) y se abrirá una ventana externa de consola:

![Terminal externa desde Docker Desktop](img/docker/alpine_15.png)

### Opción B: Desde la Terminal de Windows (pantalla completa)
Como la terminal integrada de Docker Desktop ocupa una franja pequeña en la parte inferior de su interfaz y solo permite ver unas pocas líneas a la vez:

![Terminal integrada de Docker Desktop](img/docker/alpine_16.png)

La forma más cómoda de trabajar es abrir directamente la **Terminal de Windows** (o CMD/PowerShell) a pantalla completa y ejecutar:

```bash
docker exec -it alpine-pruebas /bin/bash
```

![Comando docker exec en Terminal de Windows](img/docker/alpine_17.png)

Con este comando entrarás directamente a la sesión `bash` del contenedor `alpine-pruebas` en una ventana amplia y cómoda para manejarlo sin restricciones:

![Acceso directo a bash del contenedor](img/docker/alpine_18.png)
