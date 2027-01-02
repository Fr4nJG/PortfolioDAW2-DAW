## 1. Instalación de Apache y Tomcat
 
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
 
 
![](capturas/captura1.png)
 
## 2. Aplicación de prueba
 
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
 
 
![](capturas/captura2.png)
 
## 3. Configuración del conector AJP en Tomcat
 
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
 
## 4. Configuración del reverse proxy en Apache
 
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
 
 
![](capturas/captura3.png)
 
## 5. Verificación
 
```bash
curl -i http://localhost/holamundo/
```
 
La respuesta debe ser `200`, con la cabecera `Server: Apache` y el contenido generado por Tomcat. Así se comprueba que la petición pasa por Apache.
 
 
![Acceso a través de Apache](capturas/captura4.png)
 
Registro de accesos:
 
```bash
sudo tail /var/log/apache2/tomcat_access.log
```
 
 
![Log de Apache](capturas/captura5.png)
 
## 6. Alternativa: reverse proxy por HTTP
 
En lugar de AJP se puede reenviar al puerto 8080:
 
```bash
sudo a2enmod proxy_http
```
 
```apache
ProxyPass        /holamundo http://127.0.0.1:8080/holamundo
ProxyPassReverse /holamundo http://127.0.0.1:8080/holamundo
```
 
Después se reinicia Apache. No hace falta modificar `server.xml`.
