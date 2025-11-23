El presente apartado tiene como propósito **recopilar y documentar los informes generados en cada práctica** desarrollada a lo largo del proyecto.  

Estos informes constituyen un **registro sistemático del progreso del equipo**, detallando las **decisiones tomadas durante el desarrollo**, los **ajustes realizados** en los distintos componentes del sistema y cualquier **información relevante** que contribuya a la trazabilidad y comprensión del proceso de trabajo.  

A través de esta documentación se busca **mantener una visión clara y estructurada de la evolución del proyecto**, permitiendo analizar la **justificación de las decisiones técnicas y metodológicas**, así como el **impacto de cada práctica** en el resultado final.  

# Práctica 1

> **Aviso:**  
> Actualmente se está trabajando en el desarrollo del **informe correspondiente a la Práctica 1**.  
> Este apartado será actualizado para la **próxima reentrega**, incorporando las decisiones tomadas, el análisis del trabajo realizado y la documentación técnica asociada.

# Práctica 2

A lo largo de las dos últimas semanas, del **15 al 28 del presente mes**, se ha redactado el siguiente informe con el fin de desarrollar los apartados solicitados para la **Práctica 2**.  

Para la realización de esta práctica se ha utilizado **Jira**, una herramienta web que dispone de diferentes plantillas para la **organización de proyectos** (SCRUM, Kanban, etc.).  

---

## Configuración del Espacio de Trabajo

En primer lugar, se creó un **espacio de trabajo para el equipo GC02-GPS25**.  
Dado que desde el inicio de la práctica se decidió emplear la **metodología de desarrollo SCRUM**, se escogió la plantilla **SCRUM de Jira**, la cual proporciona las herramientas necesarias para definir las actividades características de este marco: **historias épicas**, **historias de usuario**, **tareas** y **subtareas**.

---

## Definición de Características

- **Historias épicas:**  
  Representan funcionalidades de alto nivel que agrupan varias historias de usuario relacionadas. Se ha decidido mantener la configuración estándar de Jira.

- **Historias de usuario:**  
  Describen una necesidad específica del usuario final, desde su punto de vista.  
  A diferencia de la configuración original de Jira, se ha eliminado el campo *persona asignada*, ya que las épicas pueden incluir múltiples historias de usuario asignadas a diferentes miembros del equipo.

- **Tareas:**  
  Son unidades de trabajo técnico o no funcional que el equipo debe realizar. Se ha mantenido la configuración estándar de Jira.

- **Subtareas:**  
  Dividen el trabajo de una tarea en pasos más concretos y detallados.  
  Para su definición se ha considerado relevante incluir: el **nombre**, la **descripción** y el **vínculo** (*relates to Tarea_Original*).

> La **codificación** establecida para las actividades será la **estándar generada automáticamente por Jira**.

---

## Planificación de Sprints

Una vez configurado el espacio, se crearon **tres sprints** en los que se dividirá el desarrollo del proyecto **UnderSounds**.  
Cada sprint tendrá una duración de **una semana** y comenzará los **miércoles**, iniciando el **29 de octubre** y finalizando el **19 de noviembre**.

- **Sprint 1 (29 octubre – 5 noviembre):**  
  Se abordarán las tareas fundamentales y de mayor prioridad necesarias para el funcionamiento base de la aplicación web:  
  - Creación de la base de datos.  
  - Configuración de *buckets* para almacenar fotos y canciones.  
  - Implementación de *endpoints* CRUD para usuarios, artistas y elementos del catálogo.  
  - Integración de la **autenticación por Token con Firebase**.

- **Sprint 2 (5 noviembre – 12 noviembre):**  
  Se desarrollarán funcionalidades nuevas, destacando la **introducción de las comunidades**, cuyo objetivo es permitir que los artistas puedan interactuar más directamente con sus seguidores y compartir contenido inédito con ellos.

- **Sprint 3 (12 noviembre – 19 noviembre):**  
  Se implementarán funcionalidades de menor prioridad, como la **consulta de estadísticas** y la **valoración de los diferentes elementos del catálogo**.

---

## Distribución de Tareas por Rol

- **Ada Xiang (Scrum Master):**  
  Responsable de la **gestión de los sprints** (*grooming, planning, review y retrospective*), además de participar en algunas tareas de apoyo en los distintos servicios.

- **Manuel Solís (Tech Lead):**  
  Encargado principalmente de la **autenticación por Token** de los usuarios mediante **Firebase**, incluyendo el desarrollo del *login* y *logout*.

- **Milagros Tejado (Developer):**  
  Desarrolla el módulo de **estadísticas** y colabora en tareas de apoyo al equipo.  
  En este caso, solo participa en las tareas relacionadas con la asignatura de **ASEE**, ya que no forma parte del equipo de **GPS**.

- **Jose Nogales (Product Owner):**  
  Tiene asignadas las tareas del **microservicio de comunidad**, además de colaborar en otros microservicios de apoyo.

- **Rina Hodge (DevOps / QA):**  
  Responsable de la implementación del **microservicio de contenido**, encargado de mostrar el catálogo a los usuarios y permitirles **reproducir y adquirir canciones o álbumes**.

---

## Análisis del Reparto de Tareas

En la siguiente imagen se muestra el **porcentaje de tareas realizadas por cada miembro del equipo**.  
Cabe destacar que **Ada Xiang** presenta una mayor carga de trabajo, dado que a sus funciones de **Scrum Master** se suman tareas de **implementación técnica**.  
Por lo demás, la carga de trabajo se mantiene **equitativa entre los demás integrantes**.

Por otro lado, se observa un **porcentaje elevado de tareas no asignadas**, ya que estas corresponden a **historias de usuario** y **subtareas**.  
Cada historia de usuario puede tener **varios responsables**, lo que impide asignar un único miembro. Además, las subtareas heredan el responsable de su tarea principal.  
Se intentó eliminar el campo de *responsable*, pero **no fue posible** debido a las limitaciones de configuración de Jira.

![Gráfico con la carga de trabajo de cada miembro del equipo.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/cargaTra1.png)
> **Figura 1.**  Gráfico con la carga de trabajo de cada miembro del equipo._

![Continuación del gráfico de la figura 1.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/cargaTra2.png)
> **Figura 2.**  Continuación del gráfico de la figura 1._

## Tabla de Asignación de Tareas por Sprint

En la siguiente tabla se muestra el **responsable asignado de cada tarea**, junto con su identificación, estimación de horas y estado actual.

---

### Sprint 1

| Sprint | ID Historia | Tarea | Responsable | Estimación (h) | Estado |
|:-------:|:-------------|:------|:-------------|:----------------:|:--------|
| 1 | — | MGT SPR 1. Sprint Grooming | Ada | 0,5 | Pendiente |
| 1 | — | MGT SPR 1. Sprint Planning | Ada | 1 | Pendiente |
| 1 | HU-1 | Crear una base de datos que contenga los contenidos de la web (canciones y álbumes). | Rina | 2 | Pendiente |
| 1 | HU-11 | Crear una base de datos que contenga las estadísticas mensuales de los elementos, artistas y de la web en general. | Manuel | 2 | Pendiente |
| 1 | HU-1 | Crear un endpoint que devuelva todos los elementos de la web, así como los artistas y las comunidades. | Ada | 3 | Pendiente |
| 1 | HU-1 | Modificar código del filtro del catálogo para adaptarlo al nuevo endpoint. | Manuel | 2 | Pendiente |
| 1 | HU-19 | Crear una base de datos para almacenar los datos de las comunidades (usuarios, mensajes, palabras vetadas, etc.). | Jose | 2 | Pendiente |
| 1 | HU-3 | Crear una base de datos para los datos de los usuarios. | Manuel | 2 | Pendiente |
| 1 | HU-16 | Crear un bucket para almacenar las fotos de perfil del usuario en Azure o AWS. | Manuel | 0,5 | Pendiente |
| 1 | HU-15 | Configurar la validación de los datos de registro con Firebase. | Milagros | 1 | Pendiente |
| 1 | HU-15 | Implementar autenticación basada en token con Firebase. | Ada | 4 | Pendiente |
| 1 | HU-15 | Crear endpoint para registrar al usuario. | Jose | 2 | Pendiente |
| 1 | HU-15 | Crear endpoint para iniciar sesión (login). | Milagros | 2 | Pendiente |
| 1 | HU-4 | Implementar la pasarela de pago. | Rina | 2 | Pendiente |
| 1 | HU-4 | Crear endpoint para añadir el elemento a la tabla usuario_tiene_elemento. | Rina | 1 | Pendiente |
| 1 | HU-17 | Crear endpoint para cerrar sesión (logout). | Manuel | 1 | Pendiente |
| 1 | HU-2 | Crear un bucket para almacenar las pistas de audio en Azure o AWS. | Ada | 0,5 | Pendiente |
| 1 | HU-25 | Crear endpoint que permita al usuario subir canciones a la web. | Manuel | 2,5 | Pendiente |
| 1 | HU-26 | Crear endpoint que permita al usuario subir álbumes a la web. | Rina | 2 | Pendiente |
| 1 | HU-27 | Crear endpoint que permita editar los elementos ya subidos al catálogo. | Rina | 2 | Pendiente |
| 1 | HU-29 | Crear endpoint que permita al usuario eliminar sus elementos. | Manuel | 2 | Pendiente |
| 1 | HU-28 | Crear endpoint que devuelva todos los elementos creados por el artista. | Milagros | 2 | Pendiente |
| 1 | — | MGT SPR 1. Sprint Review | Ada | 0,5 | Pendiente |
| 1 | — | MGT SPR 1. Sprint Retrospective | Ada | 0,5 | Pendiente |

---

### Sprint 2

| Sprint | ID Historia | Tarea | Responsable | Estimación (h) | Estado |
|:-------:|:-------------|:------|:-------------|:----------------:|:--------|
| 2 | — | MGT SPR 2. Sprint Grooming | Ada | 0,5 | Pendiente |
| 2 | — | MGT SPR 2. Sprint Planning | Ada | 0,5 | Pendiente |
| 2 | HU-3 | Crear endpoint que añada el elemento seleccionado a la cesta del usuario. | Rina | 2 | Pendiente |
| 2 | HU-4 | Crear endpoint para eliminar el elemento de la cesta del usuario. | Manuel | 2 | Pendiente |
| 2 | HU-2, HU-8 | Crear endpoint que devuelva la pista de audio seleccionada. | Rina | 2 | Pendiente |
| 2 | HU-5 | Crear endpoint para añadir el contenido a favoritos. | Manuel | 1 | Pendiente |
| 2 | HU-4 | Implementar la pasarela de pago. | Rina | 2 | Pendiente |
| 2 | HU-9 | Crear endpoint que devuelva el archivo de audio para descargar. | Rina | 2,5 | Pendiente |
| 2 | HU-16 | Crear endpoint para editar perfil. | Manuel | 2 | Pendiente |
| 2 | HU-18 | Crear endpoint para eliminar una cuenta de usuario. | Ada | 2 | Pendiente |
| 2 | HU-19 | Crear nueva pestaña de comunidad en el catálogo y el perfil del usuario. | Manuel | 3 | Pendiente |
| 2 | HU-19 | Crear endpoint para añadir un usuario a una comunidad. | Jose | 2 | Pendiente |
| 2 | HU-22 | Crear endpoint que permita eliminar a un usuario de una comunidad. | Jose | 2 | Pendiente |
| 2 | HU-30 | Crear endpoint que permita añadir una nueva comunidad. | Jose | 3 | Pendiente |
| 2 | HU-30 | Crear endpoint que permita modificar una comunidad. | Jose | 2 | Pendiente |
| 2 | HU-30 | Crear endpoint que permita eliminar una comunidad. | Jose | 2 | Pendiente |
| 2 | HU-32 | Crear endpoint que permita añadir palabras vetadas. | Milagros | 2 | Pendiente |
| 2 | HU-32 | Crear endpoint que permita eliminar palabras vetadas. | Milagros | 2 | Pendiente |
| 2 | HU-32 | Crear endpoint que permita modificar una palabra vetada. | Milagros | 2 | Pendiente |
| 2 | HU-32 | Crear endpoint que permita obtener las palabras vetadas. | Milagros | 2 | Pendiente |
| 2 | HU-30 | Crear endpoint que compruebe que el usuario pertenece a la comunidad. | Manuel | 1 | Pendiente |
| 2 | HU-33 | Crear endpoint que permita vetar a un usuario de la comunidad. | Manuel | 2 | Pendiente |
| 2 | — | MGT SPR 2. Sprint Review | Ada | 0,5 | Pendiente |
| 2 | — | MGT SPR 2. Sprint Retrospective | Ada | 0,5 | Pendiente |

---

### Sprint 3

| Sprint | ID Historia | Tarea | Responsable | Estimación (h) | Estado |
|:-------:|:-------------|:------|:-------------|:----------------:|:--------|
| 3 | — | MGT SPR 3. Sprint Grooming | Ada | 0,5 | Pendiente |
| 3 | — | MGT SPR 3. Sprint Planning | Ada | 0,5 | Pendiente |
| 3 | HU-6 | Crear endpoint para añadir el elemento a la lista de deseos del usuario. | Manuel | 2 | Pendiente |
| 3 | HU-10 | Crear endpoint que devuelve si el usuario tiene comprado el elemento. | Ada | 2 | Pendiente |
| 3 | HU-10 | Crear endpoint para añadir valoración al elemento. | Ada | 3 | Pendiente |
| 3 | HU-11 | Crear endpoint que devuelva el número de reproducciones totales de un elemento. | Rina | 2 | Pendiente |
| 3 | HU-12 | Crear endpoint que devuelve el top 10 de artistas más escuchados. | Milagros | 2 | Pendiente |
| 3 | HU-11 | Crear pestaña de estadísticas tanto en el catálogo como en el perfil del artista. | Milagros | 3 | Pendiente |
| 3 | HU-13 | Crear endpoint que devuelve el top 10 de comunidades más grandes. | Milagros | 2 | Pendiente |
| 3 | HU-20 | Crear endpoint que devuelve la lista de comunidades a las que pertenece el usuario. | Ada | 2 | Pendiente |
| 3 | HU-30 | Crear endpoint que permita publicar fragmentos de contenido multimedia (audio, vídeo, imágenes) en la comunidad. | Milagros | 4 | Pendiente |
| 3 | HU-30 | Crear método en el microservicio para enviar una notificación a los usuarios de la comunidad al realizar una publicación. | Jose | 3 | Pendiente |
| 3 | HU-30 | Crear una pestaña de encuesta en la comunidad. | Jose | 3 | Pendiente |
| 3 | HU-31 | Crear endpoint que devuelva el número de likes de los elementos del artista. | Jose | 2 | Pendiente |
| 3 | HU-19 | Añadir la pestaña de información de la comunidad. | Jose | 3 | Pendiente |
| 3 | HU-21 | Crear endpoint que devuelva un link a las comunidades. | Rina | 3 | Pendiente |
| 3 | — | MGT SPR 3. Sprint Review | Ada | 0,5 | Pendiente |
| 3 | — | MGT SPR 3. Sprint Retrospective | Ada | 0,5 | Pendiente |

## Análisis de Actividades y Gestión del Sprint

En la siguiente imagen se pueden observar los **tipos de actividades** que se han utilizado en la gestión de los sprints.  
Como se ha mencionado anteriormente, se han empleado los siguientes tipos: **historias épicas**, **historias de usuario**, **tareas** y **subtareas**.

![Gráfico que muestra el porcentaje de los tipos de actividades presentes en este proyecto JIRA.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/tipoTrabajo.png)
> **Figura 3.** _Gráfico que muestra el porcentaje de los tipos de actividades presentes en este proyecto JIRA._

---

Una vez revisadas las gráficas correspondientes a las **actividades** y a la **gestión del Sprint**, se ha podido generar únicamente el **diagrama de flujo de Jira**.  
Este diagrama no aporta información relevante sobre la evolución del proyecto, ya que, a fecha de hoy (**26 de octubre de 2025**), el **Sprint 1 aún no ha comenzado**.  

Por tanto, el sistema todavía **no ha podido generar información ni métricas asociadas** al desarrollo, lo cual se espera obtener tras el inicio del primer sprint.

![Diagrama de Flujo de este proyecto JIRA.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/diaFlujo.png)
> **Figura 4.** _Diagrama de Flujo de este proyecto JIRA._

# Práctica 3

A continuación, se presenta el informe correspondiente a la **Práctica
3**, centrado en el **seguimiento y control del proyecto** mediante las
métricas proporcionadas por **Jira**, así como en la **configuración e
integración con GitHub**.\
Este apartado continúa la línea documental de las prácticas anteriores,
manteniendo la trazabilidad del proyecto bajo el marco metodológico
definido.

------------------------------------------------------------------------

## 1. Introducción

El presente documento tiene como objetivo **exponer el seguimiento y
control del proyecto** a través de la herramienta de gestión empleada:
**Jira**.

El análisis se divide en dos bloques principales:

1.  **Revisión de las métricas e informes generados por Jira** durante
    los tres primeros sprints.\
    Se interpretan los diagramas de:

    -   Trabajo realizado (*Burn-up*).
    -   Trabajo pendiente (*Burn-down*).
    -   Velocidad del equipo (*Velocity Chart*).
    -   Flujo acumulado (*Cumulative Flow Diagram*).

    Este análisis permite **justificar desviaciones temporales**,
    identificar bloqueos y explicar las decisiones organizativas tomadas
    conforme a las directrices de la asignatura.

2.  **Descripción de la integración técnica entre Jira y GitHub**,
    detallando:

    -   El proceso de vinculación entre ambas plataformas.
    -   Las funcionalidades habilitadas tras la integración.
    -   Las **ventajas operativas** obtenidas, especialmente en términos
        de trazabilidad y coordinación del equipo.

------------------------------------------------------------------------

## 2. Análisis de informes de Jira

En este apartado se analizan los distintos diagramas proporcionados por
Jira, correspondientes al avance del proyecto durante los tres primeros
sprints.

------------------------------------------------------------------------

### 2.1. Diagrama de informe de trabajo (*Burn-up Report*)

Este tipo de informe presenta los siguientes elementos:

-   **Línea roja horizontal:** representa el **alcance total del
    trabajo** del sprint.
-   **Línea gris diagonal:** indica el **flujo ideal** de trabajo.
-   **Línea verde:** muestra el **trabajo realmente completado** por el
    equipo.
-   **Eje X:** días del sprint.
-   **Eje Y:** estimación del esfuerzo (horas).

------------------------------------------------------------------------

![Diagrama de trabajo completado (Sprint 1)](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/trabajoComSpring1.jpg)

#### **Figura 1. Informe del trabajo completado (Sprint 1)**

En base al informe generado se observa en el último día del sprint como se han “terminado” todas las tareas. Esto se debe a que por problemas de organización y en base a las instrucciones del profesorado, estas tareas se han dado por finalizadas. 

Con respecto a los cambios generados en la rama de GitHub, no se ven reflejados, debido a que han sido trabajados en local. En versiones posteriores más estables se realizarán los commits correspondientes.

------------------------------------------------------------------------

![Diagrama de trabajo completado (Sprint 2)](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/trabajoComSpring2.jpg)

#### **Figura 2. Informe del trabajo completado (Sprint 2)**

En el sprint 2 se ve que la línea que marca el trabajo hecho (verde) no alcanza el trabajo estimado del sprint. Esto se debe a que algunas no han podido ser terminadas o se encontraban en ejecución, así que han pasado al siguiente sprint. 

El día 13 de noviembre se debió haber cerrado el sprint 2, pero al haber un retraso en la entrega de la asignatura, se ha decidido no darlo por finalizado. Por esta razón, marca como “Planned end” la línea vertical gris. 

Los días donde se nota una subida abrupta de tareas completadas corresponden a aquellos días que se ha estado en reunión y se han ido revisando en conjunto aquellas actividades ya realizadas. 

------------------------------------------------------------------------

![Diagrama de trabajo completado (Sprint 3)](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/trabajoComSpring3.jpg)

#### **Figura 3. Informe del trabajo completado (Sprint 3)**

El diagrama de la figura 4 corresponde al ocurre una situación similar al caso anterior. Se marca el día 20 de noviembre como “Planned end”, ya que tampoco se ha dado por cerrado este sprint por el retraso de la entrega. 

Se observa que el día 23 de noviembre hay un alza en las tareas realizadas, debido a que se han dado de alta en la reunión de equipo de ese día. 

------------------------------------------------------------------------

### 2.2. Diagrama de trabajo pendiente (*Burn-down Report*)

Este informe incluye:

-   **Línea roja:** trabajo pendiente diario.
-   **Línea gris diagonal:** flujo ideal de reducción.
-   **Ejes:**
    -   X → días del sprint
    -   Y → horas estimadas

------------------------------------------------------------------------

![Diagrama de trabajo pendiente (Sprint 1)](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/trabajoPenSpring1.jpg)

#### **Figura 4. Diagrama de trabajo pendiente (Sprint 1)**

En la figura mencionada se ha recopilado el trabajo pendiente del primer sprint. Se puede observar como la línea del trabajo pendiente desciende a lo largo de los días y en el último día tiene una bajada abrupta. Lo anterior se debe a que esta gráfica es la inversa de la anterior, por lo tanto, como hemos dado por finalizadas las tareas del sprint el último día, en esta gráfica va disminuyendo el trabajo restante del sprint. 

------------------------------------------------------------------------

![Diagrama de trabajo pendiente (Sprint 2)](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/trabajoPenSpring2.jpg)

#### **Figura 5. Diagrama de trabajo pendiente (Sprint 2)**

En la figura anterior se muestra el trabajo pendiente con respecto al sprint 2. Al igual que en el gráfico de trabajo realizado, hay bajadas abruptas aquellos días donde hubo reunión, que se han dado por finalizadas tareas de forma conjunta

Tal y como reflejaba el informe de trabajo realizado, **no se pudieron
finalizar todas las tareas**, por lo que parte de ellas se trasladaron
al Sprint 3.

------------------------------------------------------------------------

![Diagrama de trabajo pendiente (Sprint 3)](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/trabajoPenSpring3.jpg)

#### **Figura 6. Diagrama de trabajo pendiente (Sprint 3)**

En el diagrama anterior se observa como **no se completaron todas las tareas**. Aunque se marque como finalizado, al retrasarse la entrega, se retrasa por tanto el cierre de este sprint. 

No supone un gran problema que no se hayan terminado todas las tareas del sprint, debido a que aún no se ha comenzado oficialmente las tareas de este. Por lo tanto, nos favorece que algunas de estas tareas hayan sido terminadas, ya que supone menos trabajo para la siguiente entrega. 

------------------------------------------------------------------------

### 2.3. Informe de velocidad (*Velocity Report*)

Elementos del informe:

-   **Barra gris:** cantidad de trabajo estimado al inicio del sprint.
-   **Barra verde:** cantidad de trabajo realmente completado.
-   **Eje X:** sprint.
-   **Eje Y:** horas estimadas.

------------------------------------------------------------------------

![Diagrama de Información de velocidad del Sprint 1](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/informeVelocidad.jpg)

#### **Figura 7. Información de velocidad del Sprint 1**

Se puede observar que en el diagrama anterior, ambas barras coinciden, lo que simboliza que la cantidad de trabajo completada (barra verde) es la misma que el trabajo propuesto a realizar en el sprint. Esto se interpreta como un **dato positivo**.

Los datos del Sprint 2 y Sprint 3 **no aparecen** porque estos no han
sido cerrados formalmente.\
El equipo decidió mantenerlos abiertos para poder medir adecuadamente
las actividades pendientes y porque aún faltan tareas relacionadas con
el frontend.

------------------------------------------------------------------------

### 2.4. Diagrama de flujo acumulado (*Cumulative Flow Diagram*)

![Diagrama de flujo acumulado](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/diagramaFlujo.jpg)

#### **Figura 8. Diagrama de flujo acumulado**

El diagrama muestra la distribución de actividades según su estado:

-   **Por hacer** (lila)
-   **En curso** (cian)
-   **Listo** (verde)

En el eje X se representan los días y en el eje Y el total de
actividades.

En el diagrama anterior se han recopilado las tareas totales, es decir, desde el sprint 1 al sprint 3, como se puede ver en las fechas del eje horizontal. Actualmente, como se ha dado por finalizado el primer sprint junto, dado por terminadas todas las tareas, en verde se encuentran marcadas todas las actividades del primer sprint y en cian las que se están realizando, que corresponden al segundo sprint.

En base a lo observado, se puede inferir que aún quedan más de la mitad de las tareas por hacer, pero eso se debe a que aún quedan dos sprints.

------------------------------------------------------------------------

## 3. Configuración de la conexión con GitHub

En este apartado se detalla el proceso de integración entre **Jira** y
**GitHub**, así como las funcionalidades habilitadas tras la
vinculación.

------------------------------------------------------------------------

### 3.1. Pasos seguidos

1.  Se instaló la extensión Jira para GitHub llamado **GitHub for Atlassian**, disponible en el
    [Marketplace de Atlassian](https://marketplace.atlassian.com/apps/1219592/github-for-atlassian).\
    Dentro de ese enlace se selecciona la opción de *Get it Now* y ya estaría instalada la extensión.  A continuación se muestra la opción.

![Extension disponible en Marketpalce](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/gitHubAtlassian.png)

    > **Figura 9. Opción para obtener GitHub en Jira.** 

2.  Tras la instalación, se accedió a Jira para verificar la conexión.\
    Para ello se revisó cualquier tarea del proyecto, comprobando el
    apartado **Desarrollo**, donde aparecen las opciones habilitadas por
    GitHub.

![Opciones disponibles para GitHub](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/pruebaDeGit.png)

    > **Figura 10. Opciones disponibles tras conectar GitHub con Jira.**

Las funciones más relevantes son:

------------------------------------------------------------------------

#### **Crear rama**

Permite vincular una subtarea con una rama específica en GitHub.\
En el proyecto se trabaja con:

-   Rama **main**
-   Rama **developer**, de la cual se desprenden ramas individuales por
    historia de usuario.

Cada historia de usuario contiene tareas, que se vinculan mediante Jira.

------------------------------------------------------------------------

#### **Crear confirmación**

Crear confirmación permite preparar un mensaje para la realización de commits con solo presionarlo. Dependiendo de la tarea, el mensaje de commits varía.

------------------------------------------------------------------------

### 3.2. Ventajas

A continuación, se detallan las principales ventajas observadas tras
conectar Jira y GitHub:

1.  **Trazabilidad completa del trabajo**\
    Es posible enlazar commits, ramas y *pull requests* con las issues
    de Jira, permitiendo identificar qué cambios de código se
    corresponden con cada tarea, problema o historia de usuario.

2.  **Mayor visibilidad para todo el equipo**
    Permite que cada persona del equipo sepa qué historia de usuario está trabajando y de qué subtareas específicas debe encargarse. Pudiendo vincularla con la rama de trabajo.

3.  **Automatización y control**
    Con la opción de “crear confirmación”, se ahorra tiempo en la realización de commits.

4.  **Colaboración más fluida**
    Los diferentes participantes pueden identificar más rápido los problemas que surgen a partir de las demás tareas, es decir, los miembros del equipo saben en qué deben trabajar y dónde están los bloqueos.
