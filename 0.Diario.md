## Error de colocación de los diagramas
Como se detalla en el acta de la reunión del 10 de noviembre, detectamos un error en la ubicación de los diagramas de casos de uso y de clases. Para solucionarlo, decidimos adoptar el flujo de trabajo de Git Flow y crear una rama específica para realizar las correcciones necesarias. Esta rama contendrá los diagramas de análisis y los diagramas de clases de cada iteración, lo que nos permitirá hacer un merge con el resto del proyecto en el orden adecuado. Con esta estrategia, esperamos subsanar el error y asegurar que, al final del proyecto, contemos con toda la documentación requerida en su lugar correcto.

![image](https://github.com/user-attachments/assets/bfa82097-2cf6-4ad9-b9d2-90c3f54d7499)

## Error con el manejo de maven

Inicialmente no utilizamos Maven, ya que asumimos erróneamente que en la fase de implementación no era necesario gestionar el proyecto con esta herramienta. Este fue un error significativo que identificamos durante una clase en la que el profesor explicó cómo debía ser la estructura de un proyecto Maven. Fue entonces cuando nos dimos cuenta de la importancia de esta herramienta para estructurar adecuadamente el proyecto.

Posteriormente, en la reunión del 10 de noviembre, discutimos este problema y, tras consultar con el profesor, planteamos una solución. Coincidiendo con la necesidad de rehacer las iteraciones para corregir un error en la estructura cliente-servidor (tema que se detalla más adelante), decidimos aprovechar este punto de inflexión para implementar la estructura obligatoria basada en Maven. Creamos un proyecto Maven separado para el cliente y otro para el servidor, incorporando en cada uno los diferentes componentes correspondientes.

Al finalizar el proyecto, cada estructura Maven contendrá las implementaciones específicas para su respectivo rol (cliente o servidor).

## Estructura monolítica (errónea)
En un principio, no identificamos correctamente la estructura propuesta en el enunciado del proyecto, la cual seguía un modelo cliente-servidor, lo que llevó a que desarrolláramos una estructura monolítica. Este fue uno de los errores más significativos cometidos al inicio del proyecto, ya que la falta de separación entre cliente y servidor afectó a todo el sistema.

El 15 de noviembre, discutimos este problema en profundidad con el profesor, quien nos proporcionó valiosos consejos y aclaraciones sobre los requisitos del proyecto. En la reunión del 17 de noviembre, basándonos en estas recomendaciones, planteamos una solución para corregir el error. La solución consistió en rehacer la planificación, separando las estimaciones y tareas en dos bloques independientes: uno para el cliente y otro para el servidor, cada uno con sus respectivas iteraciones. A partir de estas nuevas estimaciones, y cumpliendo con los lineamientos acordados el 15 de noviembre, rediseñamos nuestra agenda para incorporar la estructura cliente-servidor.

Este cambio no solo afectó la planificación, sino que también implicó modificaciones en el flujo de trabajo. En el repositorio de GitHub, creamos dos nuevas ramas derivadas de la rama principal (main): una dedicada al cliente y otra al servidor. Esto nos permitió trabajar de forma organizada en cada uno de los roles, manteniendo las iteraciones separadas pero sincronizadas. Dentro de cada rama, estructuramos las iteraciones según las etapas del Proceso Unificado de Desarrollo (PUD), incluyendo requisitos, análisis, diseño, implementación y pruebas. Sin embargo, adoptamos un flujo de trabajo sin solapamiento entre iteraciones, es decir, no se avanzaba a la siguiente iteración hasta completar y validar la anterior.

Aunque ya teníamos diseñados varios casos de uso para las etapas iniciales, la transición a una estructura cliente-servidor nos obligó a ajustar y refinar los casos de uso para alinearlos con la nueva organización del sistema. 

El 24 de noviembre organizamos nuevamente el repositorio del proyecto, siguiendo la indicación del profesor de no eliminar ningún archivo previo. Para cumplir con esta directriz, agrupamos todo el trabajo anterior (aunque contenía errores) en una carpeta separada dentro del repositorio, permitiendo conservar un registro completo de la evolución del proyecto.

Tras completar esta reorganización, procedimos a crear las nuevas ramas para cliente y servidor, ajustándonos a la estructura cliente-servidor definida previamente. Antes de comenzar con la implementación, realizamos un breve análisis para asegurarnos de que la nueva estructura cumpliera con los requisitos del proyecto y estuviera correctamente configurada.

El 28 de noviembre, según lo planificado en la agenda, iniciamos el desarrollo bajo esta nueva estructura, trabajando de forma independiente en las ramas de cliente y servidor

## Error con el uso de diferentes archivos .vpp

Durante el desarrollo del proyecto, decidimos utilizar múltiples archivos .vpp para diseñar los casos de uso, diagramas de análisis y diagramas de clases. Sin embargo, esto resultó ser un error significativo. La fragmentación en varios archivos dificultaba la organización y el acceso a todos los elementos del diseño, además de no cumplir con el objetivo de entregar un único archivo que contuviera todo el trabajo realizado a lo largo del proyecto.

El 22 de noviembre, tras discutir este problema con el profesor, se tomó la decisión de unificar todo el diseño en un único archivo .vpp. Este archivo estará estructurado en carpetas que representen las diferentes fases del proyecto (requisitos, análisis y diseño) y las iteraciones implementadas. De esta forma, al finalizar el proyecto, el archivo contendrá una visión completa e integrada de todos los casos de uso y diagramas desarrollados.

Este cambio también nos ayudó a trabajar de manera más simple y organizada. Al usar un único archivo, evitamos problemas de tener varias versiones y errores al unir todo el diseño. Además, fue más fácil realizar cambios y actualizaciones, ya que todo estaba en un solo lugar. Al final, este archivo único nos permitirá entregar un trabajo bien estructurado y claro, que muestre todo lo que hicimos durante el proyecto.

## Error vpp incorrecto (it1-cliente-analisis)

En el commit realizado el 5 de diciembre, en la sección de análisis de la iteración 1 del cliente, se subió por error un archivo VPP que no correspondía. Al iniciar la fase de diseño, se identificó este error y se procedió a corregirlo. Para evitar confusiones, se eliminó el archivo erróneo mediante un revert ([de2cb0b](https://github.com/aadriii03/-ISO24-ISO2-B04/pull/100/commits/de2cb0b4651d96fd3cf3ebacf59d2ff491e43062). Esto permite mantener un historial claro de las acciones realizadas, documentando el error y su corrección. Posteriormente se realizó un nuevo commit ([501c4b4](https://github.com/aadriii03/-ISO24-ISO2-B04/pull/100/commits/501c4b49b85dc91afebae307936e4d87485c21ae)) que incluye el archivo correcto. Esto garantiza que el equipo de diseño disponga del material adecuado para avanzar con el proyecto.
Esta forma de solucionar un error como es equivocarse de archivo asegura la integridad del historial de versiones y la continuidad del flujo de trabajo del equipo. Cabe destacar que el archivo no ha sido modificado, lo cual se puede comprobar comparando la planificación del proyecto y las especificaciones del archivo vpp de la parte de análisis. 