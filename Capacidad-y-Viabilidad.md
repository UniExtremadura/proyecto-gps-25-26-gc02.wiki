# Cálculo del Esfuerzo del Equipo

Para el cálculo del esfuerzo del equipo se tiene en cuenta a una integrante adicional perteneciente al equipo de **ASEE**, quien desempeñará el rol de **Developer**.  

A continuación, se detalla la estimación de horas diarias disponibles por integrante del equipo:

| Integrante | Horas por día | Otros proyectos | Tiempo personal | Actividades Scrum | Horas-esfuerzo disponibles |
|-------------|---------------|-----------------|-----------------|-------------------|----------------------------|
| **Manuel**  | 8             | 3               | 1               | 1                 | 3                          |
| **Jose**    | 8             | 3               | 1.5             | 1                 | 2.5                        |
| **Rina**    | 8             | 4               | 1               | 1                 | 2                          |
| **Ada**     | 8             | 3.5             | 1               | 1.5               | 2                          |
| **Mila**    | 8             | 3.5             | 1               | 1.5               | 2                          |
| **Total/Día** | —           | —               | —               | —                 | **9.5**                    |

> 💡 **Nota:** El cálculo de horas-esfuerzo disponibles se obtiene restando al total diario de horas las dedicadas a otros proyectos, tiempo personal y actividades Scrum.

# Cálculo del Coste del Proyecto y Viabilidad

Los costes por hora de cada integrante del equipo se calculan en función de su **rol**, tomando como referencia el **valor promedio del mercado actual**.  
Al igual que en el cálculo del esfuerzo, el rol de **Developer** corresponde a una integrante que también participa en el equipo de **ASEE**.

---

## Tabla de Costes por Rol

| Rol | Descripción de tareas | Actividades SCRUM (hrs) | Horas esfuerzo disponibles | Coste/hora (€) | Total a la semana (€) |
|------|------------------------|--------------------------|-----------------------------|----------------|------------------------|
| **Product Owner** | Define el backlog, prioridades y requisitos con el cliente | 1 | 3 | 27 | 540 |
| **Scrum Master** | Coordina al equipo, organiza los sprints y revisiones | 1.5 | 2 | 23 | 402.5 |
| **Tech Leader** | Diseña la arquitectura y revisa el código del equipo | 0.5 | 2.5 | 35 | 525 |
| **DevOps / QA** | Configura entornos, automatiza tests, despliega | 1 | 2 | 29 | 435 |
| **Developer** | Desarrolla las funciones del sistema relacionadas con el código del proyecto | 1.5 | 2 | 23 | 402.5 |
| **Total / Semana** | — | — | — | — | **2.305,00 €** |

---

## Justificación del Cálculo

Para determinar cuánto trabaja cada miembro en un día, se considera el tiempo que puede dedicar **exclusivamente al proyecto**, es decir, la suma de las **horas de actividades Scrum** y las **horas de esfuerzo disponibles**.  
Estas horas incluyen no solo reuniones, sino también **trabajo productivo vinculado a la planificación, revisión y coordinación del proyecto**.

El **coste por hora** se ha calculado con base en un estudio del mercado laboral actual, tomando un **promedio entre distintas referencias salariales del sector tecnológico**.

---

## Fórmula de Cálculo

El coste semanal de cada rol se obtiene con la siguiente fórmula:

\[
\text{Total a la semana} = 5 \times ((\text{Actividades Scrum} + \text{Horas esfuerzo disponibles}) \times \text{Coste/hora})
\]

---

## Conclusión

En base a lo anterior, el **coste total del proyecto por sprint (una semana)** asciende a **2.305 €**.  
Dado que el desarrollo se estructura en **tres sprints**, el **coste total estimado del proyecto** es de:

\[
6.915 € = 2.305 € \times 3
\]

Por lo tanto, el proyecto **UnderSounds** resulta **viable económicamente**, manteniendo una distribución equilibrada del esfuerzo y un coste acorde al mercado actual para un equipo multidisciplinar de desarrollo ágil.
