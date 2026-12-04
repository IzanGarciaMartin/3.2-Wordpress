# 🐳 Despliegue de WordPress con Docker y Docker Compose

## 📌 Descripción del proyecto

En esta práctica se ha realizado el despliegue de una aplicación **WordPress** utilizando Docker y Docker Compose sobre una instancia EC2 de Amazon Web Services (AWS).

La infraestructura utiliza **Docker Hardened Images (DHI)** para los servicios principales, con el objetivo de mejorar la seguridad de los contenedores. También se ha configurado una base de datos MariaDB, phpMyAdmin para su administración y un sistema de acceso HTTPS mediante Nginx y HTTPS-Portal.

## 🛠️ Tecnologías utilizadas

- **Amazon EC2:** alojamiento de la infraestructura.
- **Docker:** ejecución de los servicios mediante contenedores.
- **Docker Compose:** orquestación de los contenedores.
- **Docker Hardened Images:** imágenes endurecidas para WordPress, MariaDB, phpMyAdmin y Nginx.
- **WordPress:** gestor de contenidos.
- **MariaDB:** sistema de gestión de bases de datos.
- **phpMyAdmin:** administración gráfica de MariaDB.
- **Nginx:** servidor web y proxy inverso.
- **HTTPS-Portal:** configuración automática de HTTPS mediante certificados SSL.
- **No-IP:** resolución del dominio hacia la IP pública de la instancia EC2.

## 🏗️ Arquitectura del despliegue

El proyecto está compuesto por los siguientes servicios:

| Servicio | Imagen | Función |
|---|---|---|
| WordPress | `dhi.io/wordpress:6.9-alpine-php8.3-fpm` | Aplicación web |
| MariaDB | `dhi.io/mariadb:13.2.1-debian` | Base de datos |
| phpMyAdmin | `dhi.io/phpmyadmin:5.2.3-debian-php-fpm` | Administración de la base de datos |
| Nginx | `dhi.io/nginx:1` | Servidor web y proxy |
| HTTPS-Portal | `steveltn/https-portal:1` | Gestión del acceso HTTPS |

También se utiliza un servicio auxiliar `db-init` para preparar la base de datos antes de iniciar la aplicación.

### Redes Docker

Se han configurado dos redes para organizar la comunicación entre los servicios:

- **frontend-network:** comunicación de los servicios relacionados con el acceso web.
- **backend-network:** comunicación interna con la base de datos.

MariaDB no publica su puerto en la máquina anfitriona, por lo que su acceso queda limitado a la comunicación interna de Docker.

### Volúmenes persistentes

Se han configurado dos volúmenes:

- `mariadb_data`: almacena los datos de MariaDB.
- `wordpress_data`: almacena los archivos de WordPress.

De esta forma, los datos se conservan aunque los contenedores se detengan o se vuelvan a crear.

## ⚙️ Configuración y despliegue

### 1. Preparación de AWS

Se ha utilizado una instancia EC2 previamente creada, junto con su grupo de seguridad y un dominio configurado mediante No-IP.

![Instancia EC2](capturas/01-instancia-ec2.png)

![Grupo de seguridad](capturas/02-grupo-seguridad.png)

![Configuración del dominio No-IP](capturas/03-dominio-noip.png)

### 2. Autenticación en Docker Hardened Images

Se ha creado una cuenta gratuita de Docker y se ha iniciado sesión en el registro de Docker Hardened Images mediante:

```bash
docker login dhi.io
```

![Autenticación en DHI](capturas/04-docker-login-dhi.png)

### 3. Configuración de Docker Compose

Se ha definido la infraestructura mediante el archivo `compose.yaml`, especificando los servicios, imágenes, variables de entorno, redes, volúmenes y dependencias.

Las credenciales y los parámetros de configuración se almacenan en un archivo `.env`, evitando incluir información sensible directamente en el archivo Compose.

![Configuración Docker Compose](capturas/05-compose.png)

### 4. Descarga de imágenes

Se han descargado las imágenes necesarias mediante:

```bash
docker compose pull
```

Se han utilizado Docker Hardened Images para WordPress, MariaDB, phpMyAdmin y Nginx.

![Imágenes Docker descargadas](capturas/06-imagenes-dhi.png)

### 5. Inicio de los servicios

Una vez comprobada la configuración, se han iniciado los servicios con:

```bash
docker compose up -d
```

Para comprobar el estado de los contenedores se ha utilizado:

```bash
docker compose ps -a
```

MariaDB alcanza el estado `Healthy`, mientras que el resto de servicios permanecen ejecutándose correctamente. El servicio auxiliar `db-init` finaliza su ejecución correctamente.

![Contenedores Docker funcionando](capturas/07-contenedores.png)

### 6. Acceso a WordPress mediante HTTPS

Finalmente, se ha completado el asistente de instalación de WordPress y se ha comprobado el acceso a la página principal mediante el dominio configurado.

**URL de acceso:**

https://eagertulip721.ddns.net

![WordPress funcionando mediante HTTPS](capturas/08-wordpress-https.png)

### 7. Administración de la base de datos

Se utiliza phpMyAdmin para administrar la base de datos MariaDB desde una interfaz gráfica.

![phpMyAdmin](capturas/09-phpmyadmin.png)

## 🔐 Seguridad

Durante el despliegue se han aplicado las siguientes medidas:

- Utilización de Docker Hardened Images en los servicios principales.
- Separación de los servicios mediante redes Docker.
- MariaDB no expone directamente su puerto al exterior.
- Almacenamiento de credenciales mediante variables de entorno en `.env`.
- Acceso a WordPress mediante HTTPS.
- Persistencia de los datos mediante volúmenes Docker.

**Importante:** el archivo `.env` no debe incluirse en el repositorio público. Se debe utilizar un `.env.example` sin credenciales reales.

## 📂 Estructura del proyecto

```text
3.2-Wordpress/
│
├── compose.yaml
├── nginx.conf
├── .env
├── .env.example
├── .gitignore
│
└── capturas/
    ├── 01-instancia-ec2.png
    ├── 02-grupo-seguridad.png
    ├── 03-dominio-noip.png
    ├── 04-docker-login-dhi.png
    ├── 05-compose.png
    ├── 06-imagenes-dhi.png
    ├── 07-contenedores.png
    ├── 08-wordpress-https.png
    └── 09-phpmyadmin.png
```

## 👨‍💻 Autor

Práctica realizada como parte del módulo de **Implantación de Aplicaciones Web (IAW)**, correspondiente al curso 2026/2027.

**IES Celia Viñas – 2º DAW**