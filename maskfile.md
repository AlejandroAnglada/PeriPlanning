# Tareas de PeriPlanning

Fichero que recoge las diferentes tareas que se pueden ejecutar en el proyecto. Se ejecutan usando `mask <tarea>`.

## install

> Descarga y compila las dependencias del proyecto declaradas en el fichero Cargo.toml, encontrado en la raíz del proyecto.

```bash
cargo build
```

## test

> Ejecuta los tests declarados en el proyecto.

**OPTIONS**
* verbose
    * flags: -v --verbose
    * desc: Salida más descriptiva; muestra la salida estándar de los tests.

```bash
if [[ "$verbose" == "true" ]]; then
    echo "Ejecutando tests con salida verbose..."
    cargo test -- --nocapture
else
    cargo test
fi
```

## check

> Comprueba la sintaxis de los ficheros fuente del proyecto.

```bash
cargo check
```
