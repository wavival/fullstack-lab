# Arquitectura

## Stack confirmado

| Área | Tecnologías y prácticas |
| --- | --- |
| Landing | Astro y TypeScript |
| Aplicación web | React, Vite y TypeScript |
| Diseño y estilos | Atomic Design, Tailwind CSS, librería en React y TypeScript, catálogo en Storybook |
| API y persistencia | Python, Django, Django REST Framework y PostgreSQL |
| Documentación y contrato | Markdown, Astro Starlight, OpenAPI y Swagger |
| Paquetes JavaScript | pnpm y workspaces |
| Infraestructura | Docker, Docker Compose, Linux, Nginx, VPS y Cloudflare |
| Versionado y entrega | Git, GitHub y GitHub Actions |
| Pruebas | Pytest, Pytest-Django, Vitest, React Testing Library y Playwright |

## Inventario previsto del monorepo

Las rutas representan el diseño previsto. La columna de responsabilidad guía el ejercicio de definir límites.

| Ruta | Responsabilidad prevista | Pregunta para completar |
| --- | --- | --- |
| `apps/landing` | Entrada pública al producto. | ¿Qué presenta y dónde comienza la exploración del catálogo? |
| `apps/web` | Experiencia de lectura, cuenta, contribución y revisión. | ¿Dónde reside cada responsabilidad de interfaz y qué reglas deben verificarse fuera del navegador? |
| `apps/api` | Backend y contrato de acceso a datos y operaciones. | ¿Cómo separar las capacidades editoriales, de cuentas y de catálogo? |
| `apps/docs` | Portal de documentación del proyecto. | ¿Qué documentación se publica y dónde se mantiene la fuente de verdad? |
| `packages/ui` | Biblioteca de componentes compartidos. | ¿Qué consumidores y casos justifican compartir un componente? ¿Dónde se aloja Storybook? |
| `packages/design-tokens` | Valores compartidos del sistema de diseño. | ¿Cómo se consumen y cómo se define su relación con Tailwind CSS? |
| `infrastructure/docker`, `infrastructure/nginx` | Material de infraestructura para contenedores y proxy. | ¿Cómo se distribuyen las responsabilidades de cada entorno y de Cloudflare? |
| `learning/notes`, `learning/adr`, `learning/challenges`, `learning/journal` | Evidencia del aprendizaje y decisiones. | ¿Qué formato mantendrá trazabilidad entre decisiones, experimentos y requisitos? |
| `.github/workflows` | Verificación y entrega automatizadas. | ¿Qué comprobaciones corresponden a cada tipo de cambio? |

## Ejercicios de comunicación y flujo de datos

Dibujar primero el contexto con actores, aplicaciones y servicios externos. Luego dibujar un flujo normal y uno fallido para cada recorrido. Marcar la dirección de cada intercambio, su propietario, qué datos cruza el límite, dónde se valida y cómo se observa un error. Para el contrato HTTP, documentar qué debe describir OpenAPI y cómo se revisará el contrato en Swagger.

| Recorrido | Preguntas orientadoras | Evidencia manual |
| --- | --- | --- |
| Lectura y búsqueda · RF-01, RF-04 a RF-06 | ¿Quién resuelve idioma, enlaces y visibilidad? ¿Qué componentes participan y qué sucede si uno falla? | Diagrama y contrato, por completar. |
| Cuenta y guardados · RF-02, RF-03, RF-07 | ¿Cómo se propaga la identidad entre aplicaciones? ¿Qué datos son privados y dónde se comprueban los permisos? | Diagrama y límites, por completar. |
| Envío y revisión · RF-08 a RF-11 | ¿Dónde cambian los estados? ¿Cómo se coordinan cambios, atribución e historial ante fallos o concurrencia? | Diagrama de secuencia y alternativas, por completar. |
| Recursos externos · RF-05 | ¿Quién solicita cada recurso? ¿Qué información sale del sistema y cómo se comporta el producto si el recurso falla? | Flujo de datos y dependencia, por completar. |

## Decisiones arquitectónicas pendientes

| ID | Decisión | Criterios para evaluar opciones |
| --- | --- | --- |
| ARQ-01 | Límites de aplicaciones, comunicación y publicación por entorno. | Aislamiento, complejidad de operación, trazabilidad del recorrido público. |
| ARQ-02 | Identidad, sesión y autorización entre superficies. | Límites de confianza, recuperación de cuenta, revocación y operación. |
| ARQ-03 | Ubicación y gestión de medios, búsqueda y contenido por idioma. | RF-05, RF-06, requisitos de privacidad, accesibilidad y operación. |
| ARQ-04 | Consistencia del flujo editorial y propiedad de los datos. | Concurrencia, recuperabilidad, atribución y visibilidad. |
| ARQ-05 | Entornos, automatización, recuperación y documentos fuente. | Reproducibilidad, coste operativo, disponibilidad y facilidad de aprendizaje. |

Completar cada decisión con contexto, alternativas consideradas, evidencia, decisión, consecuencias, estado y requisitos afectados. Revisar los diagramas junto con [datos](database-design.md), [seguridad](security-design.md) y [requisitos no funcionales](non-functional-requirements.md).
