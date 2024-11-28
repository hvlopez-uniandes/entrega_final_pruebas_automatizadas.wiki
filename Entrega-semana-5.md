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


## Listado de Escenarios

### 1. Funcionalidad Login
   - **EP001 - Debería permitir iniciar sesión con un usuario existente:** Probar si el sistema realiza en login correctamente al proporcionale credenciales válidas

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

---
## Pros y Contras de Kraken
### Pros
- Kraken permite realizar pruebas automatizadas con un lenguaje de especificación conocido como Cucumber, con herramientas ya existentes, lo que permite adaptarse rápidamente a la herramienta
- Kraken puede correr en varias plataformas como Windows y Linux, lo que facilita su uso
- Kraken incorpora Monkeys y la generación de valores aleatorios como parte de las funcionalidades, por lo que no se requiere instalar librerías adicionales para esto.
- Kraken genera un detalle de Pantallazos que permite tener un reporte de lo que ocurre durante las pruebas.
- Kraken además tiene funcionalidades para hacer testing en dispositivos Móviles android.

### Contras
- Kraken no posee una documentación extensiva, lo que dificulta un poco el aprendizaje o la resolución de problemas.
- Se requiere en algunos casos la instalación de ciertas dependencias aún cuando no se vayan a utilizar.
- En Windows existen ciertas limitaciones ya que ciertos comandos funcionan desde la consola de PowerShell o WSL, aunque la herramienta funciona en varios sistemas operativos.
- Los Logs de errores no son muy explicativos, por lo que encontrar un error puede ser algo más complicado
- un IDE como Visual Studio Code o WebStrom de IntelliJ no logran detectar la sintaxis de los features
- No se pudo encontrar un modo de ejecutar un feature especifico a través de la línea de comandos.

## Pros y Contras de Cypress

### Pros
- Cypress es una herramienta con una documentacion detallada y tutoriales de uso que facilitan el aprendizaje.
- Cypress presenta una herramienta gráfica para la creacion de proyectos nuevos y la ejecución de "Specs" directamente desde la interfaz gráfica
- El detalle de los errores es alto y permite entender los issues en las pruebas de manera más facil.
- La sintaxis de las funciones es fácil de entender para un desarrollador, por lo que su uso por parte de desarrolladores facilita la implementación.

### Contras
- Para utilizar algunas funcionalidades se requiere pagar el costo de la licencia Cloud.
- Se requiere un nivel medio o avanzado de Javascript para poder personalizar comandos de Cypress
- La Grabación de Videos no funciona desde la interfaz gráfica, por lo que se debe ejecutar en modo "headless" para tener la grabacion de las pruebas.
- Ciertos errores de Javascript ajenos a la aplicación impiden que la ejecución de una prueba se haga de manera completa, por lo que se requiere agregar una función que ignore ese error

---

### Conclusiones
Las herramientas utilizadas cumplen con las funcionalidades de ejecutar pruebas en aplicaciones web de manera consistente, aunque Cypress ha demostrado tener una documentación más amplia y ofrece una interfaz gráfica para realizar la ejecución de pruebas de un modo más intuitivo, lo que facilita la corrección de errores y la revisión de los pasos. Por otro lado, Kraken posee un lenguaje de especificación basado en Cucumber que es fácil de entender comparado con otras herramientas de testing.
