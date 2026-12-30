# jarios-parent 3.1.1

El padre gestiona Okio 3.19.0, H2 2.6.260 y Java UUID Generator 5.2.1. Actualiza Maven Enforcer a 3.8.0 y Maven Source a 3.5.0. Se mantienen Java 21 y la distribución de Maven 3.10.3.

Los lanzadores oficiales del Wrapper 3.4.0 usan el modo `only-script`. La primera instalación de Maven requiere un JDK con `javac`. En Windows se necesita PowerShell. Retira cualquier JAR local de un Wrapper anterior antes de arrancar.

En pruebas aisladas de OpenData, H2 2.6.260 reabrió índices de prueba de 2.4.240 y 2.5.252 y conservó el histórico.
