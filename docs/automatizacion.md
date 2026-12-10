# Elección de gestor de ``build`` y de dependencias.

El estándar en ``Rust`` es ``Cargo`` para ambas. Buscando alternativas, se han encontrado las siguientes:
1. Bazel. Está recomendado para entornos de un sólo repositorio muy grande. Ofrece las mismas funcionalidades que ``Cargo``, con la desventaja de tener que hacer un fichero de configuración.
2. Meson. Muy poco recomendada, pues aunque permite integración de C y C++ en el código, no pueden hacer uso de ``crates`` por sí mismos, y no funcionan como gestor de dependencias.

De entre todas estas opciones, ninguna sustituye a ``Cargo`` porque al ser el estándar en ``Rust``, ofrece mantenimiento activo constante, fricción 0 con librerías de Rust, y lo más importante: **se garantiza compatibilidad inmediata con todas las herramientas que se quieran usar**.

# Elección de ``task runner``

Los criterios principales de elección de ``task runner`` son:
1. Un tiempo de instalación veloz.
2. Un tiempo de ``check`` y ``test`` aceptables.
3. Que sea una herramienta que esté aún en mantenimiento.

## Comparativa


