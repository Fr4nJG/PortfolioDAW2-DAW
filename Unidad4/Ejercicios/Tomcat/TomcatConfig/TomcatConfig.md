# Tomcat: configuración de seguridad

**Alumno/a:** [TU NOMBRE] · **Fecha:** [FECHA]

## 1. Objetivo y entorno

Proteger la aplicación **Manager** de Tomcat con usuarios y roles, restringir desde dónde se accede, cifrar la conexión con HTTPS y comprobar el acceso autenticado.

| Elemento | Valor |
|---|---|
| Sistema | Ubuntu [VERSIÓN] |
| Tomcat | [VERSIÓN] (9 o 10.1) |
| Java | [VERSIÓN] (`java -version`) |
| Ruta de Tomcat (`CATALINA_HOME`) | `/opt/tomcat` |

> Si Tomcat se instaló con `apt` (por ejemplo, `tomcat10`), la configuración está en `/etc/tomcat10/`, el Manager requiere el paquete `tomcat10-admin` (en `/usr/share/tomcat10-admin/manager/`) y el servicio se llama `tomcat10`.

Antes de cambiar nada, se hace una copia de seguridad:

```bash
sudo cp -r /opt/tomcat/conf /opt/tomcat/conf.bak
```

## 2. Roles y usuarios (`tomcat-users.xml`)

```bash
sudo nano /opt/tomcat/conf/tomcat-users.xml
```

Dentro de `<tomcat-users>` se añade:

```xml
<role rolename="manager-gui"/>
<role rolename="manager-status"/>

<user username="admin" password="CAMBIA_ESTA_CLAVE" roles="manager-gui"/>
<user username="monitor" password="CAMBIA_ESTA_OTRA" roles="manager-status"/>
```

| Rol | Permite |
|---|---|
| `manager-gui` | Usar la interfaz web del Manager |
| `manager-status` | Ver solo la página de estado |
| `manager-script` | Usar la interfaz de texto (no se asigna, no hace falta) |

Se aplica el principio de mínimo privilegio: cada usuario tiene solo el rol que necesita.

📷 **[CAPTURA 1: tomcat-users.xml con las contraseñas ocultas]**

## 3. Restringir el acceso al Manager

```bash
sudo nano /opt/tomcat/webapps/manager/META-INF/context.xml
```

Dentro de `<Context>` se deja esta válvula, sustituyendo la que hubiera de tipo `RemoteAddrValve` o `RemoteCIDRValve`:

```xml
<Valve className="org.apache.catalina.valves.RemoteCIDRValve"
       allow="127.0.0.0/8,::1/128" />
```

Así solo se puede entrar desde el propio servidor. Para entrar desde el equipo anfitrión se añade su IP, por ejemplo `,192.168.1.50/32`. Cualquier otra IP recibe un error **403**.

Además, para obligar a usar HTTPS, en `/opt/tomcat/webapps/manager/WEB-INF/web.xml` se añade dentro de **cada** bloque `<security-constraint>`:

```xml
<user-data-constraint>
    <transport-guarantee>CONFIDENTIAL</transport-guarantee>
</user-data-constraint>
```

📷 **[CAPTURA 2: context.xml del Manager]**

## 4. HTTPS con keystore y conector SSL

### 4.1 Crear el keystore

```bash
sudo keytool -genkeypair -alias tomcat -keyalg RSA -keysize 2048 -validity 365 \
  -storetype PKCS12 -keystore /opt/tomcat/conf/keystore.p12 \
  -dname "CN=localhost, OU=DAW, O=Instituto, C=ES" \
  -ext "SAN=dns:localhost,ip:127.0.0.1"
```

`keytool` pide una contraseña. Después se protege el fichero (se supone que Tomcat se ejecuta con el usuario `tomcat`):

```bash
sudo chown tomcat:tomcat /opt/tomcat/conf/keystore.p12
sudo chmod 640 /opt/tomcat/conf/keystore.p12
```

📷 **[CAPTURA 3: creación del keystore]**

### 4.2 Configurar el conector en `server.xml`

Dentro de `<Service name="Catalina">`:

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="150" SSLEnabled="true" scheme="https" secure="true">
    <SSLHostConfig>
        <Certificate certificateKeystoreFile="conf/keystore.p12"
                     certificateKeystorePassword="CLAVE_DEL_KEYSTORE"
                     certificateKeystoreType="PKCS12"
                     type="RSA" />
    </SSLHostConfig>
</Connector>
```

El conector del puerto 8080 debe tener `redirectPort="8443"`.

Se reinicia Tomcat y se comprueba que escucha en los dos puertos:

```bash
sudo systemctl restart tomcat
sudo ss -tlnp | grep -E '8080|8443'
```

📷 **[CAPTURA 4: puertos 8080 y 8443 a la escucha]**

## 5. Prueba de acceso autenticado

### 5.1 Desde el navegador

1. Abrir `https://localhost:8443/manager/html`.
2. Aceptar el aviso del certificado. Aparece porque es autofirmado, no lo ha emitido una autoridad de confianza.
3. Escribir el usuario `admin` y su contraseña.
4. Comprobar que se muestra el panel del Manager.

📷 **[CAPTURA 5: aviso del certificado]**
📷 **[CAPTURA 6: ventana de usuario y contraseña]**
📷 **[CAPTURA 7: panel del Manager tras autenticarse]**

### 5.2 Desde la terminal

```bash
# 1. Por HTTP: debe redirigir a HTTPS
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/manager/html

# 2. Sin credenciales
curl -k -s -o /dev/null -w "%{http_code}\n" https://localhost:8443/manager/html

# 3. Con contraseña incorrecta
curl -k -s -o /dev/null -w "%{http_code}\n" -u admin:mal https://localhost:8443/manager/html

# 4. Con credenciales correctas (pide la contraseña)
curl -k -s -o /dev/null -w "%{http_code}\n" -u admin https://localhost:8443/manager/html

# 5. Usuario sin el rol necesario
curl -k -s -o /dev/null -w "%{http_code}\n" -u monitor https://localhost:8443/manager/html
```

| Prueba | Código esperado | Código obtenido |
|---|---|---|
| HTTP sin cifrar | 302 | |
| Sin credenciales | 401 | |
| Contraseña incorrecta | 401 | |
| Usuario `admin` | 200 | |
| Usuario `monitor` | 403 | |

Para probar la restricción por IP se accede desde otro equipo no autorizado a `https://IP_DEL_SERVIDOR:8443/manager/html`: debe responder **403**.

Tomcat bloquea temporalmente un usuario tras varios intentos fallidos seguidos (`LockOutRealm`, por defecto 5 intentos y 5 minutos).

📷 **[CAPTURA 8: resultados de las pruebas]**

## 6. Security Manager (opcional, no activado)

El Security Manager de Java limita lo que puede hacer el código de las aplicaciones. En Tomcat 9 y 10.1 se activa arrancando con:

```bash
sudo -u tomcat /opt/tomcat/bin/catalina.sh start -security
```

No se ha activado porque Java lo marcó como obsoleto en la versión 17, deja de funcionar desde Java 24 y Tomcat 11 ya no lo admite.

## 7. Precauciones al subirlo a GitHub

- No subir contraseñas reales: usar valores de ejemplo en `tomcat-users.xml` y `server.xml`.
- No subir el keystore, que contiene la clave privada. Añadir al `.gitignore`:

```
*.p12
*.jks
```

## 8. Conclusión

El Manager queda protegido por varias capas: autenticación con roles, filtro por dirección IP y conexión cifrada con HTTPS. [AÑADE AQUÍ LO QUE OBSERVASTE EN TUS PRUEBAS O ALGÚN PROBLEMA QUE TUVISTE]
