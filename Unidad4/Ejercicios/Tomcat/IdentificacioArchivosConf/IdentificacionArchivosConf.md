## 1. Localización de los archivos

Los cuatro archivos están en la carpeta `conf` de Tomcat (`CATALINA_BASE/conf`). La ruta depende del tipo de instalación:

| Tipo de instalación | Ruta habitual |
| --- | --- |
| Ubuntu o Debian (apt) | `/etc/tomcat10/` (enlazada desde `/var/lib/tomcat10/conf`) |
| Linux (descarga `.tar.gz`) | `/opt/tomcat/conf/` (según dónde se descomprima) |
| Windows (instalador) | `C:\Program Files\Apache Software Foundation\Tomcat 10.1\conf\` |
| XAMPP | `C:\xampp\tomcat\conf\` |

Para comprobarlo en Linux se usa `ls /etc/tomcat10`, y en Windows `dir` dentro de la carpeta `conf`.

![Imagen con los archivos](capturas/archivosClave.png)

## 2. Función de cada archivo

### 2.1. `server.xml`

Es el archivo principal: define la arquitectura del servidor.  

| Elemento | Qué se configura |
| --- | --- |
| `<Server>` | Puerto y palabra de apagado (8005, `SHUTDOWN`) |
| `<Listener>` | Tareas ligadas al arranque y parada |
| `<GlobalNamingResources>` | Recursos globales, como `UserDatabase` |
| `<Service>` | Agrupa los conectores con un motor |
| `<Connector>` | Puerto (8080), protocolo, HTTPS, tiempos de espera, hilos |
| `<Engine>` | Motor de peticiones y host por defecto |
| `<Realm>` | Origen de usuarios y roles para la autenticación |
| `<Host>` | Hosts virtuales, carpeta `webapps`, despliegue automático |
| `<Valve>` | Registro de accesos y filtrado por IP |

### 2.2. `web.xml`

Es el descriptor de despliegue: sus valores se aplican a todas las aplicaciones. Cada aplicación puede ampliarlos o sobrescribirlos en su `WEB-INF/web.xml`.

| Elemento | Qué se configura |
| --- | --- |
| `<servlet>` y `<servlet-mapping>` | Servlets `default` (contenido estático) y `jsp`, y sus URL |
| `<filter>` y `<filter-mapping>` | Filtros, por ejemplo de codificación o CORS |
| `<session-config>` | Caducidad de la sesión (30 minutos por defecto) |
| `<mime-mapping>` | Tipo MIME de cada extensión |
| `<welcome-file-list>` | Páginas de inicio (`index.html`, `index.htm`, `index.jsp`) |

### 2.3. `tomcat-users.xml`

Guarda los usuarios, contraseñas y roles, sobre todo para acceder a las aplicaciones Manager y Host Manager.

| Elemento | Qué se configura |
| --- | --- |
| `<role>` | Nombre de un rol |
| `<user>` | Nombre, contraseña y roles asignados |

Roles predefinidos: `manager-gui`, `manager-script`, `manager-jmx`, `manager-status`, `admin-gui` y `admin-script`.



### 2.4. `context.xml`

Define la configuración de contexto común a todas las aplicaciones web.

| Elemento o atributo | Qué se configura |
| --- | --- |
| `<Context reloadable>` | Recarga de la aplicación al cambiar sus clases |
| `<WatchedResource>` | Archivos cuya modificación provoca la recarga |
| `<Resource>` | Recursos JNDI, como conexiones a bases de datos |
| `<Environment>` y `<Parameter>` | Variables y parámetros para las aplicaciones |
| `<Manager>` | Gestión y persistencia de sesiones |

Una aplicación puede tener su propia configuración en `META-INF/context.xml` o en `conf/Catalina/localhost/nombre-app.xml`.

## 3. Mapa visual de dependencias

```mermaid
flowchart TD
    S["conf/server.xml<br/>Conectores, Engine, Host y Realm"]
    U["conf/tomcat-users.xml<br/>Usuarios, contraseñas y roles"]
    A["Aplicaciones web (webapps)"]
    C["conf/context.xml<br/>Recursos y sesiones"]
    W["conf/web.xml<br/>Servlets, filtros, MIME y sesión"]

    S -->|UserDatabase y Realm| U
    S -->|despliega mediante Host| A
    C -->|se aplica a| A
    W -->|se aplica a| A
    C -->|vigila cambios| W
```

- `server.xml` declara el recurso `UserDatabase`, que apunta a `tomcat-users.xml`, y el `<Realm>` lo usa para autenticar.
- `server.xml` define el `<Host>` donde se despliegan las aplicaciones.
- `context.xml` y `web.xml` aportan la configuración común a todas ellas.
- `context.xml` vigila los `web.xml` con `<WatchedResource>` para recargar la aplicación si cambian.
