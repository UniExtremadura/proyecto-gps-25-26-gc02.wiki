En este apartado se detalla la **integración de SonarQube en los microservicios del proyecto**, con el propósito de analizar la calidad del código, identificar vulnerabilidades y garantizar la aplicación de buenas prácticas de desarrollo.  

La incorporación de esta herramienta, en los repositorios de los microservicios, permite mantener un código más limpio, seguro y sostenible, facilitando la detección temprana de problemas y apoyando la mejora continua del proyecto.

---

# Microservicios analizados con SonarQube

## Frontend
En este microservicio se evalúa la calidad del código del cliente web, comprobando estructuras, patrones de diseño, mantenibilidad y posibles malas prácticas que puedan afectar al rendimiento o a la experiencia del usuario.

## Usuarios
Aquí se analiza la lógica relacionada con la gestión de usuarios, verificando la correcta implementación de validaciones, seguridad, manejo de datos sensibles y consistencia en las operaciones de autenticación y autorización.

## Contenido
En este microservicio se revisa la gestión del contenido, garantizando que las operaciones de creación, consulta y actualización se realicen siguiendo estándares de calidad y evitando problemas de integridad o rendimiento.

## Estadísticas

El análisis de este microservicio se centra en la calidad del código encargado de recopilar y procesar datos. SonarQube ayuda a detectar posibles cuellos de botella, cálculos redundantes o estructuras poco eficientes.

Se han arreglado todos los *issues* de severidad **High**. Como se puede observar en la gráfica, inicialmente eran 9:

![Issues resueltos en el microservicio Estadísticas.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/graficaEstadsiticas.png)
> **Figura .** _Gráfica de la evolución de los issues de la rama main._

En la siguiente imagen se muestra un resumen de los *issues* resueltos:

![Issues resueltos en el microservicio Estadísticas.](https://github.com/UniExtremadura/proyecto-gps-25-26-gc02/blob/main/imagenes/fixedEstadisticas.png)
> **Figura .** _Issues resueltos en el microservicio Estadísticas._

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

---
