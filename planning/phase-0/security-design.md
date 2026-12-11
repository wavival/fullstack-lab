# Diseño de seguridad

Esta guía deja el modelo de amenazas y la selección de controles para el trabajo manual. Los activos y escenarios son candidatos de análisis. El alcance confirmado y las políticas abiertas están en [alcance del producto](product-scope.md).

## Activos candidatos

| Activo | Pregunta para completar | Referencia |
| --- | --- | --- |
| Datos de cuenta, credenciales y material de sesión | ¿Qué datos se guardan, dónde residen y quién puede acceder? | RF-02, RNF-01, RNF-04 |
| Perfiles y colecciones de guardados | ¿Qué campos son públicos y cómo se comprueba su separación de los privados? | RF-03, RF-07 |
| Publicaciones, borradores y traducciones | ¿Qué material puede ver cada actor en cada estado? | RF-05, PROD-03, PROD-05 |
| Propuestas, decisiones, contribuciones e historial | ¿Qué evidencia se conserva para investigar un cambio y quién puede consultarla? | RF-08 a RF-11 |
| Medios, registros, configuración y respaldos | ¿Quién administra cada activo y qué exposiciones o pérdidas afectarían al producto? | ARQ-03, ARQ-05, RNF-07, RNF-09 |

Anotar para cada activo propietario, origen, destino y necesidades de confidencialidad, integridad y disponibilidad. Completar clasificación y retención junto con PROD-04.

## Límites de confianza

Sobre el diagrama de [arquitectura](architecture.md), marcar los límites que se confirmen al decidir ARQ-01 a ARQ-05. Los candidatos incluyen navegador y superficies públicas, aplicación y backend, backend y persistencia, interfaces editoriales y de administración, infraestructura y proveedores de medios. Para cada cruce, completar origen, destino, datos, identidad presentada, quién autoriza, qué asume cada lado y dónde queda evidencia.

## Modelado de amenazas

Usar STRIDE como método candidato. En cada flujo, examinar suplantación, manipulación, repudio, divulgación, denegación de servicio y elevación de privilegios. Determinar cuáles aplican y explicar por qué. Justificar impacto y probabilidad con el contexto del activo y del entorno. Mantener abierta la priorización hasta reunir evidencia.

| Escenario candidato | Activo o límite | Pregunta de riesgo | Impacto, probabilidad, control y verificación |
| --- | --- | --- | --- |
| Una cuenta accede a un guardado ajeno o a un borrador. | API, datos privados | ¿Dónde se comprueba la visibilidad y la pertenencia del recurso? | Pendiente. |
| Una acción editorial se atribuye al actor equivocado o se pierde al publicar. | Revisión, historial | ¿Qué evidencia permitiría reconstruir el cambio y con qué garantías? | Pendiente. |
| Una publicación incorpora recursos externos o contenido aportado por un autor. | Superficie pública, terceros | ¿Qué datos y comportamientos cruzan ese límite y cómo se validarán? | Pendiente. |
| Una cuenta cambia de rol, pierde acceso o se recupera. | Identidad y administración | ¿En qué momento surte efecto el cambio y cómo se comprueba? | Pendiente. |
| Una dependencia o respaldo deja de estar disponible. | Infraestructura y datos | ¿Cuál es el impacto y cómo se ensayará la recuperación? | Pendiente. |

## Autenticación, autorización y controles

- **Autenticación.** Completar alta, inicio y cierre de sesión, recuperación, revocación y gestión de sesiones. Registrar alternativas, amenazas mitigadas y evidencia prevista. Resolver con ARQ-02.
- **Autorización.** Construir una matriz de actor, acción, recurso, propiedad, estado y permiso. Considerar visitante, titular de cuenta, autor, contribuyente, revisor y administrador como actores del ejercicio. Decidir qué papeles forman roles y cuáles dependen de la relación con el recurso. Vincular cada permiso con escenarios permitidos y denegados.
- **OWASP.** Consultar el OWASP Top 10 y OWASP API Security Top 10 para clasificar riesgos relevantes. Evaluar OWASP ASVS como catálogo de verificación. Registrar versión, referencia concreta, aplicabilidad y evidencia para cada entrada elegida.
- **Controles.** Evaluar autenticación y sesión, autorización, validación y presentación de contenido, medios externos, gestión de secretos, registros, copias y respuesta a incidentes. Para cada control elegido, anotar riesgo, propietario, punto de aplicación, verificación, estado y riesgo residual.

Revisar el registro después de resolver PROD-03 a PROD-06 y cada vez que cambien los límites de confianza. Llevar la evidencia de controles aprobados a la [Definition of Done](definition-of-done.md).
