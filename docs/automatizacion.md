# Elección de gestor de ``build`` y de dependencias.

El estándar en ``Rust`` es ``Cargo``, tanto para compilar código como para gestionar librerías de dependencias. Aunque hay alternativas de gestores de ``build``, ``Cargo`` es el único gestor de dependencias y como ya se ha comentado funciona también como gestor de ``build``, luego es el elegido para ambas responsabilidades.

# Elección de ``task runner``

Los criterios principales de elección de ``task runner`` son:
1. Un tiempo de instalación veloz.
2. Un tiempo de ``check`` aceptable.
3. Que sea una herramienta que esté aún en mantenimiento.

## Comparativa

Se tomarán cinco herramientas para hacer la comparativa: ``mask``, ``just``, ``task`` y ``cargo make``.

| Herramienta             | Tiempo de instalación             |
|      ---                |          ---                      |
| ``mask``                | 1.141 s ±  0.366 s                |
| ``just``                | 1.321 s ±  0.654 s                |
| ``task``                | 2.439 s ±  1.268 s                |
| ``cargo make``          | 2.463 s ±  1.437 s                |
| ``make``                | 0 s (viene por defecto instalado) |

Estos tiempos se han obtenido ejecutando instalaciones limpias en un contenedor ``Docker`` con ``hyperfine``, para garantizar que las pruebas se hacen en un entorno justo
![Tiempos de instalación](/Media/Fotos/3_1_benchmarking.png)

En la misma máquina se comprueba el tiempo de ``check`` y ``test``, para garantizar la repetibilidad de las mediciones tomadas, y simular un entorno CI parecido al de las actions de GitHub, donde estas tareas se ejecutarán posteriormente.

| Herramienta    | Tiempo de ``check`` |
|      ---       |         ---         |
| ``mask``       | 57.9 ms ±   3.2 ms  |
| ``just``       | 57.7 ms ±   1.1 ms  |
| ``task``       | 120.6 ms ±   3.1 ms |
| ``cargo make`` | 280.2 ms ±  76.8 ms |
| ``make``       | 41.9 ms ± 3.5 ms    |

![Tiempos de ejecución de check](/Media/Fotos/3_3_check.png)

Basándonos en estas métricas, se obtiene que la herramienta con mayor velocidad de instalación ha sido ``mask``, lo que se alinea con los requerimientos de CI de la asignatura.

Con respecto a los tiempos de ejecución de ``check`` y ``test``, ``mask`` no es la herramienta más veloz (siendo la tercera en ``check`` y la segunda en ``test``, ambas por detrás de ``make`` añadido como marco de referencia al venir instalado en la imagen), pero el grosor del tiempo en las pruebas es de la instalación, que requiere de segundos en todos los casos, mientras que los ``check`` y ``test`` son milisegundos con todas las herramientas.

Por ello, se decide escoger ``mask`` como ``task runner`` de este proyecto. Además, permite integrar documentación y tareas en un sólo fichero, lo que reduce al mínimo la posibilidad de aparición de discrepancias entre las tareas y su documentación.
