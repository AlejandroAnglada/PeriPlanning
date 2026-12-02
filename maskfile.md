# Tareas de PeriPlanning

Fichero que recoge las diferentes tareas que se pueden ejecutar en el proyecto. Se ejecutan usando `mask <tarea>`.

## install

> Descarga las dependencias del proyecto declaradas en el fichero Cargo.toml, encontrado en la raíz del proyecto.

```bash
if [[ "\$verbose" == "true" ]]; then
    echo "Descargando y compilando dependencias del proyecto..."
fi

cargo build

if [[ "\$verbose" == "true" ]]; then
    echo "Dependencias descargadas y compiladas."
fi
```

## test

> Ejecuta los tests declarados en el proyecto.

```bash
if [[ "\$verbose" == "true" ]]; then
    echo "Ejecutando tests con salida verbose..."
    cargo test -- --nocapture
else
    cargo test
fi
```

## check

> Comprueba la sintaxis de los ficheros fuente del proyecto.

```bash
if [[ "\$verbose" == "true" ]]; then
    echo "Compilando ficheros fuente..."
fi
cargo check
```
