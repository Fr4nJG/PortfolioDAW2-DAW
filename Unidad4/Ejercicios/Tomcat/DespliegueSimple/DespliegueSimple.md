## 1. Archivo WAR de ejemplo

La aplicación `hello.war` contiene un único archivo, `index.jsp`:

```jsp
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html lang="es">
<head><meta charset="UTF-8"><title>Hello World</title></head>
<body>
    <h1>Hello World desde Tomcat</h1>
    <p>Servidor: <%= application.getServerInfo() %></p>
    <p>Fecha y hora: <%= new java.util.Date() %></p>
</body>
</html>
```

Para generarlo desde la carpeta que contiene `index.jsp`:

```bash
jar -cvf hello.war index.jsp
```

## 2. Despliegue en `webapps`

Con Tomcat arrancado, se copia el WAR en la carpeta `webapps`.

Linux (paquete de Ubuntu):

```bash
sudo cp hello.war /var/lib/tomcat10/webapps/
```

Windows:

```bat
copy hello.war "C:\Program Files\Apache Software Foundation\Tomcat 10.1\webapps\"
```

## 3. Despliegue automático: qué hace Tomcat

Funciona con `autoDeploy="true"` y `unpackWARs="true"` en el elemento `<Host>` de `server.xml` (valores habituales).

1. **Detección:** un proceso en segundo plano revisa periódicamente `webapps` y encuentra el nuevo `hello.war`.
2. **Creación del contexto:** usa el nombre del archivo como ruta de la aplicación, `/hello`.
3. **Descompresión:** extrae el contenido en `webapps/hello/`.
4. **Configuración:** combina los `context.xml` y `web.xml` globales con los de la aplicación, si los tiene.
5. **Cargador de clases:** crea uno propio para la aplicación, que la aísla de las demás.
6. **Inicialización:** arranca los listeners, filtros y servlets de carga inicial, y deja la aplicación disponible.
7. **Compilación del JSP:** en el primer acceso, convierte `index.jsp` en un servlet Java, lo compila en `work/Catalina/localhost/hello/` y lo ejecuta.

Para observarlo en los registros:

```bash
sudo journalctl -u tomcat10 -f
```

En Windows se consulta `logs\catalina.AAAA-MM-DD.log`. Deben aparecer mensajes como `Deploying web application archive` y `Deployment of web application archive ... has finished`.

<!-- Guarda tu captura como capturas/log.png y quita estas marcas de comentario
![Registro del despliegue](capturas/log.png)
-->

## 4. Acceso a la aplicación

Se abre en el navegador: <http://localhost:8080/hello/>

<!-- Guarda tu captura como capturas/hello.png y quita estas marcas de comentario
![Aplicación Hello World en el navegador](capturas/hello.png)
-->
