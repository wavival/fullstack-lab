# Definition of Done

## Cierre de fase 0

| Criterio verificable | Evidencia |
| --- | --- |
| Los nueve documentos tienen el alcance solicitado y usan los mismos IDs de decisiones y requisitos. | Revisión de archivos, enlaces relativos y referencias RF, HU, RNF, PROD y ARQ. |
| Cada capacidad del MVP tiene requisito e historia, y los escenarios pendientes identifican su decisión faltante. | [Requisitos](functional-requirements.md) e [historias](user-stories.md). |
| Los estados de las decisiones y las exclusiones del MVP se pueden identificar. | [Alcance](product-scope.md), [arquitectura](architecture.md) y [requisitos no funcionales](non-functional-requirements.md). |
| Los espacios de investigación, diseño y revisión manual tienen preguntas y entregables claros. | [Análisis competitivo](competitive-analysis.md), [arquitectura](architecture.md), [datos](database-design.md) y [seguridad](security-design.md). |
| Licencias definitivas y validación externa figuran como decisiones abiertas. | PROD-01 y PROD-02. |

## Criterios propuestos para incrementos de implementación

Marcar cada criterio con evidencia reproducible. Cuando un criterio no aplique al cambio, explicar por qué. Cuando aplique y falte evidencia, registrarlo como pendiente.

| Área | Criterio de finalización | Evidencia |
| --- | --- | --- |
| Funcional | Los RF afectados tienen escenarios Given, When, Then acordados. Los recorridos normales, fallos esperados y cambios de permisos o visibilidad cumplen su resultado. | Historias, pruebas y demostración reproducible. |
| Técnica | Las pruebas aplicables de backend, componentes y recorridos de extremo a extremo pasan. Se ejecutan las verificaciones de tipos, lint y build cuando estén disponibles. | Resultado de Pytest con Pytest-Django, Vitest con React Testing Library y Playwright, según las capas afectadas. Adjuntar resultados de CI aplicables. |
| Datos y operación | Se verifican restricciones, concurrencia, recuperación o compatibilidad cuando el cambio las afecta. | Casos sobre datos representativos y evidencia del ensayo acordado. |
| Documental | Los cambios de comportamiento, contrato, decisiones y procedimientos quedan reflejados en los documentos afectados. | Diff de documentación, ADR cuando corresponda y OpenAPI revisado si cambia el contrato. |
| Seguridad y privacidad | Los riesgos afectados tienen controles y criterios de aceptación revisados. Se comprueba el acceso permitido, el denegado y el tratamiento de datos. | Registro de amenazas y resultados de verificación vinculados con RNF-01 y RNF-04. |
| Calidad de uso | Se comprueban accesibilidad, compatibilidad y comportamiento por idioma según los criterios acordados para el cambio. | Resultados del recorrido y del entorno elegidos según RNF-03, RNF-08 y PROD-03. |

Para declarar listo el MVP, recorrer RF-01 a RF-11, validar los RNF acordados y revisar la evidencia de publicación con las decisiones PROD aplicables. Registrar para cada verificación el requisito, escenario, versión o entorno, resultado y ubicación de la evidencia. El cierre de fase 0 verifica la planificación. La evidencia de implementación y validación externa se obtiene en sus fases correspondientes.
