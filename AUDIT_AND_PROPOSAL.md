# Auditoría, Análisis y Propuesta de Nueva Funcionalidad para Jarvis v1.1

## 1. Nueva Funcionalidad: "Smart Knowledge Linker" (Vinculación Inteligente de Conocimiento)

**Propósito:**
Jarvis actualmente maneja Notas y Tareas (To-dos) de forma aislada. La funcionalidad "Smart Knowledge Linker" permitiría a Jarvis analizar automáticamente el contenido de las Notas guardadas y extraer Tareas accionables (To-dos), vinculando la tarea a la nota de origen. Si el usuario escribe una nota de reunión, Jarvis identificará los "action items" y los añadirá a los To-dos de forma autónoma.

**Razonamiento Técnico e Innovación:**
El flujo actual requiere que el usuario invoque explícitamente herramientas separadas (guardar nota, guardar tarea). Mediante un hook asíncrono que actúe tras la creación/actualización de una nota, el agente puede enviar la nota al LLM local (o Bedrock) pidiendo que extraiga un JSON de tareas. Esto enriquece el modelo de dominio y dota al sistema de "inteligencia proactiva".

**Impacto en Archivos y Arquitectura:**
- `backend/models/todo.py` y `backend/storage/models.py`: Añadir campo `source_note_id`.
- `backend/services/notes_service.py`: Disparar un evento (ej. vía background tasks o message queue) en `create_note` y `update_note`.
- `backend/services/todos_service.py`: Permitir crear tareas con `source_note_id`.
- `backend/agent/tools/`: Nuevas herramientas u optimización del LLM para extraer tareas.
- `web-next/`: UI para mostrar el link hacia la nota origen dentro del to-do.

---

## 2. Auditoría de Seguridad y Persistencia

**Hallazgo Crítico (Vulnerabilidad / Lógica de Negocio):**
El modelo de base de datos define una estrategia de **Soft Deletes** (`deleted_at` en `NoteModel` y `TodoModel`), y `sqlite_store.py` proporciona métodos para aplicarlos (`soft_delete`, `get_active`). Sin embargo, los servicios `notes_service.py` y `todos_service.py`:
1. Ejecutan **Hard Deletes** (`session.delete(model)`) en lugar de soft deletes. Esto provoca pérdida irrecuperable de datos, arruinando auditorías e históricos.
2. Al leer (get/list), **no verifican** si el registro tiene `deleted_at IS NULL`. Si en el futuro otro componente hace un soft delete, los registros eliminados se filtrarían y serían expuestos a los usuarios.

**Solución Implementada:**
Refactorización de las funciones de borrado (`delete_note`, `delete_todo`) para marcar la fecha actual en `deleted_at`. Modificación en las consultas (`list_notes`, `get_note`, `list_todos`, etc.) para asegurar el filtrado estricto `deleted_at.is_(None)`.

---

## 3. Refactorización de Deuda Técnica y Cuellos de Botella (Escalabilidad)

**Deuda Técnica Identificada:**
En `notes_service.py`, el método `list_notes(tag)` realiza un _Full Table Scan_ y carga **TODOS** los registros a la memoria de Python (RAM). Luego, parsea la columna de texto `tags` en JSON para cada registro y filtra.
Esto es un cuello de botella gravísimo con complejidad O(N) en memoria. En la nube o bajo carga (cientos de notas), esto provocará Timeouts y OOM (Out of Memory).

**Refactorización:**
Migraremos la lógica de filtrado a la base de datos (SQL). Dado que los tags se almacenan como arrays JSON en una columna de texto (e.g. `["work", "idea"]`), utilizaremos `LIKE` o expresiones nativas de bases de datos para filtrar las coincidencias de tags directamente en la consulta SQLAlchemy, retornando solo lo necesario a la memoria.
Además, limpiaremos código redundante e introduciremos `soft_delete` en todas las capas de servicio.