# Práctica 3.2 – Despliegue de WordPress con Docker Compose

## 1. Objetivo

Desplegar WordPress en una instancia EC2 utilizando Docker Compose y Docker Hardened Images (DHI).

La infraestructura incluye:

- **WordPress:** aplicación web.
- **MariaDB:** base de datos.
- **phpMyAdmin:** administración gráfica de MariaDB.
- **Nginx:** servidor web y proxy inverso.
- **HTTPS-Portal:** acceso HTTPS automático mediante certificados SSL.
- **db-init:** servicio auxiliar que crea la base de datos y el usuario de WordPress.

## 2. Arquitectura

| Servicio | Imagen |
|---|---|
| MariaDB | `dhi.io/mariadb:13.2.1-debian` |
| WordPress | `dhi.io/wordpress:6.9-alpine-php8.3-fpm` |
| phpMyAdmin | `dhi.io/phpmyadmin:5.2.3-debian-php-fpm` |
| Nginx | `dhi.io/nginx:1` |
| HTTPS-Portal | `steveltn/https-portal:1` |

### Redes

- `frontend-network`: comunicación de los servicios web.
- `backend-network`: comunicación interna con la base de datos.

MariaDB no publica puertos al exterior. Los servicios se comunican mediante las redes internas de Docker.

### Volúmenes

- `mariadb_data`: persiste los datos de MariaDB.
- `wordpress_data`: persiste los archivos de WordPress.

## 3. Archivos de configuración

### `.env`

Contiene las variables de entorno utilizadas por Docker Compose:

```env
DOMAIN=tu-dominio.ddns.net

MARIADB_ROOT_PASSWORD=contraseña_root

WORDPRESS_DB_USER=wordpress_user
WORDPRESS_DB_PASSWORD=contraseña_wordpress
```

Se utiliza para no escribir las credenciales directamente en `compose.yaml`.

**Importante:** no subir credenciales reales a repositorios públicos. Utilizar `.env.example` como plantilla y mantener `.env` fuera de Git.

### `compose.yaml`

Define los servicios, imágenes, redes, volúmenes y dependencias.

Aspectos importantes:

- MariaDB utiliza un volumen persistente y un `healthcheck`.
- `db-init` espera a que MariaDB esté saludable (`service_healthy`).
- `db-init` crea la base de datos `wordpress`, su usuario y sus permisos.
- WordPress espera a que `db-init` termine correctamente (`service_completed_successfully`).
- Nginx comparte el volumen de WordPress en modo lectura.
- HTTPS-Portal publica los puertos 80 y 443 y redirige el dominio hacia Nginx.

### `nginx.conf`

Configura Nginx para escuchar en el puerto `8080`.

Elementos importantes:

- `root /var/www/html`: directorio de WordPress.
- `try_files`: permite gestionar las rutas de WordPress.
- `fastcgi_pass wordpress:9000`: comunica Nginx con PHP-FPM de WordPress.
- `/phpmyadmin/`: configura el acceso a phpMyAdmin.

## 4. Procedimiento de despliegue

### 1. Preparar la instancia EC2

Se utiliza una instancia EC2 previamente creada y un dominio configurado mediante No-IP.

El grupo de seguridad debe permitir:

- SSH: puerto 22.
- HTTP: puerto 80.
- HTTPS: puerto 443.

Comprobar que el dominio apunta a la IP pública de la instancia.

### 2. Autenticarse en Docker Hardened Images

```bash
docker login dhi.io
```

Introducir las credenciales de Docker.

### 3. Preparar los archivos

Situarse en el directorio del proyecto:

```bash
cd 3.2-Wordpress
```

Comprobar los archivos:

```bash
ls -la
```

Editar las variables de entorno:

```bash
nano .env
```

Revisar especialmente el dominio y las contraseñas.

### 4. Descargar las imágenes

```bash
docker compose pull
```

Descarga todas las imágenes definidas en `compose.yaml`.

### 5. Comprobar e iniciar los servicios

Validar la configuración:

```bash
docker compose config
```

Iniciar los contenedores en segundo plano:

```bash
docker compose up -d
```

Consultar el estado:

```bash
docker compose ps -a
```

MariaDB debe alcanzar el estado `Healthy` y `db-init` debe finalizar correctamente.

### 6. Consultar registros si hay errores

```bash
docker compose logs
```

Consultar un servicio concreto:

```bash
docker compose logs mariadb
docker compose logs wordpress
docker compose logs nginx
docker compose logs https-portal
```

Seguir los registros en tiempo real:

```bash
docker compose logs -f
```

### 7. Acceder a WordPress

Abrir en el navegador:

```text
https://tu-dominio.ddns.net
```

Completar el asistente de instalación de WordPress.

### 8. Acceder a phpMyAdmin

Abrir:

```text
https://tu-dominio.ddns.net/phpmyadmin/
```

Permite administrar gráficamente la base de datos MariaDB.

## 5. Comandos Docker importantes

| Comando | Función |
|---|---|
| `docker compose pull` | Descarga las imágenes |
| `docker compose config` | Valida y muestra la configuración |
| `docker compose up -d` | Crea e inicia los contenedores |
| `docker compose ps -a` | Muestra todos los contenedores del proyecto |
| `docker compose logs` | Consulta los registros |
| `docker compose down` | Detiene y elimina contenedores y redes |
| `docker compose down -v` | También elimina los volúmenes persistentes |
| `docker compose restart` | Reinicia los servicios |
| `docker compose up -d --force-recreate` | Fuerza la recreación de los contenedores |

**Cuidado:** `docker compose down -v` elimina los volúmenes y, por tanto, los datos persistentes de WordPress y MariaDB.

## 6. Problemas habituales

| Problema | Qué comprobar |
|---|---|
| No se descargan las imágenes | Autenticación con `docker login dhi.io` |
| MariaDB no llega a Healthy | Contraseña y registros de MariaDB |
| `db-init` falla | Que MariaDB esté saludable y las credenciales sean correctas |
| WordPress no conecta con MariaDB | Host `mariadb`, nombre de BD y credenciales |
| No funciona HTTPS | Dominio, DNS y puertos 80/443 |
| Nginx no sirve WordPress | `nginx.conf`, redes y servicio WordPress |
| No se accede a phpMyAdmin | Configuración de `/phpmyadmin/` y servicio correspondiente |
| Los cambios desaparecen | Comprobar los volúmenes persistentes |

## 7. Evidencias

Capturas incluidas en la práctica:

1. `01-instancia-ec2.png`
2. `02-grupo-seguridad.png`
3. `03-dominio-noip.png`
4. `04-docker-login-dhi.png`
5. `05-compose.png`
6. `06-imagenes-dhi.png`
7. `07-contenedores.png`
8. `08-wordpress-https.png`
9. `09-phpmyadmin.png`

## 8. Resumen para el examen

Orden general de despliegue:

1. Comprobar EC2, dominio y conectividad.
2. Autenticarse en `dhi.io`.
3. Configurar `.env`.
4. Revisar `compose.yaml` y `nginx.conf`.
5. Descargar imágenes con `docker compose pull`.
6. Validar con `docker compose config`.
7. Levantar con `docker compose up -d`.
8. Comprobar con `docker compose ps -a`.
9. Revisar logs si algún servicio falla.
10. Acceder a WordPress y phpMyAdmin mediante HTTPS.

**Idea clave:** Docker Compose levanta toda la infraestructura y controla el orden de arranque mediante `depends_on`, mientras que las redes y volúmenes permiten la comunicación interna y la persistencia de los datos.
