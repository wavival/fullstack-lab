# Diseño de base de datos

PostgreSQL está confirmado. Los modelos conceptual, lógico y físico quedan pendientes de desarrollo manual. Partir de las historias y de ejemplos de datos, resolver las reglas de negocio y después decidir cómo representarlas.

## Modelo conceptual

### Inventario de conceptos candidatos

| Conceptos a evaluar | Referencia | Pregunta |
| --- | --- | --- |
| Cuenta, perfil, autor, contribuyente y revisor | RF-02, RF-03, RF-10, RF-11 | ¿Cuáles tienen identidad propia y cuáles representan responsabilidades de una cuenta? |
| Categoría, tema, subtema y etiqueta | RF-04 | ¿Qué relaciones son jerárquicas y en cuáles se admite clasificación múltiple? |
| Publicación, versión lingüística, recurso y enlace interno | RF-05, RF-06 | ¿Qué conserva identidad al editar, traducir o retirar contenido? |
| Guardado | RF-07 | ¿Qué necesita recordar un lector al guardar un contenido con variantes de idioma? |
| Propuesta, decisión editorial, revisión y atribución | RF-08 a RF-10 | ¿Qué hechos son independientes y cuáles deben conservarse juntos? |
| Acción administrativa | RF-11 | ¿Qué acciones se deben reconstruir y con qué información? |

### Registro de relaciones

Completar por cada relación. Argumentar el mínimo y el máximo en **ambos** sentidos a partir de ejemplos. Revisar si una categoría puede existir vacía, si una publicación admite varias ubicaciones, si un autor puede compartir autoría y qué ocurre al actualizar una publicación mientras hay una propuesta abierta.

| Relación candidata | Entidad A y cardinalidad hacia B | Entidad B y cardinalidad hacia A | Regla y ejemplo límite |
| --- | --- | --- | --- |
| Publicación e idioma | Por decidir | Por decidir | Resolver PROD-03. |
| Publicación y taxonomía | Por decidir | Por decidir | Revisar RF-04. |
| Cuenta y publicación guardada | Por decidir | Por decidir | Revisar RF-07 y retirada de contenido. |
| Propuesta y revisión | Por decidir | Por decidir | Resolver PROD-05. |
| Revisión y atribución | Por decidir | Por decidir | Revisar RF-10 y tratamiento tras supresión de cuenta. |

## Modelo lógico

| Elemento | Completar manualmente | Validación |
| --- | --- | --- |
| Entidades y atributos | Nombres, significado, identificadores, obligatoriedad, dominio y propietario. | Cada atributo responde a una necesidad verificable. |
| Relaciones | Cardinalidad, claves candidatas, claves primarias y foráneas cuando proceda. | El esquema expresa las relaciones del modelo conceptual. |
| Restricciones | Unicidad, integridad referencial, valores admitidos y reglas de cambio o eliminación. | Probar guardados repetidos, traducción faltante, enlaces retirados y cambios concurrentes en el flujo editorial. |
| Normalización | Registrar dependencias funcionales, examinar 1FN a 3FN y justificar cualquier excepción. | Usar ejemplos de inserción, actualización y borrado para identificar anomalías. |
| Ciclo de vida | Distinguir persistencia operativa, historial, datos privados y retención. | Razonar sobre PROD-04, PROD-05 y RNF-04 juntos. |

## Modelo físico

| Tema | Espacio de decisión y evidencia |
| --- | --- |
| Mapeo a PostgreSQL | Completar tipos, nulabilidad y restricciones tras validar el modelo lógico. |
| Consultas e índices | Identificar recorridos representativos de catálogo, búsqueda, guardados y revisión. Justificar índices con volumen esperado y planes de consulta medidos cuando exista un prototipo manual. |
| Cambios concurrentes | Identificar invariantes editoriales, transacciones candidatas y casos de interrupción o reintento. Elegir una estrategia y describir cómo comprobarla. |
| Operación | Conciliar copia, restauración y retención con RNF-04 y RNF-07. |
| Evolución | Registrar estrategia para cambios de esquema, compatibilidad y reversión conforme evolucione el proyecto. |

Entregables manuales: diagrama conceptual, modelo lógico con diccionario y restricciones justificadas, y diseño físico revisado frente a [arquitectura](architecture.md) y [seguridad](security-design.md). Conservar cada decisión con sus RF relacionados y ejemplos de validación.
