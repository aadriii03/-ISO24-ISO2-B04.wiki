# 1. Grupos de trabajo

Dentro del equipo nos dividimos en los diferentes roles que se precisan para llevar a cabo las tareas para este proyecto. Aunque luego en las tareas que lo requieran se pide ayuda al equipo, principalmente seguimos esta organización: 

**Especialistas en requisitos / Analistas:** Reparto de actividades entre 
Adrián y Sergio para la identificación y documentación de requisitos.

**Diseñadores / Implementadores:** Asignación de tareas de diseño y 
desarrollo del sistema a Laura y Jero.

**Testers:** Reparto de las tareas de testing y 
configuración de Maven entre Diego y Víctor.

Para organizar nuestro proyecto decidimos asignar lo siguiente a los diferentes roles:

* Secretario: Encargado de la documentación de todo lo que se haga durante el proyecto.
* Jefe de proyecto: Encargado de tomar las decisiones del proyecto en caso de existir alguna duda referente al mismo.
Aunque en ocasiones especiales donde necesitamos los puntos de vista del equipo entero nos reunimos para tomar decisiones conjuntas.

# 2. Requisitos funcionales 
En la descripción del sistema Metadata Management & Explorer se identifican distintos tipos de usuarios en función de su interacción con los datos. En total se distinguen 5 tipos de usuarios: 

**1. Propietarios de los datos (PD):**
> Personas de  la organización a las que se le asigna la responsabilidad de mantener actualizada la información sobre los datos, los flujos de aprobación de los metadatos y otras operaciones. En la especificación de los requisitos, aquellos que contengan una estructura similar a RF.PD.X, se referirán a este tipo de usuario.

**2. Implicados en los datos (ID):**
> Son usuarios autorizados contribuyen en la definición y aprobación de metadatos, en los procedimientos de evaluación de calidad de datos y en las operaciones con datos usando MDX. En la especificación de los requisitos, aquellos que contengan una estructura similar a RF.ID.X, se referirán a este tipo de usuario.

**3. Gestores de seguridad (GS):**
> Habilitan el acceso a activos de datos y metadatos según las políticas de seguridad establecidas. En la especificación de los requisitos, aquellos que contengan una estructura similar a RF.GS.X, se referirán a este tipo de usuario.

**4. Gestores de calidad del dato (GC):**
> Serán los encargados de definir, ejecutar y reportar los procedimientos de calidad de datos. En la especificación de los requisitos, aquellos que contengan una estructura similar a RF.GC.X, se referirán a este tipo de usuario.

**5. Usuarios de los metadatos (UM):**
> Pueden acceder a los metadatos para consultar aquellos técnicos y operativos que tienen permisos, permitiendo desarrollar sus aplicaciones. En la especificación de los requisitos, aquellos que contengan una estructura similar a RF.UM.X, se referirán a este tipo de usuario.
                                                   
## 2.1. Explicación de los requisitos para cada usuario

Para los usuarios que hacen del rol de **propietario de los datos** tenemos los siguientes requisitos funcionales: 

`RF.PD.01:` Configurar proyectos para el mapa de activos de datos.
Los propietarios de los datos podrán configurar proyectos para la creación de un mapa de activos de datos relacionado con uno o varios procesos de negocio.

`RF.PD.02:` Seleccionar colaboradores para el proyecto.
Los propietarios de los datos podrán seleccionar e incorporar a los implicados de los datos como colaboradores específicos de un proyecto, habilitándolos en la ejecución del mismo y definiendo los aspectos de seguridad necesarios para acceder a los datos.

`RF.PD.03:` Identificar, clasificar y categorizar los datos.
Los propietarios de los datos podrán identificar los datos incluidos en el proyecto, clasificándolos y categorizándolos de manera adecuada, o bien aprobar las propuestas realizadas por otros implicados.

`RF.PD.04:` Seleccionar orígenes de datos.
Los propietarios de los datos podrán seleccionar los orígenes de datos desde donde identificar los datos relevantes para el proyecto.

`RF.PD.05:` Aprobar o rechazar flujos de trabajo.
Los propietarios de los datos podrán aprobar o rechazar los resultados de los flujos de trabajo correspondientes a los procesos de gestión de los datos.

`RF.PD.06:` Asignar tareas mediante sistema de ticketing.
Los propietarios de los datos podrán asignar tareas a los implicados del proyecto mediante un sistema de ticketing para gestionar las actividades de colaboración.

`RF.PD.07:` Finalizar proyectos.
Los propietarios de los datos podrán dar por finalizados los proyectos una vez completadas todas las tareas y flujos de trabajo.

`RF.PD.08:` Documentar procesos.  
Documentar los procesos de negocio en los que se usa esos datos.

`RF.PD.09:` Describir datos mediante los metadatos en 3 niveles.
Describir datos mediante los metadatos correspondientes a nivel conceptual, lógico y físico.

Mapeado PD:
| **RF#**   | **CDU** | **Prioridad** | **Iteración** | **Definición**                                    |
|-----------|---------|---------------|---------------|---------------------------------------------------|
| RF.PD.01  |  CDU1   | 1             |   1 (Servidor)| Configurar proyectos para el mapa de activos de datos |
| RF.PD.02  |  CDU4   | 2             |   2 (Servidor)| Seleccionar colaboradores para el proyecto         |
| RF.PD.03  |CDU5, CDU3| 3            |   3 (Servidor)| Identificar, clasificar y categorizar los datos    |
| RF.PD.04  |  CDU6   | 2             |   2 (Servidor)| Seleccionar orígenes de datos                     |
| RF.PD.05  |  CDU9   | 4             |   4 (Servidor)| Aprobar o rechazar flujos de trabajo              |
| RF.PD.06  |  CDU13  | 3             |   3 (Cliente) | Asignar tareas mediante el sistema de ticketing   |
| RF.PD.07  |  CDU12  | 7             |   5 (Servidor)| Finalizar proyectos                               |
| RF.PD.08  |  CDU2   | 3             |   5 (Servidor)| Documentar procesos de negocio                    |
| RF.PD.09  |  CDU11  | 1             |   1 (Servidor)| Describir datos mediante los metadatos en 3 niveles|     


Para los usuarios que hacen del rol de **implicados en los datos** tenemos los siguientes requisitos funcionales:

`RF.ID.01:` Proponer datos al mapa de datos
Los implicados en los datos podrán proponer datos para ser incorporados al mapa de datos.

`RF.ID.02:` Proponer metadatos para los datos
Los implicados en los datos podrán proponer metadatos para los datos identificados, utilizando las funcionalidades de descubrimiento de datos en los repositorios de datos.

`RF.ID.03:` Solicitar informes de calidad del dato
Los implicados en los datos podrán solicitar informes sobre la calidad de los datos.

`RF.ID.04:` Descubrir datos de la base de datos
Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de conexiones a repositorios 

Mapeado ID: 
| **RF#**   | **CDU** | **Prioridad** | **Iteración** | **Definición**                                    |
|-----------|---------|---------------|---------------|---------------------------------------------------|
| RF.ID.01  |  CDU1   | 1             |   1 (Cliente) | Proponer datos al mapa de datos                   |
| RF.ID.02  |  CDU8   | 1             |   1 (Cliente) | Proponer metadatos para los datos identificados   |
| RF.ID.03  |  CDU9   | 6             |   5 (Cliente) | Solicitar informes de calidad del dato            |
| RF.ID.04  |  CDU10  | 2             |   4 (Cliente) | Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de conexiones a repositorio|

Para los usuarios que hacen del rol de **gestores de seguridad** tenemos los siguientes requisitos funcionales:

`RF.GS.01:` Administrar permisos de acceso
Los gestores de seguridad podrán administrar los permisos de acceso a los distintos tipos de usuario (implicados, gestores, etc.) para que puedan acceder a los recursos gestionados por la herramienta.

Mapeado GS:
| **RF#**   | **CDU** | **Prioridad** | **Iteración** | **Definición**                                    |
|-----------|---------|---------------|---------------|---------------------------------------------------|
| RF.GS.01  |  CDU7   | 4             |   2 (Cliente) | Administrar permisos de acceso a los distintos tipos de usuario |

Para los usuarios que hacen del rol de **gestores de calidad** de datos tenemos los siguientes requisitos funcionales:

`RF.GC.01:` Realizar mediciones de calidad de datos
Los gestores de calidad de datos podrán realizar mediciones de calidad sobre los mapas de activos de datos.

`RF.GC.02:` Realizar evaluaciones de calidad de datos
Los gestores de calidad de datos podrán llevar a cabo evaluaciones de calidad sobre los mapas de activos de datos.

`RF.GC.03:` Realizar reportes de calidad de datos
Los gestores de calidad de datos podrán elaborar reportes de calidad sobre los mapas de activos de datos y enviarlos a quienes lo soliciten.

Mapeado GC:
| **RF#**   | **CDU** | **Prioridad** | **Iteración** | **Definición**                                    |
|-----------|---------|---------------|---------------|---------------------------------------------------|
| RF.GC.01  |CDU14    | 5             |  3 (Servidor) | Realizar mediciones de calidad de datos sobre los mapas de activos de datos |
| RF.GC.02  |CDU14    | 5             |  4 (Servidor) | Realizar evaluaciones de calidad de datos sobre los mapas de activos de datos |
| RF.GC.03  |  CDU9   | 6             |  4 (Servidor) | Realizar reportes de calidad de datos sobre los mapas de activos de datos a quien lo solicite |

Para los usuarios que hacen del rol de **usuarios de metadatos** tenemos los siguientes requisitos funcionales:

`RF.UM.01:` Acceder a los metadatos
Los usuarios de metadatos podrán acceder a los metadatos y a los distintos tipos de activos, considerando las restricciones de seguridad que pueden tener.

Mapeado UM: 
| **RF#**   | **CDU** | **Prioridad** | **Iteración** | **Definición**                                    |
|-----------|---------|---------------|---------------|---------------------------------------------------|
| RF.UM.01  |CDU7     | 4             |  2 (Servidor) | Acceder a los metadatos y a los distintos tipos de activos, considerando las restricciones de seguridad |

## 2.2. Definición de los casos de uso 
| **CDU** | **Definición**                                                                                                      |
|---------|---------------------------------------------------------------------------------------------------------------------|
| CDU1    | Elaborar un mapa de activos de datos de la organización                                                            |
| CDU2    | Documentar los procesos de negocio en los que se usan esos datos                                                   |
| CDU3    | Identificar y documentar los requisitos de datos                                                                   |
| CDU4    | Identificar quién está implicado en los proyectos de los datos                                                     |
| CDU5    | Clasificar los datos en categorías tales como confidenciales, no confidenciales, etc.                              |
| CDU6    | Definir dominios de datos como categorías grandes donde englobar varios conjuntos (ejemplo: RRHH, contabilidad)    |
| CDU7    | Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato                          |
| CDU8    | Crear nuevos metadatos de negocio, técnicos y operativos para rellenar glosarios, catálogos y diccionarios de datos |
| CDU9    | Disponer de un sistema de solicitud, alertas y avisos sobre los conjuntos de datos de los que somos propietarios o solicitamos acceso |
| CDU10   | Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de conexiones a repositorios |
| CDU11   | Describir los datos mediante los metadatos correspondientes a nivel conceptual, lógico y físico                     |
| CDU12   | Describir el ciclo de vida del dato en los sistemas de información de la organización a través del linaje del dato   |
| CDU13   | Asignar tareas mediante un sistema online | 
| CDU14   | Comprobar la calidad del dato mediante pruebas y evaluaciones | 

## 3. Grupos funcionales (GF)
| GF  | CDU                   | Definición                                               |
|-----|-----------------------|---------------------------------------------------------|
| GF1 | CDU1, CDU8, CDU11     |Configuración de proyectos y descripción inicial de datos mediante metadatos|                      
| GF2 | CDU4, CDU7, CDU6      |Gestión de permisos, asignación de colaboradores y definición de dominios de datos|
| GF3 | CDU5, CDU14, CDU13    |Clasificación de datos, evaluación de calidad y asignación de tareas|
| GF4 | CDU9, CDU10           |Gestión de flujos de trabajo, generación de reportes y descubrimiento de datos|
| GF5 | CDU12, CDU2           |Documentación de procesos y descripción del ciclo de vida de los datos|

# 4. Consideraciones importantes
## 4.1. Organización del trabajo de cliente y servidor por cada iteración

En cada iteración se trabajará de manera integrada en el cliente y el servidor, asignando responsabilidades específicas a cada uno según los casos de uso y requisitos identificados. Mientras el cliente se enfoca en la interacción con el usuario y la validación inicial, el servidor implementa la lógica de negocio, almacenamiento y servicios necesarios. Este enfoque asegura una sincronización eficiente entre ambos componentes, permitiendo validar funcionalidades de extremo a extremo en cada ciclo y garantizar una mayor cohesión y escalabilidad del sistema.
Con todo esto lo que queremos reflejar es: 
* La separación de responsabilidades entre cliente y servidor.
* La relación directa con los casos de uso y requisitos.
* Los beneficios del enfoque integrado y la validación continua.

# 5. Estimaciones de tiempo

*Observación:* en la planificación (la nueva realizada, tras corregir los errores en la estructura) teníamos planificadas más iteraciones, pero el profesor nos indicó que hiciéramos entre 2 y 3 de ahí que solo tengamos rellenas 2 iteraciones del servidor y una del cliente.

## 5.1. Planificación de las iteraciones del Servidor

| Iteración | RF                                      | CDU                     | Definición                                        | Rol del servidor                         | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|-----------|-----------------------------------------|-------------------------|-------------------------------------------------|------------------------------------------|------------|----------|--------|----------------|---------|
| It1       | RF.PD.01, RF.PD.09                     | CDU1             | Configurar proyectos y describir metadatos      | Procesar datos de proyectos y gestionar metadatos |      4      |     4     |   4     |      3          |     1    |
| It2       | RF.PD.02, RF.GS.01, RF.PD.04 RF.UM.01 |  CDU7        | Gestión de permisos, colaboradores y dominios  | Proveer APIs para asignación y permisos  |      4      |      4    |    4    |        6        |     1    |
| It3       | RF.PD.03, RF.GC.01                     | CDU5             | Clasificar datos y medir calidad                | Gestionar categorías y cálculos de calidad |     X       |      X    |     X   |        X        |     X    |
| It4       | RF.PD.05, RF.GC.03                     | CDU9                    | Aprobación/rechazo de flujos y generación de reportes | Proveer lógica para flujos y reportes   |       X     |     X     |      X  |    X            |        X |
| It5       | RF.PD.07, RF.PD.08                     | CDU12           | Documentar procesos y describir el ciclo de vida del dato | Almacenar y gestionar datos documentales |        X    |   X       |    X    |      X          |    X     |

## 5.2. Planificación de las iteraciones del Cliente

| Iteración | RF                                      | CDU                     | Definición                                        | Rol del cliente                          | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|-----------|-----------------------------------------|-------------------------|-------------------------------------------------|------------------------------------------|------------|----------|--------|----------------|---------|
| It1       | RF.ID.01, RF.ID.02                     | CDU8             | Proponer datos y metadatos                      | Proveer interfaz para entrada de datos    |      4      |      4    |    4    |         3       |     1    |
| It2       | RF.PD.02                               | CDU4                    | Seleccionar colaboradores para proyectos        | Interfaz para asignación de colaboradores |       X     |       X   |     X   |     X           |      X   |
| It3       | RF.PD.06, RF.PD.03                     | CDU13             | Asignar tareas y clasificar datos               | Pantallas para clasificación y gestión    |    X        |     X     |      X  |            X    |       X  |
| It4       | RF.ID.04                               | CDU10                   | Descubrimiento de datos en repositorios         | Interfaz para explorar y solicitar datos  |       X     |      X    |     X   |      X          |     X    |
| It5       | RF.ID.03                               | CDU9                    | Solicitar reportes y alertas de calidad         | Interfaz para solicitar reportes          |     X       |    X      |    X    |      X         |  X      |

# 6. Planificación (antigua)

En primer lugar organizamos las etapas que tendría cada una de las iteraciones del proyecto en este caso 7 siguiendo como referencia el Proceso Unificado de Desarrollo (PUD). Una vez organizadas pasamos a realizar unas estimaciones de tiempo y como tenemos 2 especialistas para cada tarea decidimos realizar solapamiento entre las actividades teniendo en cuenta que no contradiga el PUD. Como resultado obtuvimos la duración del proyecto teniendo en cuenta la iteración 0 (planificación) y una iteración final (integración) la siguiente tabla con la duración y coste del proyecto. 

![image](https://github.com/user-attachments/assets/e442f577-ac29-49ac-bd7c-3303fc53b5f4)

Una vez sabíamos la duración del proyecto con nuestras estimaciones realizamos un calendario para tener de forma mas visual la duración de cada etapa y de cada iteración, para tener un orden claro de quien trabaja y cuanto tiempo debería hacerlo. El resultado fue el siguiente:

![image](https://github.com/user-attachments/assets/873bbc41-93a4-410b-b1d5-96f6e7e49759)

# 6.1 Planificación (actual)

Ya que tuvimos que realizar una nueva planificación debido al fallo que tuvimos en la estructura cliente/servidor, la hicimos más corta (3 iteraciones) tras comentarlo con el profesor Ismael. A continuación, adjunto el link al apartado de agenda (nueva) donde se podrá ver la planificación realizada, así como un análisis del costo del proyecto por iteración:

https://github.com/aadriii03/-ISO24-ISO2-B04/wiki/Agenda-del-proyecto
