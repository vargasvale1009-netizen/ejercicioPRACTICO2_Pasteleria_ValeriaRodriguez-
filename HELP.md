# Getting Started

## Dulce Antojo

Aplicación Spring Boot para catálogo y pedidos de la pastelería. Por defecto utiliza
una base H2 persistente en `./data/dulceantojo`, crea las tablas JPA y carga los
roles `ADMIN` y `CLIENTE`, una categoría de muestra y la promoción “Caja de brownies”.

### Ejecutar

Desde la carpeta del proyecto:

```powershell
mvn spring-boot:run
```

También se puede iniciar desde el IDE ejecutando `Caso2Application`. La página está
disponible en `http://localhost:8087`.

El horario, la ubicación y las especialidades de la portada se editan en
**Administración → Parámetros del negocio**. La ilustración de la repostería se
sirve localmente dentro de un `iframe`, sin depender de un servicio externo.

Para usar MySQL, configura `DB_URL`, `DB_USER` y `DB_PASSWORD` antes de iniciar. Por
ejemplo, `DB_URL=jdbc:mysql://localhost:3306/dulce_antojo`. Hibernate actualiza el
esquema con `spring.jpa.hibernate.ddl-auto=update`; para producción conviene cambiar
esta estrategia por migraciones versionadas.

### Cuenta administradora y correo de activación

Las cuentas nuevas se asignan al rol `CLIENTE` y permanecen inactivas hasta usar el
enlace enviado por correo. Configura `MAIL_HOST`, `MAIL_PORT`, `MAIL_USUARIO`,
`MAIL_CLAVE`, `MAIL_SMTP_AUTH` y `MAIL_STARTTLS` para el servidor SMTP.
`MAIL_USUARIO` y `MAIL_CLAVE` contienen las credenciales SMTP. El enlace usa
`APP_PUBLIC_BASE_URL`, que debe apuntar a la dirección pública de la aplicación.

Para crear el primer administrador de forma segura, inicia la aplicación con
`APP_ADMIN_EMAIL` y `APP_ADMIN_PASSWORD` definidos en el entorno. La contraseña se
guarda cifrada con BCrypt. Si ya hay un usuario con ese correo, el arranque no
modifica su cuenta. Después de crear el administrador, elimina esas variables de
entorno.

El carrito requiere rol `CLIENTE`; las pantallas de administración requieren rol
`ADMIN`. Las consultas de postres son públicas y el reporte de ventas está restringido
a administración.

La aplicación organiza sus operaciones en repositorios, servicios (interfaces e
implementaciones) y controladores. Los controladores delegan las operaciones de
catálogo, administración, consultas, carrito y pedidos a sus servicios.

Las plantillas comparten el encabezado/navbar y el pie de página desde fragmentos
Thymeleaf; sus textos se centralizan en `messages.properties`.

El carrito se conserva en la sesión. Al confirmar un pedido se valida y bloquea el
stock dentro de una transacción; cada detalle guarda el precio de la compra. El
resumen aplica 5% de impuesto y 5% de envío sobre el subtotal, y esos importes quedan
guardados junto al pedido. Cada cliente consulta únicamente sus propios pedidos.

### Reference Documentation
For further reference, please consider the following sections:

* [Official Apache Maven documentation](https://maven.apache.org/guides/index.html)
* [Spring Boot Maven Plugin Reference Guide](https://docs.spring.io/spring-boot/4.2.0/maven-plugin)
* [Create an OCI image](https://docs.spring.io/spring-boot/4.2.0/maven-plugin/build-image.html)
* [Spring Boot DevTools](https://docs.spring.io/spring-boot/4.2.0/reference/using/devtools.html)
* [Spring Web](https://docs.spring.io/spring-boot/4.2.0/reference/web/servlet.html)
* [Thymeleaf](https://docs.spring.io/spring-boot/4.2.0/reference/web/servlet.html#web.servlet.spring-mvc.template-engines)
* [Spring Data JPA](https://docs.spring.io/spring-boot/4.2.0/reference/data/sql.html#data.sql.jpa-and-spring-data)

### Guides
The following guides illustrate how to use some features concretely:

* [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
* [Serving Web Content with Spring MVC](https://spring.io/guides/gs/serving-web-content/)
* [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)
* [Handling Form Submission](https://spring.io/guides/gs/handling-form-submission/)
* [Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
* [Accessing data with MySQL](https://spring.io/guides/gs/accessing-data-mysql/)

### Maven Parent overrides

Due to Maven's design, elements are inherited from the parent POM to the project POM.
While most of the inheritance is fine, it also inherits unwanted elements like `<license>` and `<developers>` from the parent.
To prevent this, the project POM contains empty overrides for these elements.
If you manually switch to a different parent and actually want the inheritance, you need to remove those overrides.

