# Elección de ``task runner``

Se ha optado por usar ``mask`` por varios motivos.
1. **Velocidad de instalación.** ``mask`` está implementado en Rust, por lo que hay dos vías de instalación. La primera es por Cargo, que es excesivamente lenta pues se debe compilar el ejecutable. La segunda es instalándolo diretamente desde un binario en ``releases``, lo que es extremadamente rápido (<= 2s instalación), porque no arrastra ni compila dependencias.
2. **Coordinación entre documentación y tareas.** Si se actualiza, por ejemplo, un flag, modificando el fichero ``maskfile.md`` se logra actualizar tanto la documentación como la funcionalidad de la tarea pertinente.
3. **Facilidad de documentación.** Se pueden añadir para cada tarea:
    1. Descripción de funcionalidad de la tarea, que se puede mostrar con ``mask --help`` que muestra todas las tareas definidas en ``maskfile.md``.
    2. Flags de ejecución.
    3. Títulos y terminología Markdown que permiten lectura natural, lo que hace que sea mucho más fácil acoplarse al proyecto para los "newcomers".
4. **Versatilidad en elección de lenguaje de scripting.** Permite usar una gran variedad de lenguajes de scripting para definir las tareas, como Python, Ruby, Bash, Lua, PHP, Node.js, PowerShell, y Swift.
