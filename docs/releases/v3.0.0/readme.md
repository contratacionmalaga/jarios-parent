# jarios-parent 3.0.0

## Cambio incompatible

A partir de esta versión, las aplicaciones eligen las versiones de sus bibliotecas `local.jarios`. Se retiran cuatro entradas de `dependencyManagement` y las propiedades correspondientes. El parent conserva las versiones de las 36 dependencias externas y los 21 plugins de 2.0.1. Continúa requiriendo Java 21 y Maven 3.10.0 o posterior. El wrapper proporciona Maven 3.10.3.

Los proyectos que mantienen su parent actual siguen resolviendo las mismas versiones. Solo requieren cambios al adoptar 3.0.0 si dependían de estas entradas o propiedades.

| Artefacto | Propiedad retirada | Versión predeterminada en 2.0.1 |
|---|---|---|
| `local.jarios:email-helper` | `email-helper.version` | 6.4.0 |
| `local.jarios:encrypt-helper` | `encrypt-helper.version` | 7.1.0 |
| `local.jarios:properties-helper` | `property-helper.version` | 6.1.0 |
| `local.jarios:version-helper` | `version-helper.version` | 6.2.0 |

## Impacto en los proyectos revisados

- **Dos importadores requieren cambios.** `import_from_gc` e `import_from_opendata` declaran los cuatro helpers sin versión. Cambiar únicamente el parent produce cuatro errores de versión ausente en cada POM.
- **Los cuatro helpers pueden seguir heredando del parent.** Ninguno necesita las entradas retiradas. Para compilar con 3.0.0, los wrappers de `encrypt-helper`, `properties-helper` y `version-helper` deben pasar de Maven 3.9.16 a una versión compatible, o se debe utilizar una instalación externa de Maven 3.10.0 o posterior. Este mínimo se introdujo en la serie 2.x.
- Los POM revisados de `import_from_meta4`, `import_from_excels`, `ImportFromOpenData` y `PruebaHibernateHikari` no heredan de este parent.

## Migración de los importadores

1. Ejecuta `./mvnw help:effective-pom` antes de cambiar el parent. Anota las versiones de las cuatro dependencias y localiza las propiedades que ya están definidas en el consumidor.
2. En cada dependencia añade `<version>` con el valor anterior o una referencia a una propiedad local. Mantén las versiones actuales durante la migración para poder comprobar por separado las actualizaciones de bibliotecas.
3. Cambia la versión del parent a `3.0.0`. Ejecuta `./mvnw dependency:tree -Dincludes=local.jarios` y `./mvnw clean verify`. El consumidor debe conservar acceso a los repositorios de los paquetes que utilice.

Ejemplo para una aplicación que ya declara `property-helper.version` en su propio POM.

```xml
<dependency>
    <groupId>local.jarios</groupId>
    <artifactId>properties-helper</artifactId>
    <version>${property-helper.version}</version>
</dependency>
```

En las ramas predeterminadas de GitHub revisadas, ambos importadores ya definían las cuatro propiedades. Bastó con referenciarlas en las dependencias para conservar `email-helper` 6.2.0, `encrypt-helper` 7.1.0, `properties-helper` 6.1.0 y `version-helper` 6.2.0.

En las copias locales más recientes, `import-from-gc` 6.4.0 definía tres propiedades y heredaba la versión de `email-helper`. `import-from-opendata` 8.8.0 heredaba las cuatro versiones. Ambas copias resolvían `email-helper` 6.4.0 y las mismas versiones de los otros tres helpers que las ramas de GitHub.

## Validación

El parent pasó `-Pquality clean verify` con Java 21 y Maven 3.10.3. El inventario del README coincide con el POM. Dependency-Check se ejecutó sobre el parent sin dependencias directas. Cada aplicación debe analizar su propio árbol.

Se compararon los POM efectivos de ambos importadores antes y después de migrar copias de los proyectos locales y de los POM de GitHub. Las versiones de los cuatro helpers se conservaron en cada caso.

Las seis copias locales pasaron `clean verify` con Java 21 y Maven 3.10.3. Se usó MariaDB 11.4 en contenedores temporales para los importadores. Las pruebas de los helpers solo requirieron cambiar la referencia al parent y usar una versión de Maven compatible.

| Proyecto | Versión local | Pruebas superadas |
|---|---|---:|
| `email-helper` | 6.5.0 | 20 |
| `encrypt-helper` | 7.1.0 | 14 |
| `properties-helper` | 6.1.0 | 14 |
| `version-helper` | 6.2.0 | 10 |
| `import-from-gc` | 6.4.0 | 37 |
| `import-from-opendata` | 8.8.0 | 130 |
| **Total** | | **225** |
