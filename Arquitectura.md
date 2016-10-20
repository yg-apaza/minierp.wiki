Todos los paquetes deben estar bajo la estructura org.epis.minierp.*
Cada capa está representada por un paquete y contiene 4 modulos (subpaquetes), excepto security, model y util:

- compras
- contabilidad
- perifericos
- ventas
- general:  Para el login y registro de usuarios

## JSP (JavaServer Pages)

Para crear dinamicamente páginas HTML, están dentro de la carpeta WEB-INF para impedir el acceso directo.
Solo la página de login.jsp y error.jsp estan disponibles para acceso directo. Las demás paginas deben accederse por medio de los servlets.
En WEB-INF/tags está el archivo template.tag, que debe ser una plantilla para la creación de todos los JSP, porque contiene la cabecera y el pie de página.
template.tag tiene dos atributos que pueden ser modificados: 'titulo' que debe ser una etiqueta HTML tipo title dependiendo de la página y 'contenido' para agregar contenido en el body

## Controller

org.epis.minierp.controller.*

Servlets que interactuan directamente con los JSP. Todos los servlets deben estar registrados en el archivo WEB-INF/web.xml

## Business

org.epis.minierp.business.*

Capa de la Lógica del Negocio

## DAO (Data Access Object)

org.epis.minierp.dao.*

Clases encargadas de acceder a datos almacenados. Utilizan HibernateUtil (abrir una sesión en la base de datos), clases de la capa model y en algunos casos clases de la capa DTO.

## Model

org.epis.minierp.model.*

Refleja una entidad de la base de datos mapeada como objeto, deben estar registradas en el archivo hibernate.cfg.xml. Los atributos de las clases de esta capa deben ser los mismos que en la base de datos. Todas las clases deben tener 'implements Serializable' para poder funcionar.

## Security

org.epis.minierp.security.*

Aqui están los filtros para impedir el acceso de usuarios no autorizados

- La unica ruta libre es: /
- Las rutas protegidas por el login son: /secured/* (LoginFilter)
- Las rutas protegidas para el usuario 'Vendedor' es: /secured/ventas/* (VentasFilter)
- Las rutas protegidas para el usuario 'Comprador' es: /secured/compras/* (ComprasFilter)
- Las rutas protegidas para el usuario 'Contador' es: /secured/contabilidad/* (ContabilidadFilter)
- Las rutas protegidas para el usuario 'Administrador' es: /secured/general/* (GeneralFilter)

Considerar esto al momento de mapear los servlets con las rutas en el archivo WEB-INF/web.xml, cualquier ruta fuera de /secured, podrá ser accedida sin necesidad de login.
El modulo de periféricos se encuentra dentro de la ruta /secured/perifericos/*, solo está protegido por el login, cualquier otro tipo de usuario puede acceder a este modulo.

Existe un filtro especial aplicado a cualquier ruta: HibernateSessionRequestFilter, se encarga de abrir una sesión con la base de datos y luego de ejecutar la llamada al servlet, cierra la sesión. No restringe el acceso a ninguna ruta en especial.

## Util

org.epis.minierp.util.*

Contiene las clases de conexion a la base de datos. HibernateUtil es para la conexion con Hibernate (asociado con hibernate.cfg.xml), mientras que DbUtil para la conexión normal con el JDBC (asociado con db.properties).