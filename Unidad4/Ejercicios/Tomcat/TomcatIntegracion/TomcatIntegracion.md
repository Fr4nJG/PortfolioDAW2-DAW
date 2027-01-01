TERMINAR
## 1. Instalación de Apache y Tomcat

```bash

sudo apt update

sudo apt install apache2 tomcat10 curl

sudo systemctl enable --now apache2 tomcat10

systemctl status apache2 tomcat10

```

## 2. Aplicación de prueba

```bash

sudo mkdir -p /var/lib/tomcat10/webapps/prueba

sudo nano /var/lib/tomcat10/webapps/prueba/index.jsp

```

Contenido de `index.jsp`:

```jsp

<%@ page contentType="text/html; charset=UTF-8" %>

<h1>Aplicación funcionando en Tomcat</h1>

<p>Servidor: <%= application.getServerInfo() %></p>

<p>Puerto solicitado: <%= request.getServerPort() %></p>

<p>Fecha: <%= new java.util.Date() %></p>

```

Comprobación directa contra Tomcat:

```bash

curl http://localhost:8080/prueba/

```

## 3. Conector AJP en Tomcat

En `/etc/tomcat10/server.xml`, dentro de `<Service name="Catalina">`:

```xml

<Connector protocol="AJP/1.3"

           address="127.0.0.1"

           port="8009"

           redirectPort="8443"

           secretRequired="true"

           secret="TU_CLAVE_AJP" />

```

> Sustituye `TU_CLAVE_AJP` por una clave propia. No subas la clave real al repositorio.

- `address="127.0.0.1"`: AJP solo acepta conexiones desde la propia máquina.

- `secret`: clave compartida entre Apache y Tomcat.

## 4. Reverse proxy en Apache

Activar los módulos:

```bash

sudo a2enmod proxy proxy_ajp

sudo nano /etc/apache2/sites-available/000-default.conf

```

Añadir dentro de `<VirtualHost *:80>`:

```apache

ProxyRequests Off

ProxyPass        /prueba ajp://127.0.0.1:8009/prueba secret=TU_CLAVE_AJP

ProxyPassReverse /prueba ajp://127.0.0.1:8009/prueba

```

## 5. Reinicio y verificación

```bash

sudo apache2ctl configtest

sudo systemctl restart tomcat10 apache2

sudo ss -ltnp | grep -E ':(80|8009|8080)\b'

curl -i http://localhost/prueba/

```

Resultado esperado:

- `configtest` devuelve `Syntax OK`.

- Los puertos 80, 8009 y 8080 aparecen a la escucha.

- `curl` devuelve `HTTP/1.1 200` y la página muestra **Puerto solicitado: 80**.

Desde otro equipo: `http://IP_DE_LA_MV/prueba/`

## 6. Evidencias

Guarda las capturas en una carpeta `img/` con estos nombres:

### Estado de los servicios

![Servicios activos](img/servicios.png)

### Validación y puertos

![Configtest y puertos](img/puertos.png)

### Aplicación servida por Apache

![Aplicación en el puerto 80](img/aplicacion.png)

## Solución de problemas

| Error | Causa probable | Revisión |

|---|---|---|

| 503 | Tomcat parado o AJP sin escuchar | `systemctl status tomcat10` |

| 403 | Las claves AJP no coinciden | `server.xml` y `000-default.conf` |

| 404 | Ruta incorrecta | Carpeta `prueba` y líneas `ProxyPass` |

Registros:

```bash

sudo tail -n 30 /var/log/apache2/error.log

sudo journalctl -u tomcat10 -n 30

```

