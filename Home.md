# Taller de Docker

## Integrantes

| Nombre | Correo |
|---|---|
| Laura Sofía Rodriguez Gonzalez | laurarodrgon@unisabana.edu.co |
| Gabriel Armando González Sosa | gabrielgoso@unisabana.edu.co |
| Daniel Felipe Forero Sánchez | danielforsa@unisabana.edu.co |

## Contenido

1. [¿De qué se trata?](#de-qué-se-trata)
2. [Imágenes](#imágenes)
3. [Caché de capas](#caché-de-capas)
4. [Compose](#compose)
5. [Balanceo de carga](#balanceo-de-carga)
6. [Registro (Docker Hub)](#registro-docker-hub)
7. [Proyecto WHEELS](#proyecto-wheels)
8. [Reflexión final](#reflexión-final)

---

## ¿De qué se trata?

En este taller aprendimos a crear imágenes con Docker, a correrlas como contenedores y a levantar aplicaciones de varios servicios con Docker Compose. Empezamos con una imagen muy sencilla, después hicimos una página web en Python que cuenta las visitas usando Redis, la pusimos a correr con 5 copias detrás de Traefik y la publicamos en Docker Hub. Al final lo aplicamos al backend de nuestro proyecto, WHEELS.

> **Nota:** como Docker Desktop no arrancó en nuestro computador (la virtualización no estaba activada), hicimos el taller en **GitHub Codespaces**, que es un computador en la nube con Docker instalado. Por eso las páginas se abren con una dirección `...app.github.dev` en vez de `localhost`.

---

## Imágenes

### Primer Dockerfile (hello-world)

Es una imagen muy pequeña basada en busybox. Copia el archivo `hello` y al construirse muestra lo que tiene adentro. Al final se ve la imagen `helloapp:v1` creada.

![Imagen hello-world](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/01-hello-world.png)

### Dockerfile de friendlyhello

| Instrucción | Para qué sirve |
|---|---|
| `FROM python:3.14-slim` | Empieza desde la imagen oficial de Python, con la versión fija. |
| `WORKDIR /app` | Todo lo que sigue pasa dentro de la carpeta `/app`. |
| `COPY requirements.txt` y `RUN pip install` | Instala las librerías **antes** de copiar el código, para que Docker las pueda reutilizar. |
| `COPY . .` | Copia el código. Lo que está en `.dockerignore` no entra a la imagen. |
| `useradd` y `USER app` | La aplicación no corre como administrador (root), así es más segura. |
| `EXPOSE 8000` | Dice en qué puerto escucha la aplicación. |
| `HEALTHCHECK` | Docker revisa cada 30 segundos si la aplicación responde. Si no, la marca como `unhealthy`. |
| `CMD gunicorn ...` | Arranca la aplicación con gunicorn, que es un servidor para producción. |

Revisamos el Dockerfile con `docker build --check` y no tuvo advertencias.

![Build check sin advertencias](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/02-build-check.png)

Corrimos el contenedor y a los 20 segundos ya salía como **healthy**. Con `docker exec friendly id` se ve que la aplicación corre con el usuario **app** (uid 999) y no como root.

![Contenedor healthy y usuario app](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/03-healthy-usuario-app.png)

Así se veía la página. Como todavía no había Redis, sale el mensaje *"cannot connect to Redis, counter disabled"*.

![Página sin Redis](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/04-pagina-sin-redis.png)

---

## Caché de capas

Cambiamos el texto "Hello" por "Hola" en `app.py` y volvimos a construir la imagen. El paso `RUN pip install` salió como **CACHED**: como `requirements.txt` no cambió, Docker reutilizó esa capa y no volvió a instalar nada.

![pip install en caché](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/05-cache-pip.png)

Para comparar, construimos con `Dockerfile.alternativo`, que tiene el `COPY . .` **antes** del `pip install`. Ahí `pip install` **sí** se volvió a ejecutar y descargó otra vez Flask, redis y gunicorn, aunque solo habíamos cambiado una palabra del código.

![pip install en el Dockerfile alternativo](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/06-alternativo-pip.png)

Conclusión: el orden de las instrucciones importa. Si las librerías se instalan antes de copiar el código, cada cambio en el código se construye mucho más rápido.

---

## Compose

El archivo `docker-compose.yaml` levanta dos servicios:

- **web:** nuestra aplicación, en el puerto 4000.
- **redis:** la base de datos donde se guarda el contador. Guarda sus datos en la carpeta `data/` (que está en el `.gitignore`).

`web` espera a que Redis esté **healthy** antes de arrancar (`depends_on` con `condition: service_healthy`).

Los dos servicios salieron **healthy** y el contador fue subiendo 1, 2, 3. También se ve el cambio a *"Hola World!"*.

![docker compose ps y visitas](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/07-compose-ps-visitas.png)

![Página con visitas](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/08-pagina-visitas.png)

---

## Balanceo de carga

Con `docker-compose.traefik.yaml` levantamos **5 copias** (réplicas) de la aplicación detrás de **Traefik**, que reparte las peticiones entre ellas:

```bash
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
```

Las 5 réplicas salieron **healthy**, junto con redis y traefik.

![5 réplicas](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/09-traefik-5-replicas.png)

Hicimos 6 peticiones seguidas. El **Hostname** fue cambiando (salieron 5 hostnames distintos), porque cada petición la atendió una réplica diferente, pero las **Visits** siguieron subiendo de 5 a 10, porque todas las réplicas usan el mismo Redis.

![Hostnames distintos](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/10-hostnames.png)

En el dashboard de Traefik se ven los dos puntos de entrada (:8080 para el dashboard y :4000 para la aplicación) y los routers, servicios y middlewares en verde, sin errores.

![Dashboard de Traefik](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/11-dashboard-traefik.png)

---

## Registro (Docker Hub)

Publicamos la imagen en Docker Hub con dos etiquetas, la versión `0.1.0` y `latest`:

```bash
docker build -t lauraro18/friendlyhello:0.1.0 -t lauraro18/friendlyhello:latest .
docker push lauraro18/friendlyhello:0.1.0
docker push lauraro18/friendlyhello:latest
```

Enlace a la imagen: https://hub.docker.com/r/lauraro18/friendlyhello

![Imagen en Docker Hub](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/12-docker-hub.png)

**Ejercicio 1 (usar la imagen publicada):** en `docker-compose.imagen-propia.yaml` cambiamos `build: .` por `image: lauraro18/friendlyhello:0.1.0`. Borramos la imagen de nuestro computador y al levantar Compose, Docker la **descargó** de Docker Hub (dice *Pulled*).

![Imagen descargada de Docker Hub](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/13-imagen-publicada.png)

**Ejercicio 2 (imagen de un compañero):** dejamos listo el archivo `docker-compose.imagen-companero.yaml`, pero no alcanzamos a probarlo con la imagen de otro compañero.

---

## Proyecto WHEELS

El backend de WHEELS está hecho en Node.js, así que adaptamos la Parte 4 (que era para Java) a Node. Los archivos están en el repositorio del proyecto: [Wheels-alternative](https://github.com/DanielForero14/Wheels-alternative) (rama `docker`).

| Archivo | Qué hace |
|---|---|
| `backend/Dockerfile` | Tiene **dos etapas**: la primera instala solo las librerías de producción (`npm ci --omit=dev`) y la segunda copia únicamente lo necesario para correr el backend. La aplicación corre con el usuario `node` (no root) y tiene `HEALTHCHECK`. |
| `backend/.dockerignore` | Deja por fuera `node_modules`, las pruebas, la base de datos local y los archivos `.env`. |
| `docker-compose.yml` | Levanta el backend con un volumen para que la base de datos SQLite no se pierda. |

Lo levantamos con `docker compose up -d --build`. El backend salió **healthy** y respondió **"API WHEELS funcionando"**.

![WHEELS en Docker](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Docker/imagenes/14-wheels-healthy.png)

---

## Reflexión final

**¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?**

La imagen es como una plantilla que no cambia: tiene el sistema, las librerías y el código. El contenedor es esa imagen corriendo. Con una sola imagen levantamos 5 contenedores en el balanceo. Cada contenedor puede escribir archivos, pero eso se borra cuando se elimina el contenedor. El volumen, en cambio, guarda los datos por fuera del contenedor. Por eso los datos de Redis no se pierden aunque bajemos y volvamos a subir los contenedores.

**¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?**

Docker guarda cada instrucción como una capa y la reutiliza si nada cambió. Pero si una capa cambia, todas las de abajo se vuelven a construir. Lo vimos en el taller: con las librerías instaladas antes del código, `pip install` salió CACHED; con el orden al revés, se volvió a ejecutar aunque solo cambiamos una palabra.

**¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?**

Porque todas están en el mismo computador. Si ese computador se apaga o Docker falla, se caen las 5 al mismo tiempo, y también Redis y Traefik. Las réplicas sirven para repartir el trabajo, pero para alta disponibilidad tendrían que estar en varias máquinas.

**¿Qué riesgos tiene una imagen que corre como root o que tiene herramientas de compilación?**

Si la aplicación corre como root y alguien encuentra una falla, entra con todos los permisos. Las herramientas de compilación hacen la imagen más pesada y traen más programas que pueden tener vulnerabilidades. Por eso en nuestras imágenes usamos un usuario sin privilegios (`app` y `node`) y, en WHEELS, una imagen final que solo tiene lo necesario para correr.
