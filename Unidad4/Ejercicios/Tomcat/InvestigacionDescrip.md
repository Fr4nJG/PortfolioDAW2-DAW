# Tomcat: Investigación y descripción


**Catalina**: contenedor de servlets. Se encarga de recibir las peticiones que llegan a través de los conectores (como Coyote).

**Coyote**: componente conector de Apache Tomcat, recibe las peticiones de red entrantes, las interpreta y las envía al motor de servlets (Catalina) para su procesamiento, devolviendo luego la respuesta al cliente.

**Jasper**: motor JSP de Apache Tomcat que compila páginas JavaServer Pages (JSP) en servlets para que el contenedor pueda ejecutarlas.

**Manager**: administra las aplicaciones web y el estado de la instancia en ejecución.

**Host Manager**: administra los hosts virtuales (dominios o configuraciones de Host) dentro de Tomcat.

### Estructura básica de directorios:
<li>bin: Contiene los scripts ejecutables para iniciar, detener y administrar el servidor (como startup.sh, shutdown.bat o catalina.sh), además de pequeños archivos .jar necesarios para el arranque inicial.

<li>conf: Almacena los archivos de configuración global del servidor. 

<li>webapps: Directorio de despliegue, se colocan los archivos .war o las carpetas de las aplicaciones web que el servidor publicará automáticamente.

<li>lib: Contiene las bibliotecas compartidas (archivos .jar) que están disponibles tanto para el núcleo del servidor como para todas las aplicaciones desplegadas.

<li>logs: Guarda los archivos de registro generados durante la ejecución.
