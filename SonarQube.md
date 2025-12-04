En este apartado se detalla la **integración de SonarQube en los microservicios del proyecto**, con el propósito de analizar la calidad del código, identificar vulnerabilidades y garantizar la aplicación de buenas prácticas de desarrollo.  

La incorporación de esta herramienta, en los repositorios de los microservicios, permite mantener un código más limpio, seguro y sostenible, facilitando la detección temprana de problemas y apoyando la mejora continua del proyecto.

---

# Microservicios analizados con SonarQube

## Frontend
En este microservicio se evalúa la calidad del código del cliente web, comprobando estructuras, patrones de diseño, mantenibilidad y posibles malas prácticas que puedan afectar al rendimiento o a la experiencia del usuario.

## Usuarios
Aquí se analiza la calidad del código empleado en el microservicio [usuarios](https://github.com/UniExtremadura/GC02-GPS25_Usuario), verificando la correcta implementación de validaciones, seguridad, manejo de datos sensibles y consistencia en las operaciones de autenticación y autorización.  

Para mejorar el control de calidad, se realizó un **fork** del proyecto [original](https://github.com/UniExtremadura/GC02-GPS25_Usuario) creando el nuevo repositorio dentro de la organización UniExtremadura —> [usuarios_SQ](https://github.com/UniExtremadura/GC02-GPS25_Usuario_SQ) 
> No se realizo en el perfil ya que no sabíamos que emplear SonarQube con la organización puede fallar para SonarQube.

Se configuró la conexión entre GitHub y SonarQube según lo explicado en el laboratorio, utilizando GitHub Actions para automatizar el análisis en cada push o pull request.

Inicialmente el microservicio presento un total de **71 issues** de las cuales se han arreglado **todas** (_figura 4 y 5_)

![Diagrama de issues del microservicio Usuarios.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedUusuariosBrach.png)
> **Figura 4.** _Diagrama de issues del microservicio Usuarios._

![Estado de issues del microservicio Usuarios.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedUsuarios.png)
> **Figura 5.** _Estado de issues del microservicio Usuarios._

> Nota: aunque SonarQube fue muy útil para detectar problemas, se observó una cantidad notable de falsos positivos derivada del uso de DTOs, lo que requirió una revisión manual cuidadosa para distinguir problemas reales de alertas irrelevantes. 

A partir de ese momento, se procedió a la revisión de los *issues*, priorizando desde los más graves hasta los más triviales, y registrando cada grupo de correcciones con commits descriptivos usando el patrón(_figura 6_)
* commit -m "fixed/<información>"

![Commits fixed de issues del microservicio Usuarios.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/commitIssuesUsuarios.png)
> **Figura 6.** _Commits fixed de issues del microservicio Usuarios._

Contamos con commits iniciales para la preparacion del repositorio para SonarQube:
* Create build.yml -> configuración del action
* Create sonar-project.properties -> configuración del proyecto para sonar

> Nota: Se puede observar varios Update de estos archivos, ya que inicialmente fallo el análisis dando un error en build.yml, después se soluciono solo. Parece que SonarQube le falla las primeras conexiones hasta que se hace otros push.

### Lista commits realizado para explicar cada issues solucionado:
* asddas


## Contenido
En este microservicio se revisa la gestión del contenido, garantizando que las operaciones de creación, consulta y actualización se realicen siguiendo estándares de calidad y evitando problemas de integridad o rendimiento.

## Analíticas
El análisis de este microservicio se centra en la calidad del código encargado de recopilar y procesar datos. SonarQube ayuda a detectar posibles cuellos de botella, cálculos redundantes o estructuras poco eficientes.

## Comunidades
Aquí SonarQube revisa la lógica de gestión de comunidades, asegurando la correcta interacción entre entidades, la limpieza del código y la detección de errores potenciales que puedan afectar a la estabilidad del sistema.

---
