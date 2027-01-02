# Integración de Tomcat con el servidor web Apache
 
## 1. Objetivo
 
Publicar a través de Apache (puerto 80) una aplicación que se ejecuta en Tomcat, usando un conector AJP con `mod_proxy_ajp`.
 
```mermaid
flowchart LR
    A[Navegador] -->|HTTP :80| B[Apache]
    B -->|AJP :8009| C[Tomcat]
    C --> D[Aplicación holamundo]
```
 
**Entorno:** Ubuntu 24.04, Apache 2.4, Tomcat 10.1.
 
> Las rutas corresponden a Tomcat instalado con `apt`. Si se ha instalado desde el `.tar.gz`, `server.xml` está en `<carpeta_tomcat>/conf/` y las aplicaciones en `<carpeta_tomcat>/webapps/`.
 
## 2. Instalación de Apache y Tomcat
 
```bash
sudo apt update
sudo apt install apache2 tomcat10 curl -y
sudo systemctl enable --now apache2 tomcat10
```
 
Comprobación:
 
```bash
apache2 -v
systemctl status apache2 tomcat10
```
 
**Captura 1:** terminal con `systemctl status apache2 tomcat10`, con ambos servicios en *active (running)*.
 
![Estado de los servicios](capturas/01-servicios.png)
 
## 3. Aplicación de prueba
 
Si ya existe una aplicación desplegada, se puede usar esa cambiando `holamundo` por su nombre en los pasos siguientes.
 
```bash
sudo mkdir -p /var/lib/tomcat10/webapps/holamundo
sudo nano /var/lib/tomcat10/webapps/holamundo/index.jsp
```
 
Contenido de `index.jsp`:
 
```jsp
<%@ page contentType="text/html; charset=UTF-8" %>
<h1>Hola Mundo desde Tomcat</h1>
<p>Servidor: <%= application.getServerInfo() %></p>
```
 
Acceso directo a Tomcat: `http://localhost:8080/holamundo/`
 
**Captura 2:** navegador en `http://localhost:8080/holamundo/` mostrando «Hola Mundo desde Tomcat».
 
![Acceso directo a Tomcat](capturas/02-tomcat-8080.png)
 
## 4. Configuración del conector AJP en Tomcat
 
```bash
sudo nano /etc/tomcat10/server.xml
```
 
Dentro de `<Service name="Catalina">`, junto al conector HTTP, se añade:
 
```xml
<Connector protocol="AJP/1.3"
           address="127.0.0.1"
           port="8009"
           redirectPort="8443"
           secretRequired="true"
           secret="ClaveAJP_Cambiar" />
```
 
- `address="127.0.0.1"`: solo acepta conexiones desde la propia máquina.
- `secret`: clave compartida que Apache debe enviar. Conviene cambiarla y no subir la real al repositorio.
 
Se reinicia Tomcat:
 
```bash
sudo systemctl restart tomcat10
```
 
## 5. Configuración del reverse proxy en Apache
 
Activar los módulos:
 
```bash
sudo a2enmod proxy proxy_ajp
```
 
Crear el sitio:
 
```bash
sudo nano /etc/apache2/sites-available/tomcat.conf
```
 
```apache
<VirtualHost *:80>
    ServerName localhost
 
    ProxyRequests Off
    ProxyPass        /holamundo ajp://127.0.0.1:8009/holamundo secret=ClaveAJP_Cambiar
    ProxyPassReverse /holamundo ajp://127.0.0.1:8009/holamundo
 
    ErrorLog ${APACHE_LOG_DIR}/tomcat_error.log
    CustomLog ${APACHE_LOG_DIR}/tomcat_access.log combined
</VirtualHost>
```
 
`ProxyRequests Off` evita que Apache funcione como proxy abierto.
 
Activar el sitio, comprobar la sintaxis y reiniciar:
 
```bash
sudo a2dissite 000-default
sudo a2ensite tomcat.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```
 
**Captura 3:** terminal con `sudo apache2ctl configtest` mostrando *Syntax OK*.
 
![Resultado de configtest](capturas/03-configtest.png)
 
## 6. Verificación
 
```bash
curl -i http://localhost/holamundo/
```
 
La respuesta debe ser `200`, con la cabecera `Server: Apache` y el contenido generado por Tomcat. Así se comprueba que la petición pasa por Apache.
 
**Captura 4:** navegador en `http://localhost/holamundo/` (sin `:8080`) mostrando «Hola Mundo desde Tomcat».
 
![Acceso a través de Apache](capturas/04-apache-80.png)
 
Registro de accesos:
 
```bash
sudo tail /var/log/apache2/tomcat_access.log
```
 
**Captura 5:** terminal con `sudo tail /var/log/apache2/tomcat_access.log`, donde aparezca `GET /holamundo/` con código `200`.
 
![Log de Apache](capturas/05-log.png)
 
## 7. Alternativa: reverse proxy por HTTP
 
En lugar de AJP se puede reenviar al puerto 8080:
 
```bash
sudo a2enmod proxy_http
```
 
```apache
ProxyPass        /holamundo http://127.0.0.1:8080/holamundo
ProxyPassReverse /holamundo http://127.0.0.1:8080/holamundo
```
 
Después se reinicia Apache. No hace falta modificar `server.xml`.
 
## 8. Posibles errores
 
| Síntoma | Causa probable | Solución |
|---|---|---|
| `503 Service Unavailable` | Tomcat parado o conector AJP inactivo | `systemctl status tomcat10` y `sudo ss -ltnp` |
| `403 Forbidden` con AJP | El `secret` no coincide | Revisar `server.xml` y `tomcat.conf` |
| `404 Not Found` | Ruta de la aplicación incorrecta | Revisar la carpeta en `webapps` |
| Tomcat no arranca | Error en `server.xml` | `sudo journalctl -u tomcat10` |
 
## 9. Conclusión
 
Apache recibe las peticiones en el puerto 80 y las reenvía a Tomcat, que ejecuta la aplicación Java. El usuario no necesita conocer el puerto interno de Tomcat.
 
