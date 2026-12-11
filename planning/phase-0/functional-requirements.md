# Requisitos funcionales

Las capacidades RF-01 a RF-11 están confirmadas para el MVP. El orden de trabajo es **propuesto**. P0 habilita el recorrido de lectura y el ciclo editorial básico. P1 completa el mismo MVP con gestión y funciones de recuperación o difusión. Las reglas etiquetadas como propuestas deben validarse antes de implementarlas. Una dependencia indica la capacidad que debe estar disponible para completar el requisito.

| ID | Módulo y funcionalidad | Reglas de negocio y restricciones | Dependencias | Prioridad | Historia |
| --- | --- | --- | --- | --- | --- |
| RF-01 | Landing y exploración pública | Una persona sin cuenta puede llegar al catálogo y leer publicaciones públicas. Propuesta: los borradores y las propuestas se mantienen fuera del catálogo. | RF-04, RF-05 | P0 | HU-01 |
| RF-02 | Registrar, autenticar y gestionar la cuenta | Propuesta: la persona autenticada puede actualizar sus datos de cuenta y cerrar su sesión. Alta, recuperación y eliminación requieren definir alcance y tratamiento de datos en PROD-04. | RNF-01, RNF-04 | P0 | HU-02 |
| RF-03 | Mostrar perfiles públicos de usuarios y autores | El perfil permite encontrar al autor desde su publicación. Propuesta: separar los datos públicos elegidos de los datos privados de cuenta. Visibilidad y atribución tras cambios de cuenta quedan en PROD-04. | RF-02, RF-10 | P1 | HU-03 |
| RF-04 | Navegar por categorías, temas, subtemas y etiquetas | La organización prescinde de niveles de dificultad. Propuesta: mostrar la ruta temática y mostrar publicaciones asociadas al navegar por una etiqueta. La asignación múltiple y la administración de la taxonomía quedan pendientes. | RF-05 | P0 | HU-04 |
| RF-05 | Crear, editar y leer publicaciones bilingües | Admitir imágenes, fragmentos de código, videos externos, referencias oficiales y enlaces internos. Política de traducción y visibilidad por idioma en PROD-03. Formatos y enlaces en PROD-06. | RF-02, RF-09 | P0 | HU-05A, HU-05B |
| RF-06 | Buscar y compartir publicaciones | Propuesta: la búsqueda pública devuelve contenido publicado y compartir genera un enlace que puede abrirse sin iniciar sesión. Campos indexados, filtros e idioma quedan en PROD-03 y PROD-06. | RF-01, RF-04, RF-05 | P1 | HU-06A, HU-06B |
| RF-07 | Guardar y recuperar publicaciones | Propuesta: la colección es privada, un artículo aparece una vez por cuenta y se puede quitar. Queda pendiente qué mostrar si pierde visibilidad. | RF-02, RF-05 | P1 | HU-07 |
| RF-08 | Enviar propuestas de contribución o corrección | Propuesta: una persona autenticada puede relacionar una propuesta con la publicación y la revisión que consultó. Alcance de contribuciones nuevas y edición de envíos en PROD-05. | RF-02, RF-05, RF-10 | P0 | HU-08 |
| RF-09 | Revisar, aprobar y rechazar | Propuesta: un revisor autorizado registra la decisión y su motivo. El efecto de aprobar, la autoprobación y las propuestas concurrentes quedan en PROD-05. | RF-02, RF-08 | P0 | HU-09A, HU-09B, HU-09C |
| RF-10 | Conservar historial y atribución | Registrar autores, contribuyentes y fechas de actualización. Propuesta: conservar evidencia básica de los cambios aplicados y sus actores. Alcance, visibilidad y retención en PROD-04 y PROD-05. | RF-05, RF-09 | P0 | HU-10 |
| RF-11 | Administrar usuarios y contenido | Propuesta: separar permisos administrativos y editoriales y registrar acciones sensibles. Catálogo de acciones, reversión y efectos sobre atribución en PROD-04 y PROD-05. | RF-02, RF-05, RF-10 | P1 | HU-11 |

Las dependencias de RF-05, RF-08, RF-09 y RF-10 describen un mismo ciclo. Para planificar incrementos, se propone probar primero creación y lectura con datos preparados y después recorrer la propuesta, revisión, publicación e historial de extremo a extremo.

## Transiciones por validar

| Situación | Resultado provisional | Pendiente |
| --- | --- | --- |
| Se guarda una edición de una publicación pública. | La versión pública sigue disponible mientras se decide el cambio. | Decidir quién puede aplicar cambios directos y qué se entiende por revisión. |
| Se registra un rechazo. | El registro de la propuesta conserva la decisión y la publicación sigue como estaba. | Acordar visibilidad del motivo y posibilidad de reenviar. |
| Se aprueba una propuesta sobre una versión desactualizada. | La revisión identifica la diferencia antes de aplicar el cambio. | Acordar resolución y unidad de concurrencia. |
| Se despublica contenido. | Deja de estar disponible en los recorridos públicos. | Acordar efecto sobre enlaces, guardados y retención. |

Las reglas pendientes se resuelven en [alcance](product-scope.md), se traducen en escenarios en [historias](user-stories.md) y se contrastan con [seguridad](security-design.md) antes de cerrar su diseño.
