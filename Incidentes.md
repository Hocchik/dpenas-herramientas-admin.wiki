Incidente 01 - Desalineación entre Frontend y Backend.
- Nombre: Desacuerdo en formatos de respuesta API.
- Lugar de ocurrencia: Módulo de autenticación.
- Título: Incompatibilidad entre estructura de datos esperada por el Frontend y la respuesta del Backend.
- Responsable: Líder del equipo de Backend.
- Descripción del problema: El equipo de frontend esperaba un objeto con campos userId, name y token, pero el backend responde solo con id y authToken.
- Acciones o checklist:
- Reunión de integración entre ambos equipos.
- Establecer rutas claras usando herramientas como Postman.
- Documentar formatos de respuesta estándar.

Incidente 02 - Malas prácticas con commits en Git.
- Nombre: Historial de commits desordenado e inconsistente.
- Lugar de ocurrencia: Repositorio principal en GitHub.
- Título: Commits sin mensajes claros y errores en push directo a main.
- Responsable: Todos los desarrolladores.
- Descripción del problema: Se han realizado múltiples commits a la rama principal sin revisión, con mensajes como “cambios varios” y “arreglos”. Esto ha dificultado el seguimiento del progreso.
- Acciones o checklist:
- Establecer una convención de mensajes (por ejemplo, Conventional Commits)
- Obligar uso de pull requests y revisión de código.
- Habilitar protección a la rama main.

Incidente 03 - Problemas con la integración de módulos.
- Nombre: Integración fallida entre módulos de gestión y reportes.
- Lugar de ocurrencia: Sprint 3 del proyecto de evaluación académica.
- Título: Fallas al unir los módulos desarrollados por diferentes subgrupos.
- Responsable: Líder de integración,
- Descripción del problema: Cada subgrupo desarrolló su módulo de forma independiente sin acordar interfaces, lo cual generó errores de compatibilidad.
- Acciones o checklist:
- Definir interfaces comunes antes de codificar.
- Crear mocks o stubs para pruebas tempranas.
- Sesión de integración semanal obligatoria.

Incidente 04 - Descoordinación en asignación de tareas.
- Nombre: Sobrecarga de trabajo en algunos miembros del equipo.
- Lugar de ocurrencia: Proyecto final de Ingeniería de Software.
- Título: Tareas repetidas o mal asignadas por falta de coordinación.
- Responsable: Scrum Master del equipo.
- Descripción del problema: Varios integrantes trabajaron en la misma funcionalidad sin saberlo, mientras otras tareas importantes quedaron sin asignar.
- Acciones o checklist:
- Usar una herramienta como Trello o Jira para el seguimiento.
- Realizar daily meetings de sincronización.
- Asignar responsables únicos por funcionalidad.

Incidente 05 - Falta de pruebas en cambios críticos
- Nombre: Deploy de cambios sin pruebas previas.
- Lugar de ocurrencia: Rama develop en GitHub.
- Título: Merge de código sin pruebas unitarias ni revisión.
- Responsable: Desarrollador asignado a la funcionalidad X.
- Descripción del problema: Una funcionalidad fue integrada directamente en develop sin pasar por test, provocando errores en producción del entorno de pruebas del curso.
- Acciones o checklist:
- Configurar CI con pruebas automáticas.
- Crear una política de calidad mínima para pull requests.
- Añadir revisión obligatoria de al menos un compañero por funcionalidad.
