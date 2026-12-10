# Elección de gestor de ``build`` y de dependencias.

El estándar en ``Rust`` es ``Cargo``, tanto para compilar código como para gestionar librerías de dependencias. Sin embargo se pueden evaluar algunas alternativas:

1. **Bazel**. Está recomendado en repositorios únicos grandes y con varios lenguajes de programación. No se trata de una alternativa directa a Cargo para los flujos de Rust, sino que se requieren mantener definiciones de targets y se apoya en ficheros ``Cargo.toml`` para incluir dependencias externas.
2. **Meson**. Resulta útil cuando el proyecto incluye una mezcla entre código C, C++ y Rust. Aunque posee soporte para Rust, no logra gestionar los crates de la misma forma que Cargo, y requiere de pasos extra para lograr gestionar las dependencias de Rust.

En conclusión, Cargo es la mejor elección de gestor de dependencias para la mayoría de proyectos de cara al flujo CI/CD, y sólo se justifica la elección de otros gestores bajo condiciones específicas. Por ende, se elige Cargo como gestor de ``build`` y de dependencias.

# Elección de ``task runner``

Los criterios principales de elección de ``task runner`` son:
1. Un tamaño de fichero binario menor.
2. Un tiempo de instalación veloz.
3. Un tiempo de ``check`` y ``test`` aceptables.
4. Que sea una herramienta que esté aún en mantenimiento.

## Comparativa

Se tomarán cuatro herramientas para hacer la comparativa: ``mask``, ``just``, ``task`` y ``cargo make``.

| Herramienta    | Tamaño del binario|
| ---            | ---               |
| ``mask``       | 1.7M              |
| ``just``       | 6.2M              |
| ``task``       | 55M               |
| ``cargo make`` | 12M               |

![Tamaños del binario](/Media/Fotos/3_5_tamano.png)

Se ve que el binario más liviano es el de ``mask``.

| Herramienta             | Tiempo de instalación |
|      ---                |          ---          |
| ``mask``                | 1.141 s ±  0.366 s    |
| ``just``                | 1.321 s ±  0.654 s    |
| ``task``                | 2.439 s ±  1.268 s    |
| ``cargo make``          | 2.463 s ±  1.437 s    |

Estos tiempos se han obtenido ejecutando instalaciones limpias en un contenedor ``Docker`` con ``hyperfine``.

![Tiempos de instalación](/Media/Fotos/3_1_benchmarking.png)

En la misma máquina se comprueba el tiempo de ``check`` y ``test``:

| Herramienta    | Tiempo de ``check`` | Tiempo de ``test``   |
|      ---       |         ---         |           ---        |
| ``mask``       | 57.9 ms ±   3.2 ms  | 108.1 ms ±   0.9 ms  |
| ``just``       | 57.7 ms ±   1.1 ms  | 112.1 ms ±   1.4 ms  |
| ``task``       | 120.6 ms ±   3.1 ms | 133.0 ms ±  27.2 ms  |
| ``cargo make`` | 280.2 ms ±  76.8 ms | 174.5 ms ±   1.9 ms  |

![Tiempos de ejecución de check](/Media/Fotos/3_3_check.png)
![Tiempos de ejecución de test](/Media/Fotos/3_4_test.png)

Basándonos en estas métricas, se obtiene que la herramienta con mayor velocidad de instalación y menor tamaño de binario (que concluye en menor tiempo de bajada) ha sido ``mask``, lo que se alinea con los requerimientos de CI de la asignatura.

Con respecto a los tiempos de ejecución de ``check`` y ``test``, ``mask`` no es la herramienta más veloz (siendo la tercera en ``check`` y la segunda en ``test``, ambas por detrás de ``make`` añadido como marco de referencia al venir instalado en la imagen), pero el grosor del tiempo en las pruebas es de la instalación, que requiere de segundos en todos los casos, mientras que los ``check`` y ``test`` son milisegundos con todas las herramientas.

Por ello, se decide escoger ``mask`` como ``task runner`` de este proyecto. Además, permite integrar documentación y tareas en un sólo fichero, lo que reduce al mínimo la posibilidad de aparición de discrepancias entre las tareas y su documentación.
