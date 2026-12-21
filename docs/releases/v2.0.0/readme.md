# jarios-parent 2.0.0

Esta versión gestiona **Apache POI 6.0.0**, **MariaDB Connector/J 4.0.0** y **email-helper 6.4.0**. Actualiza también Jackson a 2.23.0 (Annotations 2.23), PostgreSQL JDBC a 42.7.15, Logback a 1.6.8 y jsoup a 1.24.1.

El Wrapper usa Maven 3.10.2. Los consumidores necesitan Java 21 y Maven 3.10.0 o posterior. El POM gestiona Spotless 3.12.0 con Google Java Format 1.36.1, Checkstyle 14.4.0, Enforcer 3.7.0, Build Helper 3.8.0 y Versions Maven Plugin 2.25.3.

## Actualización desde 1.0.x

1. Cambia la versión del padre a `2.0.0` y revisa las propiedades que el consumidor sobrescribe.
2. Comprueba las conexiones de MariaDB con TLS verificado. Connector/J 4 usa `sslMode=verify-full` por defecto. [Notas de Connector/J 4](https://mariadb.com/resources/blog/whats-new-in-mariadb-connector-j-4-0/)
3. Si el consumidor usa POI para leer fórmulas, comprueba los valores que devuelve. `DataFormatter.formatCellValue` sin evaluador devuelve el resultado guardado de la fórmula de forma predeterminada. [Historial de Apache POI](https://poi.apache.org/changes.html)
4. Ejecuta las pruebas del consumidor con Java 21. En el Excel oficial de órganos de contratación se comprobó que POI 5.5.1 y 6.0.0 producen la misma fecha y el mismo contenido de las filas.
