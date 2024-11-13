La calidad es un aspecto muy importante para cualquier proyecto software, ya que es la adecuación del proyecto al uso (Fitness for use), es decir, determinará si el producto final cumple con las expectativas del usuario y si cuenta con seguridad y eficiencia. En el caso de nuestro proyecto, hemos tomado como referencia la norma la ISO 25010. A continuación, expondremos 5 características relacionadas con la calidad y el impacto que podrían tener en este proyecto.

### ADECUACIÓN FUNCIONAL
Con respecto a la adecuación funcional, prestaremos especial atención a la **corrección funcional**, la cuál se centra en que cada función implementada cumple exactamente con el propósito esperado. Si la corrección funcional es alta, el software se moldea las necesidades del usuario sin errores de funcionamiento. Esto hará que cliente esté satisfecho y ahorrará tener que repetir el trabajo, lo que disminuye tiempo y costos a largo plazo. Para garantizar la corrección funcional, es clave que involucremos a los usuarios en la fase de análisis de requisitos.

`Impacto en la Planificación`

**Incremento de Duración:** Añadir una fase para asegurar la corrección funcional puede alargar las iteraciones actuales. Esto implica asignar horas adicionales para que el equipo revise y corrija funciones. Especialmente en las últimas iteraciones, las fases de ajuste y prueba suelen ser críticas.

**Nuevas Tareas en el Diagrama de Gantt:** Para cubrir estas necesidades, habría que añadir tareas adicionales en el diagrama, relacionadas con pruebas y validaciones funcionales, lo que podría extender el cronograma por varias semanas, dependiendo de la complejidad de las correcciones.

**Posibles Retrasos en Entregas:** Las pruebas y ajustes adicionales implican posibles retrasos en la entrega de las fases. Esto podría generar desbordes en las iteraciones siguientes, sobre todo si se encuentran errores que requieren varios ciclos de revisión.

`Impacto en el Coste`

**Incremento de Coste Directo:** Las correcciones funcionales aumentan el tiempo de trabajo, y al necesitar al menos un 10-20% más de horas, el coste total se incrementa en la misma proporción. Dado que el presupuesto actual es de 19,480 €, el coste podría subir a unos 21,428 € - 23,376 €.

**Aumento en el Costo de Recursos Especializados:** Si las correcciones requieren pruebas detalladas, podría ser necesario añadir especialistas como testers o analistas, lo que incrementa aún más el costo.

**Costos Indirectos por Retrasos:** Los retrasos pueden causar costos adicionales por mayor uso de infraestructura y herramientas de pruebas. Además, si colaboramos con clientes o proveedores externos, podrían generarse cargos adicionales.

### FIABILIDAD
En lo que se refiere a fiabilidad, destacaremos la **disponibilidad**, que se encarga de que el usuario pueda operar y acceder al sistema cuando lo necesite, con la menor cantidad de interrupciones posibles. Una alta disponibilidad hace que crezca la confianza del usuario en el sistema. Por otro lado, una baja disponibilidad puede llevar a que el cliente no quede satisfecho y afectar la reputación del software.

`Impacto en la Planificación`

**Nuevas Actividades para Asegurar Disponibilidad:** Para alcanzar un alto nivel de disponibilidad, se pueden añadir tareas para implementar redundancia, realizar pruebas de carga y monitoreo del sistema. Esto requerirá añadir nuevas fases en el diagrama de Gantt.

**Iteraciones de Pruebas de Fiabilidad y Monitoreo:** A diferencia de las pruebas funcionales, las de disponibilidad requieren evaluar la estabilidad en diferentes condiciones (como carga alta o fallos de red), lo que podría extender cada iteración en algunos días.

**Mantenimiento Programado en el Cronograma:** Es importante incluir periodos de mantenimiento en el cronograma para evitar que afecten la operatividad del sistema. Esto implica planificar tiempos de bloqueo en los que no se realizarán cambios.

`Impacto en el Coste`

**Incremento en Costes de Infraestructura:** Garantizar la disponibilidad exige infraestructura confiable y redundante, como servidores de respaldo y sistemas de failover, lo cual representa un costo significativo.

**Costos de Mantenimiento y Monitoreo Continuo:** Mantener la disponibilidad requiere monitoreo constante del sistema y personal de soporte en turnos, lo cual eleva los gastos de mantenimiento.

**Costos de Pruebas Especializadas:** Las pruebas de disponibilidad incluyen pruebas de carga y estrés, que suelen ser costosas y pueden requerir entornos específicos, simuladores de carga y herramientas avanzadas, lo que incrementa el presupuesto.

### COMPATIBILIDAD
La compatibilidad en el contexto de **coexistencia** significa que el software funciona bien en entornos compartidos, en otros sistemas o aplicaciones sin causar interferencias. Un software que coexiste bien con otras aplicaciones se adapta mejor al entorno del usuario, dándole una experiencia fluida. Si no hay coexistencia, podría haber conflictos entre archivos, se consuma una gran cantidad de recursos o incluso afecte a otras aplicaciones. Para asegurarnos que nuestro proyecto es coexistente, deberemos probar el software en diferentes sistemas operativos, con distintos navegadores, y con otras aplicaciones para asegurarnos de que no hay conflictos.

`Impacto en la planificación`

**Tareas Adicionales para Análisis de Integración:** La coexistencia con otros sistemas requiere un análisis detallado de las plataformas y tecnologías con las que el nuevo sistema interactuará. Esto implica incluir fases de análisis e integración en el cronograma, para identificar compatibilidades, puntos de conexión y potenciales conflictos que puedan afectar la operatividad conjunta de los sistemas.

**Planificación de Tareas de Mantenimiento y Actualización Conjunta:** Una vez que el sistema esté en funcionamiento, será necesario planificar el mantenimiento y las actualizaciones de manera que no afecten el rendimiento o la compatibilidad con los sistemas preexistentes. En el cronograma, esto se reflejaría como fases adicionales de mantenimiento, las cuales incluirían verificación de compatibilidad tras cada actualización para evitar posibles interrupciones.

`Impacto en el coste`

**Aumento de Costes en Consultoría e Integración:** La integración con otros sistemas puede requerir servicios de consultoría para analizar la infraestructura actual y definir puntos de integración adecuados. Es probable que también se necesite personal con experiencia en integración, lo que aumentaría los costos de personal y el presupuesto total.

**Costes de Herramientas de Integración y Middleware:** Para lograr una integración eficiente, a menudo es necesario implementar herramientas de middleware o soluciones específicas de integración de datos que faciliten la comunicación entre los distintos sistemas. Estas herramientas suelen implicar un costo adicional en licencias y mantenimiento.

**Costos de Soporte y Mantenimiento de Integración:** Mantener una coexistencia estable en el tiempo requiere soporte especializado para monitorear y resolver problemas de compatibilidad que puedan surgir, lo cual implica un gasto adicional en el presupuesto destinado al soporte continuo.

**Costos de Capacitación:** Si los sistemas coexistentes emplean estándares o tecnologías diferentes, es probable que el equipo necesite capacitación para manejar la interoperabilidad entre ellos. Esto añade un costo adicional en el presupuesto de capacitación y asegura que el equipo esté preparado para gestionar cualquier desafío relacionado con la integración.

### SEGURIDAD
En cuanto a la seguridad, para nuestro proyecto nos enfocaremos en el concepto de **integridad**, es decir, garantizar que los datos no se modifiquen o corrompan sin autorización. Mantener la integridad de los datos es primordial para transmitir confianza y cumplir con normativas y regulaciones de protección de datos. Los fallos en integridad pueden afectar la credibilidad del software, que los usuarios se vean perjudicados. Es por ello que sería interesante implementar controles de acceso, autenticación y autorizaciones fuertes para este proyecto. 

**Impacto en la planificación**

**Fases Adicionales para Validación de Integridad:** Mantener la integridad de los datos requiere implementar reglas y controles específicos para asegurar la consistencia y precisión de la información. Esto implica añadir tareas en el cronograma para el diseño de controles, validación de datos y mecanismos de auditoría en cada fase de desarrollo, para detectar y prevenir problemas desde el inicio.

**Iteraciones de Pruebas de Integridad:** Además de las pruebas funcionales y de integración, se realizarán pruebas específicas enfocadas en verificar la integridad de los datos. Estas pruebas comprenden la verificación de que los datos no se pierdan ni se corrompan durante operaciones críticas, como transferencias, actualizaciones o migraciones de datos.

**Revisión y Monitoreo Continuo de Integridad:** Para asegurar que el sistema mantenga la integridad de los datos a lo largo del tiempo, será necesario realizar revisiones periódicas y monitoreo constante. Esto podría agregar iteraciones adicionales o fases de revisión en el cronograma, especialmente en fases finales y durante el mantenimiento post-implementación.

**Posibles Retrasos por Correcciones de Integridad:** Asegurar la integridad de los datos puede generar retrasos, ya que puede ser necesario corregir problemas de consistencia detectados durante pruebas o en tiempo real. Si se encuentran fallos importantes, podrían ser necesarios ajustes en la estructura de datos, lo cual afectaría la línea de tiempo del proyecto.

`Impacto en el coste`

**Costes Adicionales de Desarrollo para Implementar Controles de Integridad:** El diseño e implementación de controles de integridad, como restricciones de base de datos (constraints), sistemas de validación y procesos de auditoría, requieren recursos adicionales, lo que incrementa el coste de desarrollo del sistema.

**Costos de Herramientas de Monitoreo y Auditoría:** Para mantener la integridad de los datos, puede ser necesario utilizar herramientas de monitoreo y auditoría que revisen constantemente la consistencia de la información. Estas herramientas suelen tener costes de licencia o suscripción, lo cual impacta el presupuesto.

**Aumento en Costos de Soporte y Mantenimiento:** La integridad debe ser mantenida a lo largo de todo el ciclo de vida del sistema, lo que implica asignar personal de soporte para monitorear y corregir problemas de integridad que puedan surgir, aumentando así el coste de soporte y mantenimiento continuo.

**Costos de Corrección de Datos:** Si durante la implementación o las pruebas se detectan problemas de integridad en los datos actuales o generados por el sistema, puede ser necesario realizar procesos de corrección o migración de datos, lo cual implica un coste adicional en tiempo y recursos para llevar a cabo estas operaciones.

### MANTENIBILIDAD
Para asegurarnos que nuestro software sea mantenible, nos centraremos en su **modularidad**, la cuál hace referencia a que el sistema esté organizado en módulos independientes y bien definidos, de esta forma serán modificables sin afectar otras partes del sistema. Si hacemos nuestro diseño de forma modular, permitiremos que los cambios en el software se realicen más eficientemente, ahorrando tiempo y reduciendo el riesgo de dar cabida errores en el sistema. Si la modularidad es baja, se dificultará el mantenimiento e incrementarán el costo y el tiempo de modificaciones.

`Impacto en la planificación`

**Mayor complejidad en el diseño:** La modularidad implica una planificación más detallada para identificar los diferentes módulos del sistema, sus interfaces y cómo interactúan entre sí. Esto puede incrementar el tiempo requerido para las fases de diseño inicial y análisis, ya que se deben considerar todas las interacciones y dependencias entre los módulos desde el principio.

**Desarrollo incremental:** El desarrollo modular sigue generalmente un enfoque incremental, en el que los módulos se construyen y prueban de manera independiente antes de ser integrados. Esto puede alargar la duración de las iteraciones, ya que cada módulo necesita ser probado de forma individual, aunque se puedan completar de forma independiente antes de la integración final.

**Fases adicionales de integración:** Aunque el enfoque modular facilita el trabajo paralelo, la integración de todos los módulos en una versión funcional completa del sistema puede requerir tiempo adicional. Las fases de integración y pruebas de los módulos pueden ser más exhaustivas y prolongadas, lo que aumenta el tiempo total de desarrollo del proyecto.

**Evaluación y gestión de dependencias:** Es esencial gestionar correctamente las dependencias entre los módulos, ya que algunas partes del sistema pueden depender de la finalización de otros módulos. Esto añade complejidad al cronograma, ya que las fases de desarrollo de un módulo pueden verse retrasadas por la necesidad de completar otro módulo primero.

`Impacto en el coste`

**Aumento de los costes de diseño y planificación:** La planificación de la arquitectura modular y la definición de sus interfaces hacen que el proceso de diseño sea más costoso que en un sistema monolítico. Los arquitectos de software deben dedicar más tiempo a garantizar que los módulos sean reutilizables, escalables y fáciles de integrar, lo que incrementa el coste de esta fase.

**Mayor coste de desarrollo:** La programación de sistemas modulares puede requerir un mayor esfuerzo, ya que cada módulo debe ser desarrollado, probado e integrado por separado. Esto puede resultar en un aumento en el número de horas de trabajo, lo que podría llevar a la contratación de personal adicional o especializado, elevando el coste total de desarrollo.

**Costes de mantenimiento y evolución:** Aunque la modularidad facilita el mantenimiento a largo plazo, permitiendo actualizaciones o mejoras de módulos sin afectar el sistema completo, los costes iniciales de diseño, pruebas e integración pueden ser más altos debido a la necesidad de adoptar un enfoque estructurado y exhaustivo. Esto puede incrementar el presupuesto en las primeras fases del proyecto.