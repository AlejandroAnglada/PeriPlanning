# Elección de ``task runner``

Se ha optado por usar ``mask`` debido a su velocidad de instalación\*, y a su facilidad para documentar al ser un fichero ``markdown`` compatible con documentación de flags, uso, etc.

\*La velocidad de instalación viene dada en función de si se elige instalarlo compilándolo (es una opción viable, pues el proyecto usa ``Cargo`` y ``mask`` está hecho en ``Rust``), lo que es muy lento (véase tabla comparativa y capturas más adelante), o instalándolo a partir del binario de ``releases``.

## Comparativa

Se toma como referencia la alternativa más similar a ``mask``, es decir, ``just``. Además, se ejecutarán todas estas instalaciones en un contenedor ``Docker``, usando el ``release`` del ``Dockerfile`` oficial de [``Rust``](https://hub.docker.com/_/rust). Se considerará como tiempo de instalación la media de 3 ejecuciones más su desviación típica, usando ``hyperfine``.

| Herramienta | Tipo de instalación | Tiempo de instalación |
|     ---     |         ---         |          ---          |
| ``mask``    | Compilado           |   13.502 +- 1.021 s   |
| ``mask``    | Binario             |    1.154 +- 0.262 s   |
| ``just``    | Compilado           |   87.442 +- 0.609 s   |
| ``just``    | Binario             |    6.589 +- 4.582 s   |

![Pruebas de benchmarking](/Media/Fotos/3_1_benchmarking.png)

Se ve que incluso en la comparativa más eficiente (ambos binarios), ``mask`` es alrededor de 6 veces más rápido de instalar que ``just`` (su competencia más semejante).

# Elección y comprobación de gestor de ``build`` y de dependencias

La opción estándar para ``Rust`` para el gestor de ``build`` coincide con la del gestor de dependencias, que es ``Cargo``, luego sólo resta comprobar que las tareas ``cargo check`` y ``cargo test`` funcionan.

![Ejecución de cargo check y cargo test](/Media/Fotos/3_2_cargo.png)
