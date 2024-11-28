## Listado de Funcionalidades:

1. ### Login
Esta funcionalidad permite la autenticación de un usuario en Ghost Admin y es requerida para cualquier acción dentro de la aplicación

2. ### Post 
Esta funcionalidad permite la visualización, creación, modificación, eliminación y en general la administración de las Publicaciones o "Post" dentro de Ghost Admin, los cuales son contenido en texto e imágenes generados por un autor sobre un tema en particular orientado a una audiencia específica o bien para el público en general.

3. ### Tag
Permite la visualización, creación, modificación, eliminación y en general la administración de las etiquetas o "Tags" asociados a un Post o Publicación dentro de Ghost. Los tags permiten "clasificar" el contenido de acuerdo a categorías para su búsqueda.

4. ### Página
Esta funcionalidad permite la visualización, creación, modificación, eliminación y en general la administración de las Páginas o "Pages", las cuales son vistas adicionales personalizadas que pueden agregarse a un sitio en Ghost, las cuales se pueden acceder desde un menú superior en la página y que pueden mostrar otros posts o contenido en particular.

5. ### Miembros
Esta funcionalidad permite la visualización, creación, modificación, eliminación y en general la administración de Miembros, los cuales son usuarios con acceso al contenido publicado en el Sitio generado por Ghost.

6. ### Configuracion General
Esta funcionalidad permite ajustar valores que afectan el comportamiento y la visualización del contenido 

***

## Listado de Escenarios (Version RC)

### 2. Funcionalidad Post
   - **EP002 - Debería permitir crear un post con un título y descripción aleatoria:** Probar si el sistema permite crear un post correctamente con datos aleatorios
   - **EP003 - Debería mostrar los posts creados en la lista de posts:** Probar si Ghost Muestra una lista de los Posts Creados hasta el momento.
   - **EP004 - Debería visualizar un post y validar título y contenido:** Probar si Ghost muestra un Post y su contenido
   - **EP005 - Debería permitir al usuario editar un post existente:** Probar si un usuario autenticado puede cambiar partes de un Post.
   - **EP006 - Debería permitir despublicar un post existente:** Probar si un usuario autenticado puede "quitar" un post de la lista de los Posts que están publicados. En ciertos casos los posts pueden ser creados pero se mantienen como "Borradores" que no son visibles para los usuarios.
   - **EP007 - Debería permitir al usuario eliminar un post existente:** Probar si un usuario autenticado puede borrar por completo un Post y su contenido. Esta acción es diferente a Despublicar.

### 3. Funcionalidad Tag
   - **EP008 - Debería permitir crear y visualizar un nuevo tag:** Probar si un usuario autenticado puede ver las etiquetas y crear nuevas.
   - **EP009 - Debería permitir editar un tag existente:** Probar si un usuario autenticado puede cambiar el nombre o el "slug" de una etiqueta existente.
   - **EP010 - Debería permitir eliminar un tag y verificar que ya no esté en la lista:** Probar si un usuario autenticado puede borrar por completo una etiqueta.

### 4. Funcionalidad Página
   - **EP011 - Debería permitir crear y visualizar una nueva página**: Probar si un usuario autenticado puede ver y crear páginas nuevas que puedan ser agregadas a las existentes en el sitio
   - **EP012 - Debería permitir ver una página existente en la lista de páginas**: Probar si un usuario autenticado puede abrir una página específica.
   - **EP013 - Debería validar los detalles de una página existente**: Probar si un usuario autenticado puede ver detalles de una página específica, como son la URL de la página, la fecha de su publicación, etiquetas, nivel de acceso, entre otros.
   - **EP014 - Debería permitir al usuario editar una página existente**: Probar si un usuario autenticado puede hacer modificaciones en el contenido o los detalles de una página.
   - **EP015 - Debería permitir despublicar una página existente**: Probar si un usuario autenticado puede "quitar" una página de la lista de páginas que están publicados. En ciertos casos las páginas pueden ser creadas pero se mantienen como "Borradores" que no son visibles dentro del sitio.
   - **EP016 - Debería permitir eliminar una página existente**: Probar si un usuario autenticado puede borrar completamente todo el contenido de una página.

### 5. Funcionalidad Miembro
   - **EP017 - Debería permitir crear y visualizar un nuevo miembro**: Probar que un usuario autenticado pueda agregar nuevos miembros
   - **EP018 - Debería permitir ver la lista de miembros**: Probar que un usuario autenticado pueda Ver la lista de todos los miembros
   - **EP019 - Debería permitir al usuario editar un miembro existente**: Probar que un usuario autenticado cambiar el nombre o correo de un miembro existente.
   - **EP020 - Debería permitir eliminar un miembro existente**: Probar que un usuario autenticado puede borrar por completo un miembro lo que también elimina su acceso.

### 6. Configuración General
   - **EP021 - Debería permitir al usuario cambiar la configuración general del sitio y guardar los cambios**: Probar que un usuario autenticado puede modificar alguno de los valores de la configuración de Ghost y guardar los cambios correctamente. 

***

## Listado de Escenarios (Version Base)

### 2. Funcionalidad Post
   - **EP002 - Debería permitir crear un post con un título y descripción aleatoria:** Probar si el sistema permite crear un post correctamente con datos aleatorios

   - **EP005 - Debería permitir al usuario editar un post existente:** Probar si un usuario autenticado puede cambiar partes de un Post.

   - **EP007 - Debería permitir al usuario eliminar un post existente:** Probar si un usuario autenticado puede borrar por completo un Post y su contenido. Esta acción es diferente a Despublicar.

### 3. Funcionalidad Tag
   - **EP008 - Debería permitir crear y visualizar un nuevo tag:** Probar si un usuario autenticado puede ver las etiquetas y crear nuevas.

   - **EP010 - Debería permitir eliminar un tag y verificar que ya no esté en la lista:** Probar si un usuario autenticado puede borrar por completo una etiqueta.

### 4. Funcionalidad Página
   - **EP011 - Debería permitir crear y visualizar una nueva página**: Probar si un usuario autenticado puede ver y crear páginas nuevas que puedan ser agregadas a las existentes en el sitio

   - **EP014 - Debería permitir al usuario editar una página existente**: Probar si un usuario autenticado puede hacer modificaciones en el contenido o los detalles de una página.

### 5. Funcionalidad Miembro
   - **EP017 - Debería permitir crear y visualizar un nuevo miembro**: Probar que un usuario autenticado pueda agregar nuevos miembros

   - **EP020 - Debería permitir eliminar un miembro existente**: Probar que un usuario autenticado puede borrar por completo un miembro lo que también elimina su acceso.

### 6. Configuración General
   - **EP021 - Debería permitir al usuario cambiar la configuración general del sitio y guardar los cambios**: Probar que un usuario autenticado puede modificar alguno de los valores de la configuración de Ghost y guardar los cambios correctamente. 

***

### Pros y Contras de PixelMatch y ResembleJS

### Pros
**PixelMatch:**
- **Ligero y rápido**: Ideal para tareas simples y entornos con limitaciones de recursos.
- **Alta precisión**: Detecta diferencias sutiles en píxeles con parámetros ajustables.
- **Fácil de integrar**: Compatible con flujos personalizados y herramientas como Puppeteer o Playwright.
- **Simplicidad**: Requiere una configuración mínima.

**ResembleJS:**
- **Flexibilidad en la Configuración**: Permite configurar umbrales de tolerancia para detectar diferencias más significativas o ignorar pequeños cambios.
- **Reportes Detallados**: Genera un informe visual con las áreas de diferencia resaltadas, haciendo más claro dónde están los cambios.
- **Fácil Integración**: Compatible con muchas herramientas de prueba automatizada como Cypress.
- **Soporte para Comparaciones No Exactas**: Útil cuando se espera algún grado de variación en las imágenes debido a diferencias en los navegadores o sistemas operativos.
- **Personalización**: Permite configurar cómo se identifican y destacan las diferencias, ajustándose a distintos casos de prueba.

### Contras
**PixelMatch:**
- **Sin interfaz gráfica**: No incluye reportes visuales, requiere scripts adicionales.
- **Limitado en escalabilidad**: No es adecuado para manejar un gran número de capturas.
- **Funcionalidades básicas**: Carece de soporte para flujos de trabajo avanzados o múltiples resoluciones.

**ResembleJS:**
- **Rendimiento**: Puede ser más lento en imágenes grandes o en comparaciones complejas debido a la cantidad de análisis detallado que realiza.
- **Requiere Node.js**: Es necesario un entorno Node.js para utilizar la herramienta, lo que puede no ser ideal en ciertos sistemas o proyectos.
- **Menos Optimizado para Grandes Volúmenes**: Si necesitas comparar cientos o miles de imágenes, podría no ser la opción más eficiente.
- **Documentación Limitada**: La documentación no siempre cubre casos avanzados, lo que puede requerir exploración adicional.

### Conclusión
- Usa ResembleJS si necesitas una herramienta flexible que tolere pequeñas diferencias y genere reportes detallados..  
- Opta por PixelMatch si valoras el rendimiento y la comparación exacta de imágenes en proyectos donde las imágenes deben ser idénticas.

***

### Estrategias de Pruebas
[Estrategia 1](https://uniandes-my.sharepoint.com/:w:/g/personal/hv_lopez_uniandes_edu_co/EfUJwU-_tdlDtkTijxh2XL8B9GVSBT4MAwS6DPOxnF2b7w?e=9ZTqkm)

[Estrategia 2](https://uniandes-my.sharepoint.com/:w:/g/personal/hv_lopez_uniandes_edu_co/ESMMJnhcQ05ArcnAyAXsrhsB_2IndTXqkDfnv-XsyLNCww?e=Ll9mkA)


### Video
[Enlace al Video](https://www.youtube.com/watch?v=cQxYrAzWqH0)



