La calidad es un aspecto muy importante para cualquier proyecto software, ya que es la adecuación del proyecto al uso (Fitness for use), es decir, determinará si el producto final cumple con las expectativas del usuario y si cuenta con seguridad y eficiencia. En el caso de nuestro proyecto, hemos tomado como referencia la norma la ISO 25010. A continuación, expondremos 5 características relacionadas con la calidad y el impacto que podrían tener en este proyecto.

### ADECUACIÓN FUNCIONAL
Con respecto a la adecuación funcional, prestaremos especial atención a la **corrección funcional**, la cuál se centra en que cada función implementada cumple exactamente con el propósito esperado. Si la corrección funcional es alta, el software se moldea las necesidades del usuario sin errores de funcionamiento. Esto hará que cliente esté satisfecho y ahorrará tener que repetir el trabajo, lo que disminuye tiempo y costos a largo plazo. Para garantizar la corrección funcional, es clave que involucremos a los usuarios en la fase de análisis de requisitos.

`Impacto en la Planificación`

**Incremento de Duración:** Al añadir una fase de corrección funcional, las iteraciones actuales podrían necesitar más tiempo. Esto implicaría agregar horas adicionales para cada miembro del equipo involucrado en la revisión y corrección de funcionalidades. Las fases podrían extenderse, particularmente en las últimas iteraciones, que generalmente son momentos críticos para ajustes y pruebas.

**Nuevas Tareas en el Diagrama de Gantt:** En el diagrama actual, habría que añadir tareas adicionales relacionadas con pruebas y validaciones funcionales. Esto podría alargar el cronograma en varias semanas dependiendo de la complejidad de las correcciones necesarias.

**Retrasos Potenciales en Entregas:** Como la corrección funcional implica pruebas y ajustes adicionales, es posible que haya retrasos en la entrega de las fases. Esto podría desbordarse en iteraciones sucesivas, especialmente si los errores o mejoras requieren varios ciclos de revisión.
Fases Iterativas de Corrección: Si se implementa una política de corrección funcional iterativa, puede ser necesario repetir ciertos procesos, lo cual alarga la duración total del proyecto.

`Impacto en el Coste`

**Incremento de Coste Directo:** Cada iteración ya tiene un coste específico asignado. Agregar correcciones funcionales implicaría costos adicionales en forma de horas de trabajo. Suponiendo que cada iteración necesita al menos un 10-20% más de tiempo para realizar correcciones, esto sumaría entre un 10% y 20% adicional al coste total del proyecto, que actualmente es de 19,480 €. Esto podría llevar el presupuesto total a aproximadamente 21,428 € - 23,376 €.

**Aumento en el Costo de Recursos Especializados:** Dependiendo de la naturaleza de la corrección, podría ser necesario involucrar a recursos especializados (como testers o analistas adicionales) para realizar pruebas de calidad y validación, incrementando aún más el costo.

**Costos Indirectos por Retrasos:** Los retrasos podrían generar costos adicionales asociados, como mayor uso de infraestructura, software de pruebas o herramientas adicionales. Además, en caso de trabajar con clientes o proveedores externos, podrían generarse penalizaciones o cargos adicionales.

### FIABILIDAD
En lo que se refiere a fiabilidad, destacaremos la **disponibilidad**, que se encarga de que el usuario pueda operar y acceder al sistema cuando lo necesite, con la menor cantidad de interrupciones posibles. Una alta disponibilidad hace que crezca la confianza del usuario en el sistema. Por otro lado, una baja disponibilidad puede llevar a que el cliente no quede satisfecho y afectar la reputación del software.

### COMPATIBILIDAD
La compatibilidad en el contexto de **coexistencia** significa que el software funciona bien en entornos compartidos, en otros sistemas o aplicaciones sin causar interferencias. Un software que coexiste bien con otras aplicaciones se adapta mejor al entorno del usuario, dándole una experiencia fluida. Si no hay coexistencia, podría haber conflictos entre archivos, se consuma una gran cantidad de recursos o incluso afecte a otras aplicaciones. Para asegurarnos que nuestro proyecto es coexistente, deberemos probar el software en diferentes sistemas operativos, con distintos navegadores, y con otras aplicaciones para asegurarnos de que no hay conflictos.

### SEGURIDAD
En cuanto a la seguridad, para nuestro proyecto nos enfocaremos en el concepto de **integridad**, es decir, garantizar que los datos no se modifiquen o corrompan sin autorización. Mantener la integridad de los datos es primordial para transmitir confianza y cumplir con normativas y regulaciones de protección de datos. Los fallos en integridad pueden afectar la credibilidad del software, que los usuarios se vean perjudicados. Es por ello que sería interesante implementar controles de acceso, autenticación y autorizaciones fuertes para este proyecto. 

### MANTENIBILIDAD
Para asegurarnos que nuestro software sea mantenible, nos centraremos en su **modularidad**, la cuál hace referencia a que el sistema esté organizado en módulos independientes y bien definidos, de esta forma serán modificables sin afectar otras partes del sistema. Si hacemos nuestro diseño de forma modular, permitiremos que los cambios en el software se realicen más eficientemente, ahorrando tiempo y reduciendo el riesgo de dar cabida errores en el sistema. Si la modularidad es baja, se dificultará el mantenimiento e incrementarán el costo y el tiempo de modificaciones.