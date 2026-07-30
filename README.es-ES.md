

# Stack de docker-compose para Excalidraw

## ¿Qué es esto?

Si deseas autoalojar Excalidraw sin necesidad de una conexión a Internet, ¡esto es para ti! Crea un stack completo de Docker que consta de:

- excalidraw (cliente)
- excalidraw-room (servidor de colaboración)
- excalidraw-json (servidor de compartición) *)
- Minio S3 (servidor de almacenamiento de datos)
- Nginx (proxy inverso de frontend)

*) esta no es la implementación oficial de excalidraw-json, sino la fantástica reimplementación basada en almacenamiento S3 de Minh Nguyen, ver https://github.com/NMinhNguyen/excalidraw-json

La ventaja de esta configuración es que solo necesitas abrir el puerto SSL externo hacia Nginx desde el host. Todas las demás conexiones de red se realizan a través de la red interna de Docker.

El almacén de datos S3 se inicializa en el primer arranque, por lo que el usuario, la contraseña y el bucket se configurarán automáticamente para ti, de modo que no tengas que hacer nada aquí. Además, asegurar el acceso al servidor Minio o a los demás componentes no es tan importante, ya que solo será accesible a través de la red overlay de Docker. Los puertos expuestos de los contenedores individuales no son accesibles desde el resto de la red.

Nota:
Como quería que esto fuera lo más independiente posible de cualquier servicio de red basado en Internet, desactivé la configuración para la base de datos Firebase de Excalidraw de manera predeterminada. Si deseas utilizar esta base de datos, debes modificar `REACT_APP_FIREBASE_CONFIG` en consecuencia.

## ¿Cómo configurar e iniciar esto?

Simplemente copia el archivo de ejemplo de configuración existente `env-example` a `.env` y personalízalo según tus necesidades. En la mayoría de los casos, solo tendrás que configurar unas pocas variables para ponerlo en marcha. La variable principal que debes configurar es:

- PUB_SRV_NAME

Luego, deben seguirse dos pasos simples:

1. ejecuta `./build.sh` y espera a que se complete
2. ejecuta `docker-compose up -d`

Ahora, abre tu navegador y navega a la página de inicio en `https://<PUB_SRV_NAME>`, añade `:<HTTPS_PORT>` si es necesario, como `https://my.test.server` o `https://my.test.server:8443`.

Nota:
Si deseas cambiar `HTTPS_PORT`, ¡también tendrás que añadir el puerto a los valores de las variables `REACT_APP_*` y ejecutar `./build.sh` nuevamente!

Aquí tienes un ejemplo:
Deseas cambiar el puerto de escucha https de Nginx a 8443. Establece `HTTPS_PORT=8443` en `.env` y modifica las demás variables de la siguiente manera:

`REACT_APP_BACKEND_V1_GET_URL=https://$PUB_SRV_NAME:$HTTPS_PORT/api/v1/`
		o
`REACT_APP_BACKEND_V1_GET_URL=https://$PUB_SRV_NAME:8443/api/v1/`

(Para más opciones, consulta la tabla a continuación.)

## ¿Qué hay de los certificados SSL propios?

Después del primer inicio mediante `docker-compose`, encontrarás certificados autofirmados en `./data/nginx/keys`. Simplemente:

- detén todo mediante `docker-compose down`, 
- reemplaza `cert.crt` con tu certificado de servidor y `cert.key` con la clave privada asociada sin contraseña
- e inicia todo nuevamente con `docker-compose up -d`

Ahora, Nginx debería servir Excalidraw con tus propios certificados.

## ¿Para qué sirven los scripts proporcionados?

- `build.sh` - esto obtendrá todos los repositorios de GitHub necesarios, creará la estructura de carpetas y construirá las imágenes de Docker locales para los contenedores
- `cleanup.sh` - esto hará lo contrario: detendrá el stack, eliminará las imágenes de Docker y todas las carpetas (¡esto también destruirá el almacenamiento compartido!), pero conservará tu archivo `.env`

## ¿Cómo hacer una copia de seguridad?

Dado que no tienes la base de datos Firebase en segundo plano, no tendrás salas guardadas en absoluto, pero tienes el almacén de datos S3 para todos los dibujos compartidos. Todo lo que necesitas respaldar es la carpeta `./data`, que se creará en la primera ejecución de `build.sh`.

## ¿Qué se puede configurar?

| Nombre de la variable                   | Valor predeterminado                      | Comentario                                                      |
| ------------------------------- | ---------------------------------- | ------------------------------------------------------------ |
| BUILDREPO                       | localbuild                         | Nombre del repositorio local de imágenes de Docker                        |
| TZ                              | Europe/Berlin                      | Zona horaria                                                     |
| PUB_SRV_NAME                    | example.fritz.box                  | Nombre DNS del host mediante el cual es accesible en tu red |
| ENABLE_LETSENCRYPT              | 0                                  | Generar certificados Let's Encrypt para Nginx mediante acme.sh o usar los tuyos propios (NO PROBADO, solo añadido por conveniencia y posible uso futuro) |
| LETSENCRYPT_DOMAIN              | ver `PUB_SRV_NAME`                 |                                                              |
| LETSENCRYPT_EMAIL               | admin@`PUB_SRV_NAME`               |                                                              |
| LETSENCRYPT_USE_STAGING         | 0                                  | Usar servidor de prueba de Let's Encrypt para pruebas                 |
| HTTP_PORT                       | 80                                 | Puerto externo http para Nginx, solo para redirección permanente a https |
| HTTPS_PORT                      | 443                                | Puerto externo https para Nginx<br />Precaución: ¡consulta también las entradas REACT_APP_...! |
| PROXY                           | (comentado)                    | Configúralo como harías con http(s)_proxy en Linux para construir el stack a través de un proxy de red.<br />Precaución: ¡también podrías tener que definir una sobreescriición de systemd para docker.service! |
| REACT_APP_BACKEND_V1_GET_URL    | https://`PUB_SRV_NAME`/api/v1/     | (si cambiaste el puerto https a algo distinto a 443, ¡tienes que añadir el puerto aquí también!) |
| REACT_APP_BACKEND_V2_GET_URL    | https://`PUB_SRV_NAME`/api/v2/     | (si cambiaste el puerto https a algo distinto a 443, ¡tienes que añadir el puerto aquí también!) |
| REACT_APP_BACKEND_V2_POST_URL   | https://`PUB_SRV_NAME`/api/v2/post | (si cambiaste el puerto https a algo distinto a 443, ¡tienes que añadir el puerto aquí también!) |
| REACT_APP_SOCKET_SERVER_URL     | https://`PUB_SRV_NAME`/            | (si cambiaste el puerto https a algo distinto a 443, ¡tienes que añadir el puerto aquí también!) |
| REACT_APP_FIREBASE_CONFIG       | (vacío)                            | Se vació para evitar que Excalidraw se conecte a la base de datos de Firebase. |
| EXCALIDRAW_S3_ENDPOINT          | http://minio:3000                  | Instancia S3 en Docker                                       |
| EXCALIDRAW_S3_BUCKET_NAME       | excalidraw                         | Bucket S3                                                    |
| EXCALIDRAW_S3_ACCESS_KEY_ID     | minios                             | "Usuario" S3, configúralo como quieras, pero no lo cambies entre reinicios |
| EXCALIDRAW_S3_SECRET_ACCESS_KEY | miniosKey1234                      | "Contraseña" S3, configúrala como quieras, pero no la cambies entre reinicios |
| EXCALIDRAW_S3_FORCE_PATH_STYLE  | true                               |                                                              |
| EXCALIDRAW_ALLOWED_ORIGIN       | ''                                 | Localhost ya está incluido, pero todo lo demás se gestiona a través de Nginx |
