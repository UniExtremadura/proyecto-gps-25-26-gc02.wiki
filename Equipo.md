
El presente apartado tiene como finalidad establecer la estructura organizativa, el modelo de procesos y el marco metodológico del equipo de desarrollo.

En este contexto, se definen los roles y responsabilidades de los integrantes del equipo, se identifica el modelo de procesos de desarrollo adoptado y se el proceso de desarrollo que guía la planificación.

# Roles del Equipo

| Rol | Responsable | Descripción |
|-----|-------------|-------------|
| **Product Owner** | **Jose Nogales** | Define la visión del producto y maximiza el valor entregado. Mantiene y prioriza el Product Backlog, redacta historias con criterios de aceptación, gestiona stakeholders y acepta o rechaza incrementos. Alinea el roadmap con los objetivos estratégicos. |
| **Lead Tech** | **Manuel Solis** | Define la arquitectura, estándares técnicos y decisiones (ADRs). Supervisa la calidad del código, descompone tareas, revisa PRs, controla deuda técnica, realiza mentoring y gestiona riesgos.. |
| **DevOps / QA** | **Rina Hodge** | Responsable de CI/CD, estrategia de pruebas (unitarias, integración, e2e), gestión de entornos, releases, observabilidad, runbooks y despliegues. |
| **Scrum Master** | **Ada Xiang Ramos** | Facilita ceremonias, protege el proceso y el timeboxing, fomenta la comunicación y mejora el flujo del trabajo (WIP, cycle time). Impulsa retrospectivas y acuerdos de equipo. |
| **Developer** | **Milagros Tejado** | Implementa funcionalidades, corrige errores y colabora en la entrega de incrementos de valor. Participa en revisiones de código, pruebas y mejora continua del producto. Trabaja alineada con el backlog, las prioridades del PO y los estándares técnicos definidos por el TL. |

# Identificación del modelo del proceso de desarrollo a seguir

## Modelo de Proceso de Desarrollo: Scrum

Para el desarrollo de la plataforma **UnderSounds**, se ha seleccionado el modelo de desarrollo ágil basado en **Scrum**.  
Este modelo se caracteriza por su enfoque iterativo e incremental, lo que permite dividir el trabajo en entregas parciales y funcionales del producto, denominadas *sprints*.  

A continuación se explican las actividades a realizar dentro de los sprints:

- **Sprint:** el trabajo que se realiza en iteraciones o ciclos de hasta un mes. Son periodos con una fecha fija de inicio y final, generalmente con la misma duración. No se permiten cambios que alteren los objetivos, el alcance o el personal durante un sprint.  
- **Sprint Planning:** planificación de lo que se debe conseguir para el siguiente sprint.  
- **Daily Scrum:** reunión diaria de 15 minutos o menos, en la cual el Scrum Master verifica el avance de cada miembro y las dificultades que enfrenta.  
- **Sprint Execution:** realización del sprint.  
- **Sprint Review:** revisión de lo que se ha hecho en el sprint por todos los roles del equipo, inspeccionando y adaptando las tareas del sprint.  
- **Sprint Retrospective:** permite adaptar el proceso conforme avanza el proyecto. Se realiza después del *Sprint Review* y antes del *Sprint Planning*.  
- **Product Backlog Grooming:** creación y refinamiento de elementos del *Product Backlog*, estimación y priorización.  

A diferencia de los modelos tradicionales como el **cascada** o el **espiral**, que siguen fases rígidas y secuenciales, **Scrum** favorece la flexibilidad, la colaboración continua y la adaptación al cambio, aspectos esenciales en un proyecto académico que puede requerir ajustes sobre la marcha.

## Justificación de la elección de Scrum

- **Iteración constante:** el producto evoluciona en ciclos cortos (*sprints*), lo que permite verificar y validar avances de forma periódica.  
- **Gestión eficiente del tiempo:** los sprints con duración definida facilitan la planificación y el control del progreso.  
- **Colaboración y roles definidos:** cada integrante del equipo tiene responsabilidades claras (*Product Owner*, *Scrum Master* y *Equipo de Desarrollo*).  
- **Adaptación al cambio:** el modelo permite ajustar prioridades y requisitos en función de los objetivos académicos y de las retroalimentaciones recibidas.  
- **Entrega de valor continuo:** cada sprint genera un incremento funcional de la plataforma, asegurando la construcción progresiva de un producto usable.  
- **Historias de usuario:** representación de requisitos en formato ágil y comprensible, más rápido y menos técnico que los enfoques tradicionales.  

En síntesis, el modelo de proceso de desarrollo seleccionado es **Scrum**, ya que ofrece un marco de trabajo ágil, dinámico y adaptable, alineado tanto con los principios de la ingeniería de software como con las metas pedagógicas del proyecto.

# Definición del proceso de desarrollo

El proceso de desarrollo, al estar basado en **Scrum**, presenta algunas similitudes y también diferencias con respecto al modelo original, las cuales se detallan a continuación.  

## Roles del Equipo

Al igual que en un proceso **Scrum**, se mantendrán roles dentro del equipo. En nuestro caso, los roles definidos son:  
**Scrum Master**, **Product Owner**, **DevOps/QA** y **Tech Lead**.  
Esta estructura permitirá una mejor organización, distribución de responsabilidades y trabajo colaborativo dentro del proyecto.

## Product Backlog y Grooming

El trabajo se organizará en torno al concepto de **Product Backlog**, desarrollando las tareas según su relevancia dentro del proyecto.  
Estas tareas se ejecutarán durante la semana previa a las reuniones, o durante las mismas si requieren un mayor esfuerzo.  

Para asegurar la priorización y claridad de las tareas, se realizará el proceso conocido como **Grooming**, siguiendo las prácticas del marco Scrum.

## Sprints y Reuniones

Se implementarán **sprints semanales**, que se llevarán a cabo preferentemente los **sábados por la mañana**.  
Durante estas sesiones se realizará tanto la **planificación del sprint (Sprint Planning)** como la **revisión del sprint (Sprint Review)**, distribuyendo las tareas para la semana y revisando el trabajo realizado.  

A diferencia del modelo Scrum tradicional, **no se realizarán reuniones diarias (Daily Scrum)**.

## Propósito de las Reuniones

Además de la planificación y revisión del trabajo, las reuniones servirán para **avanzar en las responsabilidades individuales** y **resolver dudas de forma colaborativa**, aprovechando el trabajo conjunto del equipo.

