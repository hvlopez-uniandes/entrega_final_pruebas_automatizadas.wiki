# Listado de Escenarios:


1. EP002 - Debería permitir crear un post con un título y descripción (Aleatorio)
1. EP005 - Debería permitir al usuario editar un post existente (Aleatorio)
1. EP006 - Debería permitir despublicar un post existente (Aleatorio)
1. EP008 - Debería permitir crear un tag con datos válidos (A priori):
1. EP009 - Crear un nuevo tag con datos válidos desde la API de Mockaroo
1. EP010 - Crear un nuevo tag con descripcion
1. EP011 - Debería mostrar un error al intentar crear un tag sin datos (A priori)
1. EP011 - Debería permitir crear y visualizar una nueva página (Aleatorio)
1. EP012 - Crear un nuevo tag sin datos desde la API de Mockaroo
1. EP012 - Debería permitir ver una página existente en la lista de páginas (Aleatorio)
1. EP013 - Debería validar los detalles de una página existente (Aleatorio)
1. EP014 - Debería permitir crear un tag con slug válido (A priori)
1. EP014 - Debería permitir al usuario editar una página existente (Aleatorio)
1. EP015 - Debería permitir despublicar una página existente (Aleatorio)
1. EP016 - Debería sacar error al intentar editar una página con título de más de 255 carácteres (Aleatorio) 
1. EP016 - Debería permitir eliminar una página existente (Aleatorio)
1. EP017 - Crear un nuevo tag con menos de 191 caracteres en el campo slug (A priori)
1. EP020 - Debería permitir crear un tag con descripción válida (A priori)
1. EP023 - Debería mostrar un error al intentar crear un tag con descripción demasiado larga (A priori)
1. EP026 - Debería mostrar un error al intentar crear un tag con name demasiado largo (A priori)
1. EP029 - Debería permitir editar un tag existente (A priori)
1. EP030 - Editar información de un tag existente (Pseudo-aleatorio)
1. EP047 - Debería permitir crear una página con un título de menos de 255 carácteres (A-priori)
1. EP048 - No debería permitir crear una página con un título de más de 255 carácteres (Aleatorio)
1. EP049 - Debería validar que una página no se pueda crear con título vacío (Aleatorio)
1. EP050 - Debería validar que una página no se pueda crear con contenido vacío (Aleatorio)
1. EP051 - Debería permitir crear una página con fecha (A-priori)
1. EP052 - No debería permitir crear una página sin autor (A-priori)
1. EP053 - Debería permitir crear una página con fecha (Pseudo-aletorio)
1. EP054 - No debería permitir crear una página sin autor (Pseudo-aletorio)
1. EP055 - Debería permitir crear una página con un título de menos de 255 carácteres (Pseudo-aletorio)
1. EP056 - No debería permitir crear una página sin título y sin contenido (Aletorio)
1. EP057 - No debería permitir crear una página con un título con carácteres especiales (Aleatorio)
1. EP058 - No debería permitir crear una página con contenido con carácteres especiales (Aleatorio)
1. EP059 - Debería permitir al usuario editar una página existente y poner una fecha (A-priori)
1. EP060 - No debería permitir al usuario editar una página existente sin el título(Aleatorio)
1. EP061 - No debería permitir al usuario editar una página existente sin el contenido (Aleatorio)
1. EP062 - No debería permitir al usuario editar una página existente sin autor (A-priori)
1. EP063 - Debería permitir al usuario editar una página existente y poner una fecha (Pseudo-aletorio)
1. EP064 - No debería permitir al usuario editar una página existente sin autor (Pseudo-aletorio)
1. EP065 - No debería permitir al usuario editar una sin título y sin contenido (Aleatorio)
1. EP066 - Debería permitir al usuario editar una página existente con un título con carácteres especiales (Aleatorio)
1. EP067 - No debería permitir al usuario editar un Post existente con contenido con carácteres especiales(Aleatorio)
1. EP069 - Debería permitir crear un post con un título de menos de 255 carácteres (A-priori)
1. EP070 - No debería permitir crear un post con un título de más de 255 carácteres (Aleatorio)
1. EP071 - Debería validar que un post no se pueda crear con título vacío (Aleatorio)
1. EP072 - Debería validar que un post no se pueda crear con contenido vacío (Aleatorio)
1. EP073 - Debería permitir crear un post con fecha (A-priori)
1. EP074 - No debería permitir crear un post sin autor (A-priori)
1. EP075 - Debería permitir crear un post con fecha (Pseudo-aletorio)
1. EP076 - No debería permitir crear un post sin autor (Pseudo-aletorio)
1. EP077 - Debería permitir crear un post con un título de menos de 255 carácteres (Pseudo-aletorio)
1. EP078 - No debería permitir crear un post sin título y sin contenido (Aletorio)
1. EP079 - No debería permitir crear un post con un título con carácteres especiales (Aleatorio)
1. EP080 - Debería permitir crear un post con contenido con carácteres especiales (Aleatorio)
1. EP081 - No Debería permitir crear un post con título que supera el límite de caracteres (Aleatorio)
1. EP082 - No deberia permitir al usuario editar un post existente con un título que supera el límite de caracteres (Aleatorio)

# Estrategia de Pruebas: Creación de Datos

## Aspectos Clave:
Esta semana, la estrategia de pruebas fue ajustada para incluir el patrón **Page Objects**, centralizando y reutilizando las interacciones con las páginas bajo prueba. También se adoptó el enfoque **Given-When-Then**, que separa claramente la definición de los escenarios de prueba de la lógica implementada con Cypress. Esto no solo mejora la claridad y mantenimiento de las pruebas, sino que también simplifica la interpretación de los pasos individuales y permite una implementación más modular y organizada de las estrategias descritas a continuación.

- **Limitación en Ghost**: Durante la ejecución de las pruebas, es posible encontrar una restricción en Ghost que impide realizar más de 100 inicios de sesión por hora. Para mitigar este inconveniente, se reutiliza la sesión del primer inicio de sesión en las pruebas subsecuentes.

---

## Enfoques para la Creación de Datos

### Pool de Datos Predefinidos (A-Priori):
En la semana 7, al probar la aplicación Ghost, se utilizó un enfoque basado en **pool de datos predefinidos (A-Priori)**, en el cual se creó un conjunto de datos estático que incluye:

- Archivos `.json`.
- Datos generados manualmente directamente en el código.

Estos datos fueron organizados en:

- **Listas**.
- **Estructuras de objetos**.
- **Textos**.
- **Números**.

Este método tiene como característica principal su constancia, ya que las pruebas siempre utilizan los mismos datos. Los archivos `.json` fueron importados desde la carpeta "Fixture", donde se iteraron para cubrir diferentes casos de prueba. Asimismo, los datos definidos directamente en el código fueron manipulados de forma similar, utilizando listas para ejecutar múltiples iteraciones del mismo escenario de prueba.

---

### Datos Pseudo Aleatorios:
El enfoque de **datos pseudo aleatorios** combina la estructura predefinida con ligeras variaciones en los datos, lo que permite simular una mayor diversidad de casos y comportamientos. En este enfoque:

- Se utilizó **Mockaroo** para generar datos pseudo aleatorios a través de su API, creando un esquema personalizado con los campos necesarios para las pruebas. 
- Los datos fueron generados dinámicamente utilizando el esquema definido en Mockaroo y posteriormente recuperados mediante peticiones a su API para ser utilizados en las pruebas.

Esta estrategia permite probar el comportamiento de la aplicación con datos que aparentan ser aleatorios pero que se generan dentro de un conjunto controlado, manteniendo un balance entre variabilidad y consistencia.

---

### Datos Aleatorios:
Por último, se utilizó una estrategia basada en **datos aleatorios**, en la que los valores son generados dinámicamente utilizando la biblioteca **faker**. Este enfoque permite la creación de:

- **Números aleatorios**.
- **Cadenas de texto únicas**.
- **Estructuras de objetos complejas**.
- **Listas dinámicas**.

La generación de datos aleatorios introduce un elemento de variabilidad completo, permitiendo evaluar cómo responde la aplicación frente a entradas completamente impredecibles.
