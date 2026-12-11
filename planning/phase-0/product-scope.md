# Alcance del producto

## Problema y propósito

Quien aprende ingeniería de software suele encontrar conceptos aislados y ejemplos breves. Aplicarlos a un problema real exige entender cuándo sirven, qué decisiones implican y dónde verificar los detalles. Esta es la hipótesis de partida del proyecto. Su frecuencia y relevancia para el público quedan pendientes de validación externa.

El producto será una plataforma colaborativa de conocimiento técnico aplicado a la ingeniería de software. También servirá como proyecto personal de aprendizaje mediante el diseño y desarrollo manual de un producto completo.

## Público objetivo

| Público | Necesidad que se propone atender |
| --- | --- |
| Estudiantes de programación | Conectar conceptos aprendidos en clase o cursos con situaciones de desarrollo reales. |
| Aspirantes a ingenieros de software | Entender cómo se relacionan prácticas, decisiones y herramientas dentro de un proyecto. |
| Desarrolladores | Profundizar en un tema, contrastar enfoques y compartir correcciones sustentadas. |

## Principios confirmados

- Acceso gratuito y exploración pública sin cuenta.
- Proyecto open source. La licencia definitiva y su alcance están pendientes. El repositorio ya contiene un archivo MIT. Antes de publicar, confirmar cómo se aplicará o revisará esa licencia para código, contenido y aportes.
- Contenido en español e inglés, organizado por categorías, temas y subtemas, con etiquetas y enlaces relacionados. La taxonomía prescinde de niveles de dificultad.
- Explicaciones profundas apoyadas, según el tema, en ejemplos reales, analogías, recursos visuales y referencias oficiales.
- Colaboración con revisión editorial, historial básico y atribución de autores y contribuyentes.

## Propuesta de valor preliminar

Una persona puede partir de un concepto, ver cómo se aplica en un caso concreto y seguir enlaces a temas relacionados o fuentes oficiales. Puede compartir lo aprendido y proponer una corrección que quede atribuida tras la revisión. El [análisis competitivo](competitive-analysis.md) y la validación con lectores y colaboradores servirán para comprobar si ese recorrido les aporta valor.

## Alcance confirmado del MVP

| Módulo | Capacidad | Trazabilidad |
| --- | --- | --- |
| Entrada y exploración | Landing, lectura y navegación pública, taxonomía, etiquetas, enlaces internos, búsqueda y compartir. | RF-01, RF-04, RF-06 |
| Cuenta y perfil | Registro, autenticación, gestión de la cuenta y perfiles públicos de usuarios y autores. | RF-02, RF-03 |
| Publicaciones | Crear y editar, publicar contenido en español e inglés y admitir imágenes, código, videos externos y referencias oficiales. | RF-05 |
| Lectura personal | Guardar y recuperar publicaciones desde la cuenta. | RF-07 |
| Colaboración | Proponer contribuciones y correcciones, revisar, aprobar o rechazar con historial básico y atribución. | RF-08, RF-09, RF-10 |
| Administración | Gestionar usuarios y contenido. | RF-11 |

Ejercicios interactivos, evaluaciones, comentarios, gamificación, seguimiento del aprendizaje, integraciones del producto con GitHub, inteligencia artificial y RAG corresponden a fases posteriores. GitHub y GitHub Actions sí forman parte del stack de desarrollo.

## Decisiones abiertas

| ID | Estado | Decisión y evidencia esperada |
| --- | --- | --- |
| PROD-01 | Pendiente | Validar externamente el problema, el público y la propuesta de valor mediante observaciones y entrevistas. |
| PROD-02 | Pendiente | Definir licencias para código, contenido y contribuciones, y conciliar la decisión con el archivo MIT existente. |
| PROD-03 | Pendiente | Decidir si cada publicación requiere ambas versiones desde el inicio. Definir qué ocurre al faltar una traducción y si el bilingüismo también cubre toda la interfaz. |
| PROD-04 | Pendiente | Acordar datos visibles en perfiles, gestión de cuentas, efectos de suspender o eliminar cuentas y conservación de atribución. |
| PROD-05 | Pendiente | Acordar permisos, transición a publicación, efectos de aprobar una corrección y tratamiento de revisiones simultáneas. |
| PROD-06 | Pendiente | Acordar alcance de búsqueda, formatos, proveedores de video, reglas de referencias y comportamiento de enlaces ante cambios de publicación. |

Usar **confirmado** para lo establecido en el encargo, **propuesto** para una opción o criterio provisional, y **pendiente** para lo que requiere decisión o evidencia. Mantener estos estados al actualizar los [requisitos funcionales](functional-requirements.md) y las [historias](user-stories.md).
