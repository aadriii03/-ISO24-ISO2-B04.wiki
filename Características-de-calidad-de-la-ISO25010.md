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

### SEGURIDAD
En cuanto a la seguridad, para nuestro proyecto nos enfocaremos en el concepto de **integridad**, es decir, garantizar que los datos no se modifiquen o corrompan sin autorización. Mantener la integridad de los datos es primordial para transmitir confianza y cumplir con normativas y regulaciones de protección de datos. Los fallos en integridad pueden afectar la credibilidad del software, que los usuarios se vean perjudicados. Es por ello que sería interesante implementar controles de acceso, autenticación y autorizaciones fuertes para este proyecto. 

### MANTENIBILIDAD
Para asegurarnos que nuestro software sea mantenible, nos centraremos en su **modularidad**, la cuál hace referencia a que el sistema esté organizado en módulos independientes y bien definidos, de esta forma serán modificables sin afectar otras partes del sistema. Si hacemos nuestro diseño de forma modular, permitiremos que los cambios en el software se realicen más eficientemente, ahorrando tiempo y reduciendo el riesgo de dar cabida errores en el sistema. Si la modularidad es baja, se dificultará el mantenimiento e incrementarán el costo y el tiempo de modificaciones.