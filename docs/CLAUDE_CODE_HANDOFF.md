# Traspaso de KenIA/AURA para Claude Code

Revisión del 6 de diciembre de 2026. La primera entrega cubre la auditoría del repositorio publicado, la comprobación del backend recuperable y la propuesta de un incremento acotado de orquestación científica.

## Qué versión retomar

| Referencia | Estado comprobado |
| --- | --- |
| [`main` en `6eaed58`](https://github.com/JuanPablo561/kenIA/commit/6eaed5811f29aae121c5fe79b4e2ce1c36d8ff3f) | Árbol vacío al inicio de la auditoría. Los commits `aa90ea4`, `873231b` y `6eaed58` eliminaron el subproyecto, el README y el flujo de CI, respectivamente. |
| [`codex/aura-scientific-workspace` en `fa3e212`](https://github.com/JuanPablo561/kenIA/tree/fa3e212367edde2f7aceaa3d5c4ba4a6b8247d93/scientific-intelligence-system) | Versión publicada inspeccionada. Conserva FastAPI, Next.js, memoria y PostgreSQL, migraciones hasta `0009`, búsqueda léxica por proyecto, ajuste reológico, flujo analítico y difusión térmica 1D. El proveedor LLM figura como interfaz y el registro contiene seis agentes declarados. |
| Memoria de continuidad y referencia `4e3db05` | La memoria describe una copia posterior con SQL Server, proveedores LLM, asistente con citas y verificación parcial de respaldo entre afirmación y pasaje. El clon de las ramas publicadas carece del objeto `4e3db05`, de la planilla `docs/evaluation/support_review.csv` y de `scripts/support_review.py`. Los resultados de esa copia son históricos. |

**Primera acción para Claude Code.** Pide al propietario la copia de trabajo más reciente o su rama si ya la publicó. Registra el commit y los cambios locales con `git rev-parse HEAD` y `git status --short --branch`. En esa copia lee `CLAUDE.md`, `docs/DEVELOPMENT_STATE.md`, `TASKS.md`, `ROADMAP.md` y `backend/sis/engines/capabilities.py`. Verifica qué persistencia, migraciones y servicios usa realmente antes de abrir el siguiente incremento. La rama `fa3e212` sirve para reproducir la línea base anterior. Cualquier recuperación del código en `main` requiere acordar con el propietario cuál es la versión de trabajo.

## Verificación reproducida

Comprobaciones en un checkout aislado de `fa3e212`, desde `scientific-intelligence-system/`, con Python 3.12.14 y las dependencias de `.[dev]`. Se utilizó el repositorio en memoria.

| Comando | Resultado |
| --- | --- |
| `env -u SIS_DATABASE_URL -u SIS_TEST_DATABASE_URL python -m pytest -ra` | 345 aprobadas, 141 omitidas sin PostgreSQL, 5 en vivo excluidas. Una advertencia de deprecación de Starlette para `httpx`. |
| `ruff check .` | Aprobado. |
| `python -m mypy` | Aprobado en 71 archivos fuente. |

Fuera de esta verificación quedan las bases SQL, los servicios externos, el frontend y la copia posterior descrita en la memoria. Los casos sintéticos y las comparaciones analíticas miden el comportamiento del software. La validación experimental requiere observaciones físicas independientes.

## Pendiente de evidencia 2.2

La memoria registra 104 pares reales con etiquetas provisionales. En cuanto esté disponible la copia posterior, verifica si la planilla ya incorpora la revisión del propietario y si quedan juicios por regenerar. Si el pendiente sigue vigente, completa la revisión humana y sigue `docs/evaluation/SUPPORT_CHECK.md` para `rejudge`, `import` y `report`, según el estado de la planilla y la cuota de Groq. Registra las versiones del conjunto y del juez, el número de pares revisados, los desacuerdos y las métricas. La evaluación puede avanzar en paralelo con pruebas locales que usen datos sintéticos.

## Incremento propuesto para la siguiente sesión

Caso mínimo de orquestación para un material inerte. Una consulta busca contexto en la biblioteca de un proyecto y, con entradas explícitas, calcula la caída de presión en un tubo cilíndrico idealizado. Usa el motor de flujo ya existente. En la versión publicada las entradas están en `PipeFlowRequest` y la implementación en `backend/sis/engines/biofabrication/pipe_flow.py`. En la copia posterior, confirma primero si el motor de extrusión ya propaga incertidumbre y reutiliza su contrato si corresponde. Empieza con entradas fijas y un tramo simulado para que la prueba sea reproducible.

Criterios de aceptación:

1. Una prueba de integración con repositorio en memoria invoca el flujo por su punto de entrada normal. Aísla la biblioteca por proyecto e identifica cada pasaje por documento y fragmento, con DOI cuando exista. Incluye una consulta sin resultados y exige un estado explícito de evidencia insuficiente. Si el verificador de respaldo está disponible, conserva sus estados de respaldo, contradicción y evidencia insuficiente.
2. El motor recibe los parámetros explícitos de la consulta o de un ajuste elegido por el usuario. La prueba compara el resultado con la referencia analítica para el límite newtoniano. Un parámetro faltante o con unidad incompatible devuelve un error verificable. Si el ajuste elegido usa otra familia de modelos, se comprueba la compatibilidad antes de usar el motor.
3. El resultado identifica entradas y unidades, procedencia sintética, versión del motor, supuestos y límites del cálculo. Conserva las advertencias del motor. Reporta intervalos solo cuando un cálculo los produzca y explica qué fuentes de variación cubren.
4. El flujo reutiliza el acceso por proyecto, el cribado del texto y la auditoría existentes. La prueba comprueba que un usuario sin acceso no obtiene fragmentos de ese proyecto. Los escenarios se reproducen con pasajes locales y sin consumir cuota de un proveedor.

Puntos de partida en la rama publicada, sujetos a confirmar en la copia de trabajo:

- [API de búsqueda y flujo analítico](https://github.com/JuanPablo561/kenIA/blob/fa3e212367edde2f7aceaa3d5c4ba4a6b8247d93/scientific-intelligence-system/backend/sis/api/app.py#L774). Las rutas en esa versión son `GET /api/v1/projects/{project_id}/search` y `POST /api/v1/flow/power-law-pipe`.
- [Pruebas analíticas de flujo](https://github.com/JuanPablo561/kenIA/blob/fa3e212367edde2f7aceaa3d5c4ba4a6b8247d93/scientific-intelligence-system/tests/scientific/test_pipe_flow.py). Ya comprueban el límite de Hagen–Poiseuille y la conservación de caudal.
- [Caso sintético de hidrogel](https://github.com/JuanPablo561/kenIA/blob/fa3e212367edde2f7aceaa3d5c4ba4a6b8247d93/scientific-intelligence-system/docs/evaluation/SYNTHETIC_HYDROGEL.md). Sirve como patrón para una evaluación reproducible de extremo a extremo. Sus datos corresponden a módulo elástico, por lo que el caso de flujo requiere una entrada sintética propia.

Esta entrega aporta el traspaso y la línea base. El flujo integrado queda como tarea de implementación para la siguiente sesión.
