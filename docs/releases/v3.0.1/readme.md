# jarios-parent 3.0.1

Esta versión centraliza cinco actualizaciones. Mantiene Java 21, Maven 3.10.0 como mínimo y Maven Wrapper con Maven 3.10.3.

| Componente | 3.0.0 | 3.0.1 | Propiedad heredada |
|---|---|---|---|
| Build Helper Maven Plugin | 3.8.0 | 3.9.0 | `build.helper.maven.plugin.version` |
| Versions Maven Plugin | 2.25.3 | 2.26.0 | `versions.maven.plugin.version` |
| Checkstyle | 14.4.0 | 14.5.0 | `checkstyle.version` |
| Logback Classic | 1.6.8 | 1.6.10 | `logback.version` |
| JAXB Runtime | 4.0.9 | 4.0.10 | `jaxb.runtime.version` |

## Adopción

Apunta el parent a `local.jarios:jarios-parent:3.0.1` y elimina las propiedades locales que repitan los valores de la tabla. Conserva las versiones explícitas de los cuatro helpers, como se indica en la [guía de 3.0.0](https://github.com/contratacionmalaga/jarios-parent/blob/v3.0.0/docs/releases/v3.0.0/readme.md).

## Verificación

Las cinco actualizaciones se probaron juntas con Java 21 y Maven 3.10.3. El parent y email-helper superaron `clean verify -Pquality`. Las 20 pruebas de email-helper usan envíos simulados. Un consumidor temporal comprobó la escritura y lectura de XML con JAXB, la integración de Logback con SLF4J y la ejecución de los plugins Build Helper y Versions.
