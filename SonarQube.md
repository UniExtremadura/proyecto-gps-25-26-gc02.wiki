En este apartado se detalla la **integración de SonarQube en los microservicios del proyecto**, con el propósito de analizar la calidad del código, identificar vulnerabilidades y garantizar la aplicación de buenas prácticas de desarrollo.  

La incorporación de esta herramienta, en los repositorios de los microservicios, permite mantener un código más limpio, seguro y sostenible, facilitando la detección temprana de problemas y apoyando la mejora continua del proyecto.

---

# Microservicios analizados con SonarQube

## Frontend
Aquí se analiza la calidad del código empleado en el microservicio [frontend](https://github.com/RinaHodge/Frontend), verificando la correcta implementación de validaciones, seguridad, manejo de datos sensibles y consistencia en las operaciones de autenticación y autorización.  

Para mejorar el control de calidad, se realizó un **fork** del proyecto [original](https://github.com/RinaHodge/Frontend) creando el nuevo repositorio dentro de mis repositorios —> [frontend_SQ](https://github.com/uni-msg/GC02-GPS25_Frontend_SQ) 

Se configuró la conexión entre GitHub y SonarQube según lo explicado en el laboratorio, utilizando GitHub Actions para automatizar el análisis en cada push o pull request.

Inicialmente el microservicio presento un total de **456 issues** de las cuales se han arreglado **10 issues** (_figura 1 y 2_)

![Diagrama de issues del microservicio Frontend.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedFrontend.png)
> **Figura 1.** _Diagrama de issues del microservicio Frontend._

![Estado de issues del microservicio Frontend.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/frontend1_sonar.png)
> **Figura 2.** _Estado de issues del microservicio Frontend._

> Nota: este microservicio presenta la cantidad más amplia de issues ya que es el mayor de todos y el que menos tiempo se tuvo para pulir, no obstante se presentaba muchos issues referentes a la complejidad de los componentes. Esas issues solo seria solucionables modulando más los componente o diciéndole a SonarQube que acepte ficheros con complejidad mas alta.

A partir de ese momento, se procedió a la revisión de los *issues* y registrando cada grupo de correcciones con commits descriptivos usando el patrón(_figura 3_)
* commit -m "fixed/<información>"

![Commits fixed de issues del microservicio Frontend.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/commitIssuesFrontend.png)
> **Figura 3.** _Commits fixed de issues del microservicio Frontend._

Contamos con commits iniciales para la preparación del repositorio para SonarQube:
* Create build.yml -> configuración del Actions 
* Create sonar-project.properties -> configuración del proyecto para sonar

### Lista commits realizado para explicar cada issues solucionado:
* fixed/Token caducado comentado en el codigo
   - Dentro de CrearElem.js se encontraba una variable con un token CADUCADO para las pruebas del componentes mientras el registro se preparaba, se soluciono eliminandolo ya que no es util.
* fixed/parseInt a Number.parseInt en estadisticaService
   - Dentro de EstadisticaService.js se encontraba un gran conjunto de llamadas a parseInt, como buena practica es recomendable emplear Number.parseInt, se sustituyo las 7 llamadas a parseInt por Number.parseInt.
* fixed/className mal puesto App.js
   - Dentro de App.js se encontraba mal escrito el atributo className de react, que define las clases dentro de las estructuras html, este error se soluciono escribiendo correctamente el atributo. No se descubrió en el desarrollo ya que el componente App.js ya no esta en uso, lo mas correcto seria eliminarlo.
* fixed/parseFloat a Number.parseFloat en cesta.js
   - Dentro de cesta.js se encontraba un 3 llamadas a parseFloat, como buena practica es recomendable emplear Number.parseFloat, se sustituyo las llamadas a parseFloatpor Number.parseFloat.
* fixed/doble background en Soporte.css
   - Dentro de Soporte.css se encontraba definido doblemente el atributo background, se soluciono eliminando la primera llamada, la segunda definición emplea un var(--blanco-color) que es una manera más correcta de emplear css.
* fixed/doble background en Perfil.css
   - Dentro de Perfil.css se encontraba definido doblemente el atributo background, se soluciono eliminando la primera llamada, la segunda definición emplea un var(--blanco-color) que es una manera más correcta de emplear css.

---
## Usuarios
Aquí se analiza la calidad del código empleado en el microservicio [usuarios](https://github.com/UniExtremadura/GC02-GPS25_Usuario), verificando la correcta implementación de validaciones, seguridad, manejo de datos sensibles y consistencia en las operaciones de autenticación y autorización.  

Para mejorar el control de calidad, se realizó un **fork** del proyecto [original](https://github.com/UniExtremadura/GC02-GPS25_Usuario) creando el nuevo repositorio dentro de la organización UniExtremadura —> [usuarios_SQ](https://github.com/UniExtremadura/GC02-GPS25_Usuario_SQ) 
> No se realizo en el perfil ya que no sabíamos que emplear SonarQube con la organización puede fallar para SonarQube.

> [!IMPORTANT]
> **SONARQUBE (03/12/2025)**  
> Debido a fallos detectados en SonarQube durante el día **03/12/2025**,  **mi perfil no reconoce este proyecto como propio**, aun habiéndose realizado el análisis correctamente desde la organización **UniExtremadura**.  
>  
> Este problema es un fallo puntual de la plataforma y **no afecta a los resultados del análisis**  ni a la calidad del código evaluado.

Se configuró la conexión entre GitHub y SonarQube según lo explicado en el laboratorio, utilizando GitHub Actions para automatizar el análisis en cada push o pull request.

Inicialmente el microservicio presento un total de **71 issues** de las cuales se han arreglado **todas** (_figura 4 y 5_)

![Diagrama de issues del microservicio Usuarios.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedUusuariosBrach.png)
> **Figura 4.** _Diagrama de issues del microservicio Usuarios._

![Estado de issues del microservicio Usuarios.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedUsuarios.png)
> **Figura 5.** _Estado de issues del microservicio Usuarios._

> Nota: aunque SonarQube fue muy útil para detectar problemas, se observó una cantidad notable de falsos positivos derivada del uso de DTOs, lo que requirió una revisión manual cuidadosa para distinguir problemas reales de alertas irrelevantes. 

A partir de ese momento, se procedió a la revisión de los *issues*, priorizando desde los más graves hasta los más triviales, y registrando cada grupo de correcciones con commits descriptivos usando el patrón:(_figura 6_)
* commit -m "fixed/<información>"

![Commits fixed de issues del microservicio Usuarios.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/commitIssuesUsuarios.png)
> **Figura 6.** _Commits fixed de issues del microservicio Usuarios._

Contamos con commits iniciales para la preparación del repositorio para SonarQube:
* Create build.yml -> configuración del Actions 
* Create sonar-project.properties -> configuración del proyecto para sonar

> Nota: Se puede observar varios Update de estos archivos, ya que inicialmente fallo el análisis dando un error en build.yml, después se soluciono solo. Parece que SonarQube le falla las primeras conexiones hasta que se hace otros push.

### Lista commits realizado para explicar cada issues solucionado:
* fixed/Error de propieties del microservicio contenido en un raw de json y token par las pruebas (aunque no es erroneo ya que esta caducado):
   - Dentro de las pruebas de Postman se habia copiado en el body de una de las llamadas el .properties del microservicio contenido, se soluciono borrandolo
   - Dentro de las pruebas de Postman se encontraba un token CADUCADO para las pruebas, se sustituyo por tokenDelUsuario
* fixed/Mejora de calidad parseInt a Number.parseInt
   - Dentro de los controller se empleaba parseInt, se busco y remplazo por Number.parseInt
* fixed/Eliminar errores de fiabilidad
   - Dentro de cesta.service y cesta.dto se empleaba parseFloat, se busco y remplazo por Number.parseFloat
   - Dentro de firebase.js se empleaba replace para preparar la KEY privada de Firebase, se soluciono remplazándolo por replaceAll
* fixed/Eliminar errores de fiabilidad nuevo
   - Dentro de firebase.js se surgio un nuevo issues de fiabilidad, referente a la expresion regular empleada en replaceAll, para mas fiabilidad se altero la expresion regular de replaceAll(/\\n/g, '\n') a replaceAll('\\n', '\n')
* fixed/Uso de conjunto en vez de lista
   - Dentro de util/separarDataUsuarioArtista, se emplea una lista en vez de un conjunto, alteramos la función para emplear un conjunto ya que es más seguro para evitar que se duplique atributos.
* fixed/Empleo de top-level await
   - Dentro de script/getToken, se empleaba la llamada a la función main, se soluciono actualizando el código para emplear un top-level await.
* fixed/Emplear node:
   - Dentro de swagger.js, se empleaba la importaciones de path y url, estas estan desactualizado ya que aunque funciona se debe emplear node:path y node:url.
* fixed/Eliminar fiabilidad media, simplemente reducir las condiciones
   - Dentro del microservicio se usaba condiciones que pueden simplificarse, se alteraron simplificandolo. Por ejemplo: !user.artista || !user.artista.idgenero -> !user.artista?.idgenero.
* fixed/Visualizacion de errores del catch
   - Dentro varios catch se recogía el error de los try pero no se empleaba, como mejora de monitorización y solución se decidió añadir console.log(error) en todos los catch.

---
## Contenido

En este microservicio se revisa la gestión del contenido, garantizando que las operaciones de creación, consulta y actualización se realicen siguiendo estándares de calidad y evitando problemas de integridad o rendimiento.

Se han arreglado un total de 8 *issues*, que corresponden a la categoría de **high**. En la siguiente gráfica se muestra la evolución de los fallos.

![Issues resueltos en el microservicio contenido.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/graficaContenido.jpg)
> **Figura 7.** _Gráfica de la evolución de los issues de la rama main._

En la siguiente imagen se muestran los issues resueltos.
![Issues resueltos en el microservicio Contenido.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedContenido.jpg)
> **Figura 8.** _Issues resueltos en el microservicio Contenido._

Los issues que se han resuelto son los siguientes:

### 1\. Añadir el modificador transient a los campos funcionales para excluirlos de la serialización. (4 veces)

Se ha realizado este cambio porque los objetos de tipo interfaz funcional (como Function o BiFunction) a menudo no son serializables o generan problemas de compatibilidad al intentar persistirlos.

  * **Archivo modificado:** `\src\main\java\io\swagger\configuration\CustomInstantDeserializer.java`
  * **Solución:** Se ha agregado la palabra clave transient a las declaraciones de los campos:
    ```java
      protected final Function<FromIntegerArguments, T> fromMilliseconds;
      protected final Function<FromDecimalArguments, T> fromNanoseconds;
      protected final Function<TemporalAccessor, T> parsedToValue;
      protected final BiFunction<T, ZoneId, T> adjust;"
    ```
  * **Dentro de este mismo archivo se ha añadido la clausula "default" para el switch realizado en la función **deserialize**  (1 vez)

### 2\. Implementar la interfaz Serializable en la entidad ElementoEntity. (1 vez)

Este cambio es debido a una buena práctica y para evitar errores de **NotSerializableException**

  * **Archivo modificado:** `\src\main\java\io\swagger\entity\ElementoEntity.java`
  * **Solución:** Se han agregado las siguientes modificaciones:
    ```java
    import java.io.Serializable;

    @Entity
    @Table(name = "ELEMENTOS")
    public class ElementoEntity implements Serializable{
    ```
### 3\. Documentar bloque vacío en NotUndefinedValidator. (1 vez)

Se ha hecho este cambio debido a que es una buena práctica comentar que no es un bloque vacío por error y para evitar que herramientas como SonarQub comentan este error

  * **Archivo modificado:** `\src\main\java\io\swagger\configuration\NotUndefinedValidator.java`
  * **Solución:** Se han agregado un comentario dentro del bloque vacío:
    ```java
    @Override
    public void initialize(NotUndefined constraintAnnotation) {
        // Este método está vacío intencionalmente porque no se requiere inicialización previa.
    }
    ```
### 4\. Habilitar el acceso a campos privados mediante "setAccessible". (1 vez)

Se ha realizado este cambio porque el validador genérico necesita acceder a los valores de los campos del objeto para verificar si son **undefined**.

  * **Archivo modificado:** `\src\main\java\io\swagger\configuration\NotUndefinedValidator.java`
  * **Solución:** Se ha añadido la llamada field.setAccessible(true) antes de intentar obtener el valor del campo. Dentro de la función "isValid"
    ```java
     if (field.getType().equals(JsonNullable.class)){
           field.setAccessible(true);
           try {
               Object value = field.get(addressInformation);
               .....
    ```
---
## Estadísticas

El análisis de este microservicio se centra en la calidad del código encargado de recopilar y procesar datos. SonarQube ayuda a detectar posibles cuellos de botella, cálculos redundantes o estructuras poco eficientes.

Se han arreglado todos los *issues* de severidad **High**. Como se puede observar en la gráfica, inicialmente eran 9:

![Issues resueltos en el microservicio Estadísticas.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/graficaEstadsiticas.png)
> **Figura 9.** _Gráfica de la evolución de los issues de la rama main._

En la siguiente imagen se muestra un resumen de los *issues* resueltos:

![Issues resueltos en el microservicio Estadísticas.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedEstadisticas.png)
> **Figura 10.** _Issues resueltos en el microservicio Estadísticas._

Los principales *issues* que se han solventado son los siguientes:

### 1\. Definir una constante en vez de duplicar el literal "limit' no puede ser mayor que 100." (4 veces)

Se ha realizado este cambio porque las cadenas literales duplicadas hacen que el proceso de refactorización sea complejo y propenso a errores, ya que cualquier cambio futuro debería propagarse manualmente a todas las instancias.

  * **Archivo modificado:** `backend/controller/endpoints.py`
  * **Solución:** Se ha definido la siguiente constante y se ha sustituido en cada aparición:
    ```python
    limiteSuperado = "'limit' no puede ser mayor que 100."
    ```

### 2\. Definir una constante en vez de duplicar el literal "Error interno del servidor" (3 veces)

Al igual que en el caso anterior, la duplicación de cadenas dificulta el mantenimiento y aumenta la deuda técnica.

  * **Archivo modificado:** `backend/controller/endpoints.py`
  * **Solución:** Se ha definido la siguiente constante para centralizar el mensaje:
    ```python
    errorServidor = "Error interno del servidor."
    ```

### 3\. Especificar una clase de excepción para capturar la excepción y evitar un *bare except*

Se ha realizado este cambio porque el uso de `except:` sin especificar la clase captura **todas** las excepciones, incluidas las interrupciones del sistema (como `KeyboardInterrupt`) y errores de sintaxis, lo que dificulta la depuración y el control del programa.

  * **Archivo modificado:** `backend/model/model.py`

**Código original:**

```python
except:
    num_comentarios = 0
```

**Código refactorizado:**

```python
except (requests.RequestException, ValueError):
    print(f"⚠️ No se pudieron obtener comentarios para contenido {id_contenido}")
    num_comentarios = 0
```

*Se evitan capturas genéricas, controlando únicamente errores de red o de formato de datos.*

### 4\. Especificar una clase de excepción genérica (`Exception`)

Se ha realizado este cambio para cumplir con la regla **PEP 8 E722**. Aunque se desee ignorar el error (`pass`), es necesario especificar `Exception` para asegurar que solo se capturan errores del programa y no señales críticas del sistema operativo.

  * **Archivo modificado:** `backend/model/model.py`

**Código original:**

```python
except:
    pass
```

**Código refactorizado:**

```python
except Exception:
    pass
```

*De esta forma se evita silenciar interrupciones del sistema, permitiendo detener el script si fuese necesario.*

## Comunidades
Aquí SonarQube revisa la lógica de gestión de comunidades, asegurando la correcta interacción entre entidades, la limpieza del código y la detección de errores potenciales que puedan afectar a la estabilidad del sistema.

Inicialmente el microservicio presento un total de **107 issues** de las cuales se han arreglado **32 issues**, incluyendo 1 bloqueador, 4 de severidad alta, 23 de severidad media y 4 de severidad baja, además de **6 falsos positivos**. (_figura 11 y 12_)

(Insertar foto del analisis inicial)
![Diagrama de issues del microservicio Comunidades.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/sonarComunidadGraf.png)
> **Figura 11.** _Diagrama de issues del microservicio Comunidades._

![Estado de issues del microservicio Comunidades](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/sonarComunidadErrores.png)
> **Figura 12.** _Estado de issues del microservicio Comunidades._


### 1. Eliminación de la llave secreta de Django.
Se ha realizado este cambio porque exponer la llave secreta en el código fuente puede comprometer la seguridad de la aplicación, ya que permite a atacantes potenciales realizar ataques como la falsificación de solicitudes entre sitios o la manipulación de sesiones.

  * **Archivo modificado:** `mymicroservice/mymicroservice/settings.py`
  * **Solución:** Se ha eliminado la llave secreta del archivo y se ha configurado para que se obtenga desde una variable de entorno:

  **Código original:**
   ```python
   # SECURITY WARNING: keep the secret key used in production secret!
   SECRET_KEY = 'django-insecure-8p2#qhd&14@$bkrso-c1hcwr%ji1n-9%0-pr&l@gycei+7c!xz'
   ``` 

   **Código refactorizado:**
   ```python
   import os
   # SECURITY WARNING: keep the secret key used in production secret!
   SECRET_KEY = os.environ["SECRET_KEY"]
   ```

### 2. Añadidas constantes para evitar duplicidad en `palabrasVetadas_controller.py`.
Se ha realizado este cambio porque la duplicación de cadenas literales dificulta el mantenimiento y aumenta la deuda técnica.

  * **Archivo modificado:** `mymicroservice/comunidades/controller/palabrasVetadas_controller.py`
  * **Solución:** Se han definido las siguientes constantes y se han sustituido en cada aparición:

   ```python
   errIdCom = "Falta idComunidad en la URL"
   errPalabras = "Se espera una lista en el campo 'palabras'"
   ```

### 3. Añadidas constantes para evitar duplicidad en `publicacion_controller.py`.
Se ha realizado este cambio porque la duplicación de cadenas literales dificulta el mantenimiento y aumenta la deuda técnica.

  * **Archivo modificado:** `mymicroservice/comunidades/controller/publicacion_controller.py`
  * **Solución:** Se han definido las siguientes constantes y se han sustituido en cada aparición:

   ```python
   errIdPubli = "Falta idPublicacion en la URL"
   errIdCom = "Falta idComunidad en la URL"
   ```

### 3. Añadidas constantes para evitar duplicidad en `publicacionMeGusta_controller.py`.
Se ha realizado este cambio porque la duplicación de cadenas literales dificulta el mantenimiento y aumenta la deuda técnica.

  * **Archivo modificado:** `mymicroservice/comunidades/controller/publicacionMeGusta_controller.py`
  * **Solución:** Se han definido las siguientes constantes y se han sustituido en cada aparición:

   ```python
   errIdPubli = "Falta idPublicacion en la URL"
   errIdUs = "Falta idUsuario en el body"
   ```

### 5. Especificación de la excepción a capturar en `manage.py`.
Se ha realizado este cambio porque el uso de un bloque `except:` genérico captura todas las excepciones posibles, incluidas aquellas que no deberían ser manejadas en ese punto (como `SystemExit` o `KeyboardInterrupt`). Esto puede ocultar errores inesperados, dificultar la depuración y alterar el flujo normal de finalización del programa.

* **Archivo modificado:** `mymicroservice/manage.py`

* **Solución:** Se ha sustituido el `except:` genérico por `except socket.error:`, limitando la captura de errores únicamente a los problemas de red relacionados con la obtención de la IP local, que es el comportamiento esperado en este bloque.

**Código original:**
   ```python
   try:
               hostname = socket.gethostname()
               local_ip = socket.gethostbyname(hostname)
         except:
               local_ip = "127.0.0.1"
   ```

**Código refactorizado:**
   ```python
   try:
         hostname = socket.gethostname()
         local_ip = socket.gethostbyname(hostname)
      except socket.error:
         local_ip = "127.0.0.1"
   ```

### 6. Creación y uso de excepciones personalizadas para la lógica de negocio y errores de infraestructura.

Se ha realizado este cambio para mejorar la semántica, el manejo de errores y la mantenibilidad del código. El uso de la excepción genérica `Exception` dificultaba la identificación precisa del tipo de error ocurrido (por ejemplo, diferenciar entre un recurso no encontrado, un error de validación o un fallo en un servicio externo) y complicaba su tratamiento específico en capas superiores.

* **Archivos modificados:**
    * `mymicroservice/comunidades/exceptions.py` (Nuevo archivo)
    * `mymicroservice/comunidades/dao/comunidad_dao.py`
    * `mymicroservice/comunidades/dao/miembro_dao.py`
    * `mymicroservice/comunidades/dao/palabrasVetadas_dao.py`
    * `mymicroservice/comunidades/dao/personasVetadas_dao.py`
    * `mymicroservice/comunidades/dao/publicacion_dao.py`
    * `mymicroservice/comunidades/dao/publicacionMeGusta_dao.py`

* **Solución:**
    1.  Se ha creado un nuevo archivo `exceptions.py` para definir una jerarquía de excepciones personalizadas que heredan de `Exception`. Estas se dividen en errores de infraestructura (base de datos, servicios externos) y errores de reglas de negocio (parámetros faltantes, recurso no encontrado, duplicados).
    2.  Se han actualizado todos los archivos DAO (Data Access Object) para importar y lanzar estas nuevas excepciones específicas en lugar de la genérica `Exception`.

**Ejemplo de definición de excepciones personalizadas (`exceptions.py`):**

   ```python
   class ExternalServiceError(Exception):
      """Se lanza cuando un servicio externo (como el de artistas) devuelve un error."""
      pass

   class BusinessRuleError(Exception):
      """Clase base para errores de lógica de negocio (parámetros, no encontrado, etc.)."""
      pass

   class MissingParameterError(BusinessRuleError):
      """Se lanza cuando falta un parámetro obligatorio (ej: idComunidad)."""
      pass

   class NotFoundError(BusinessRuleError):
      """Se lanza cuando no se encuentra un recurso (ej: Usuario no encontrado)."""
      pass

   class AlreadyExistsError(BusinessRuleError):
      """Se lanza cuando algo ya existe (ej: Usuario ya es miembro, Ya ha dado me gusta)."""
      pass
   ```

Tras la corrección de estos *issues*, se ha logrado una mejora significativa en la calidad del código del microservicio de comunidades, reduciendo la complejidad y aumentando la seguridad y mantenibilidad del sistema. 

Podemos verlo en las siguientes gráficas:

![Issues resueltos en el microservicio Comunidades.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedComunidadGraf.png)
> **Figura 13.** _Gráfica de la evolución de los issues de la rama main en el microservicio Comunidades._

En la siguiente imagen se muestran los issues resueltos.
![Issues resueltos en el microservicio Comunidades.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedComunidad.png)
> **Figura 14.** _Issues resueltos en el microservicio Comunidades._

Por ultimo, se muestra el registro de commits realizados para solucionar los *issues* detectados:

![Commits fixed de issues del microservicio Comunidades.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/commitsSonnarComunidad.png)
> **Figura 15.** _Commits fixed de issues del microservicio Comunidades._

---
