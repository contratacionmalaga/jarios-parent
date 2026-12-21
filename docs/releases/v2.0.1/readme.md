# jarios-parent 2.0.1

Esta versión de mantenimiento integra siete actualizaciones de Dependabot. Los requisitos siguen siendo Java 21 y Maven 3.10.0 o posterior.

| Componente | 2.0.0 | 2.0.1 | PR |
|---|---|---|---|
| Hibernate Core e HikariCP | 7.4.17.Final | 7.4.18.Final | [#8](https://github.com/contratacionmalaga/jarios-parent/pull/8) |
| Maven Surefire y Failsafe | 3.6.1 | 3.7.0 | [#9](https://github.com/contratacionmalaga/jarios-parent/pull/9) |
| Jakarta XML Binding API | 4.0.5 | 4.0.6 | [#11](https://github.com/contratacionmalaga/jarios-parent/pull/11) |
| Maven distribuido por el Wrapper | 3.10.2 | 3.10.3 | [#12](https://github.com/contratacionmalaga/jarios-parent/pull/12) |
| OWASP Dependency Check | 13.0.0 | 13.1.0 | [#15](https://github.com/contratacionmalaga/jarios-parent/pull/15) |
| Apache POI y POI OOXML | 6.0.0 | 6.0.1 | [#16](https://github.com/contratacionmalaga/jarios-parent/pull/16) |
| Jackson Core, Databind y JSR310 | 2.23.0 | 2.23.1 | [#17](https://github.com/contratacionmalaga/jarios-parent/pull/17) |

Se conservan Jackson Annotations 2.23, MariaDB Connector/J 4.0.0 y Build Helper 3.8.0.

## Actualización de consumidores

1. Cambia la versión de `local.jarios:jarios-parent` a `2.0.1` en la sección `<parent>` del POM.
2. Revisa las versiones que el proyecto sobrescribe. Cada consumidor mantiene su propio Maven Wrapper.
3. Ejecuta `./mvnw clean verify` con Java 21 y los servicios de pruebas del proyecto.

Si partes de la serie 1.0.x, revisa también las [notas de migración a 2.0.0](https://github.com/contratacionmalaga/jarios-parent/releases/tag/v2.0.0) sobre MariaDB y POI.

## Validación

El POM pasó `-Pquality verify` con Java 21 y Maven 3.10.3. Se contrastaron las 40 dependencias y los 21 plugins del inventario con el POM.

Se ejecutó `clean verify` sobre copias de los importadores con el padre 2.0.1, Java 21, Maven 3.10.2 y MariaDB 11.4. Las 167 pruebas pasaron sin errores ni omisiones.

| Consumidor | Versión local | Pruebas superadas |
|---|---|---:|
| `import_from_gc` | 6.4.0 | 37 |
| `import_from_opendata` | 8.8.0 | 130 |
