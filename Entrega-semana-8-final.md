### Estrategias de Pruebas
[Estrategia Pruebas](https://uniandes-my.sharepoint.com/:b:/g/personal/hv_lopez_uniandes_edu_co/EQUkrmt2-y5Dn7h7YUxavfMBa2Dg_4MWkfhc_6XL5iP-8Q?e=ba6wd3)



### Video
[Enlace al Video](https://www.youtube.com/watch?v=cQxYrAzWqH0)



# Listado de Escenarios:


1. EP001 - Debería permitir crear un post con extracto (Aleatorio)
1. EP002 - Debería permitir crear un post con extracto (A-priori)
1. EP003 - Debería permitir crear un post con extracto (Pseudo-aleatorio)
1. EP004 - Debería permitir crear un post con tipo de acceso de post (Aleatorio)
1. EP005 - Debería permitir crear un post con tipo de acceso de post (A-priori)
1. EP006 - Debería permitir crear un post con tipo de acceso de post (Pseudo-aleatorio)
1. EP007 - Debería permitir al usuario editar una post existente con un post con extracto (Aleatorio)
1. EP008 - Debería permitir al usuario editar una post existente con un post con extracto (A-priori)
1. EP009 - Debería permitir al usuario editar una post existente con un post con extracto (Pseudo-aleatorio)
1. EP010 - Debería permitir al usuario editar una post existente y poner una fecha (Aleatorio)
1. EP011 - Debería permitir al usuario editar una post existente y poner una fecha (A-priori)
1. EP012 - Debería permitir al usuario editar una post existente y poner una fecha (Pseudo-aleatorio)
1. EP013 - Debería permitir crear una página con extracto (Aleatorio)
1. EP014 - Debería permitir crear una página con extracto (A-priori)
1. EP015 - Debería permitir crear una página con extracto (Pseudo-aleatorio)
1. EP016 - Debería permitir crear una página con tipo de acceso de una página (Aleatorio)
1. EP017 - Debería permitir crear una página con tipo de acceso de una página (A-priori)
1. EP018 - Debería permitir crear una página con tipo de acceso de una página (Pseudo-aleatorio)
1. EP019 - Debería permitir al usuario editar una página existente con un extracto  (Aleatorio)
1. EP020 - Debería permitir al usuario editar una página existente con un extracto (A-priori)
1. EP021 - Debería permitir al usuario editar una página existente con un extracto (Pseudo-aleatorio)
1. EP022 - Debería permitir al usuario editar una página existente con un tipo de acceso de una página (Aleatorio)
1. EP023 - Debería permitir al usuario editar una página existente con un tipo de acceso de una página (A-priori)
1. EP024 - Debería permitir al usuario editar una página existente con un tipo de acceso de una página (Pseudo-aleatorio)
1. EP025 - Debería permitir crear un post con un link de youtube (Pseudo-aleatorio)
1. EP026 - Debería permitir crear un post con un link de youtube (Aleatorio)
1. EP027 - Debería permitir crear un post con un link de youtube (A-priori)
1. EP028 - Debería permitir crear un post con un link de spotify (A-priori)
1. EP029 - Debería permitir crear un post con un link de spotify (Pseudo-aleatorio)
1. EP030 - Debería permitir crear un post con un link de spotify (Aleatorio)
1. EP031 - Debería mostrar un error al intentar EDITAR un miembro con un email en un formato inválido (A priori)
1. EP032 - Debería mostrar un error al intentar EDITAR un miembro con un email en un formato inválido (Pseudo-aleatorio)
1. EP033 - Debería mostrar un error al intentar EDITAR un miembro con un email en un formato inválido (aleatorio)
1. EP034 - Debería permitir CREAR exitosamente un nuevo miembro con un email y nombre válidos (Pseudo-aletorio)
1. EP035 - Debería permitir CREAR exitosamente un nuevo miembro con un email y nombre válidos (Aletorio)
1. EP036 - Debería mostrar un error al intentar CREAR un miembro con un email vacío (A priori)
1. EP037 - Debería mostrar un error al intentar CREAR un miembro con un email vacío (Pseudo-aleatorio)
1. EP038 - Debería mostrar un error al intentar CREAR un miembro con un email vacío (Aleatorio)

## Análisis de los pros/contras de las herramientas usadas
Kraken es útil para pruebas E2E gracias a su soporte multiplataforma y facilidad para manejar escenarios con archivos CSV, aunque tiene menos comunidad y ecosistema limitado frente a Cypress. Este último destaca por su robustez, excelente documentación y herramientas integradas, aunque consume más recursos y no soporta aplicaciones móviles.

Para validaciones visuales, Pixelmatch es rápido y ligero, ideal para cambios puntuales en UI, pero sensible a pequeños cambios. Resemble.js ofrece más flexibilidad y tolerancia a diferencias menores, siendo mejor para interfaces dinámicas, aunque requiere más configuración y recursos.

En la generación de datos, Faker es rápido para crear datos básicos y dinámicos, mientras que Mockaroo permite generar datos estructurados en varios formatos, ideal para escenarios apriori. Sin embargo, depende de una API externa.

En resumen, uso Cypress para pruebas web, Resemble.js para validaciones visuales complejas, Faker para datos simples, Mockaroo para estructuras específicas y Kraken para pruebas BDD o multiplataforma. Cada herramienta aporta según el contexto y objetivo

# Limitaciones, costos adicionales al presupuesto, ventajas, y desventajas del proceso de pruebas propuesto para las 8 semanas
### **Limitaciones**
- **Cobertura parcial:** Algunas funcionalidades menos críticas pueden quedar fuera del alcance del plan de pruebas debido a la prioridad otorgada a las funcionalidades core.
- **Complejidad de versiones:** Probar dos versiones (5.96 RC y 4.5) incrementa el esfuerzo necesario para garantizar estabilidad en ambas.
- **Dependencia de herramientas:** La estrategia depende de herramientas externas como ResembleJS, Backstop y Mockaroo, lo que aumenta el riesgo en caso de fallos o incompatibilidades.
- **Tiempo limitado:** El período de 8 semanas y la asignación de 64 horas por ingeniero pueden ser insuficientes para cubrir completamente los escenarios identificados.
- **Capacitación del equipo:** Si algún ingeniero no está familiarizado con las herramientas, se perderá tiempo valioso en capacitación.
- **Política BYOD:** Depender de equipos personales podría generar problemas de compatibilidad, desempeño o seguridad.
- **Ausencia de pruebas no funcionales:** La estrategia no incluye pruebas de rendimiento, seguridad o escalabilidad, que son críticas en aplicaciones de contenido.

---

### **Costos Adicionales al Presupuesto**
- **Infraestructura en la nube:** Si los entornos locales no son suficientes, se requerirán instancias EC2 u otros servicios que podrían generar gastos no previstos.
- **Licencias de herramientas:** Aunque se utilizan herramientas gratuitas, funcionalidades avanzadas de ResembleJS, Backstop o Cypress pueden requerir suscripciones.
- **Solución de problemas críticos:** La detección de defectos importantes podría demandar tiempo y recursos adicionales para solucionarlos.
- **Datos adicionales:** La necesidad de más datos pseudo-aleatorios mediante Mockaroo podría requerir licencias o cuotas de uso adicionales.
- **Soporte técnico:** Problemas técnicos con las herramientas utilizadas pueden implicar la contratación de soporte especializado.
- **Capacitación y tiempo de aprendizaje:** Si el equipo necesita formación adicional en herramientas como Kraken o Faker, se generarán costos indirectos por pérdida de tiempo productivo.

---

### **Ventajas**
- **Automatización robusta:** El 91% de las pruebas automatizadas reduce el tiempo de ejecución y aumenta la repetibilidad y fiabilidad de los resultados.
- **Enfoque en calidad visual:** La validación de regresión visual asegura consistencia en la experiencia del usuario entre versiones.
- **Cobertura integral de casos funcionales:** La estrategia cubre al menos el 95% de los casos identificados, reduciendo el riesgo de errores funcionales críticos.
- **Equipo experimentado:** Los ingenieros QA senior tienen experiencia suficiente para gestionar escenarios complejos y manejar herramientas avanzadas.
- **Optimización de recursos:** La política BYOD elimina la necesidad de inversiones en hardware adicional.
- **Documentación completa:** El registro detallado de pruebas exploratorias y defectos detectados facilita la trazabilidad y priorización de problemas.
- **Adaptabilidad:** Las pruebas con datos aleatorios y pseudo-aleatorios aseguran que el sistema maneje entradas diversas y extremas.

---

### **Desventajas**
- **Sobrecarga del equipo:** La alta carga de trabajo en un periodo relativamente corto puede comprometer la calidad del análisis y resolución de problemas.
- **Dependencia tecnológica:** El éxito del plan depende en gran medida del correcto funcionamiento de las herramientas seleccionadas.
- **Falta de enfoque en pruebas no funcionales:** No se aborda el rendimiento, seguridad y otros aspectos críticos, lo que puede generar problemas en producción.
- **Riesgo de retrasos:** La detección de defectos críticos puede retrasar las pruebas subsiguientes y afectar el cronograma.
- **Costo de defectos no detectados:** Problemas menores o secundarios que no sean detectados podrían aumentar los costos de mantenimiento post-producción.
- **Complejidad en la gestión de múltiples herramientas:** El uso de varias herramientas puede generar redundancias o problemas de integración entre ellas.
