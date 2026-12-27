# jarios-parent 3.1.0

Esta versión actualiza `google.java.format.version` de **1.36.1** a **2.0.0**. Mantiene Spotless 3.12.0, Java 21 y Maven 3.10.0 como mínimo. Las versiones de las dependencias de las aplicaciones se mantienen.

## Impacto en los consumidores

El nuevo formateador cambia la distribución de las lambdas y la sangría de los bloques de texto. La limpieza automática también puede quitar puntos y coma redundantes y paréntesis de anotaciones vacías o lambdas con un único parámetro sin tipo explícito. Consulta las [notas de Google Java Format 2.0.0](https://github.com/google/google-java-format/releases/tag/v2.0.0).

## Adopción

1. Actualiza la versión del parent a `local.jarios:jarios-parent:3.1.0`. Si el consumidor redefine `google.java.format.version`, elimina esa redefinición para heredar la nueva versión.
2. Ejecuta `./mvnw -Pquality spotless:apply` y revisa el resultado con `git diff`. Guarda los cambios de formato en un commit independiente.
3. Ejecuta `./mvnw clean verify -Pquality`. En Windows utiliza `.\mvnw.cmd` en lugar de `./mvnw`.

## Verificación local

El parent superó `clean install -Pquality` con Java 21 y Maven 3.10.3. Se probó la herencia de 3.1.0 en copias de los seis proyectos. Spotless reformateó 41 de los 330 archivos Java. Los seis consumidores superaron Spotless, Checkstyle y SpotBugs. En `import-from-opendata` se repitió la verificación excluyendo las seis clases de integración afectadas por el problema de conexión a MariaDB.

| Consumidor | Archivos reformateados | Pruebas superadas |
|---|---:|---:|
| email-helper 6.6.1 | 4 | 20 |
| encrypt-helper 7.2.1 | 0 | 14 |
| properties-helper 6.2.1 | 2 | 14 |
| version-helper 6.3.1 | 0 | 10 |
| import-from-gc 6.4.1 | 2 | 36 |
| import-from-opendata 8.8.1 | 33 | 103 |

Queda pendiente la validación completa con MariaDB. En `import-from-gc` se omitieron tres pruebas porque Docker no estaba disponible. En `import-from-opendata` fallaron 26 pruebas de integración porque el conector rechazó el certificado autofirmado del servidor de pruebas. Para repetirlas, configura la confianza en el certificado en la JVM de pruebas y ejecuta la verificación sin exclusiones.
