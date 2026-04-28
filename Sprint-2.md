# Sprint 2 — MVP Versión 2

---

## Protocolo de Pruebas de Usabilidad

> **Importante:** En esta sección se planean las pruebas de usabilidad con los usuarios finales. La ejecución de estas pruebas se realizará durante el **Sprint 3**.

### Objetivo

Planear las pruebas de usabilidad de la plataforma Consultorias_ISP con el fin de evaluar, antes de su ejecución en el Sprint 3, la facilidad de uso, comprensión y eficiencia del sistema desde la perspectiva de los usuarios reales. Los resultados de estas pruebas permitirán identificar problemas de interacción y oportunidades de mejora antes de la entrega final.

---

### Participantes

- **Perfil objetivo:** Los 4 perfiles de usuario definidos en el sistema: Analistas de cobertura, Equipos de expansión de red, ISPs externos y Administradores del sistema.
- **Número de participantes planeado:** Mínimo 4 participantes (1 por cada perfil de usuario definido en el sistema).
- **Criterio de selección:** Personas que en su trabajo actual realizan o realizarían consultas de cobertura, carga de infraestructura, gestión de red o análisis territorial. No se requiere experiencia previa con SIG ni herramientas geoespaciales.

---

### Ambiente y Herramientas

| Elemento | Descripción |
|---|---|
| **Modalidad** | Pruebas presenciales o remotas (según disponibilidad del participante) |
| **Dispositivo** | PC o laptop con navegador estándar (Chrome o Firefox) |
| **Entorno de prueba** | URL del entorno de staging de la plataforma |
| **Registro** | Grabación de pantalla (con consentimiento del participante) y notas del observador |
| **Rol del moderador** | Un integrante del equipo guía la sesión sin dar pistas sobre cómo realizar las tareas |

---

### Tareas de Usabilidad

Las tareas están redactadas en lenguaje natural orientado al objetivo del usuario, sin instrucciones técnicas que guíen la solución. Cada una representa un objetivo real que un usuario del sistema tendría en su contexto laboral.

#### Tarea 1 — Iniciar sesión en la plataforma

**Contexto dado al participante:**
> *"Acabas de recibir las credenciales de acceso a la plataforma Consultorias_ISP. Necesitas ingresar al sistema para comenzar tu jornada laboral."*

**Criterio de completitud:** El usuario llega a la pantalla principal del sistema después de autenticarse correctamente.

#### Tarea 2 — Consultar la cobertura en una dirección específica

**Contexto dado al participante:**
> *"Un cliente te llama preguntando si hay disponibilidad de servicio de fibra óptica en la dirección 'Calle 10 #50-20, Medellín, Antioquia'. Utiliza la plataforma para verificarlo y determina qué proveedores hay disponibles en esa zona."*

**Criterio de completitud:** El usuario obtiene el resultado de cobertura para la dirección indicada e identifica al menos un ISP disponible (o el mensaje de sin cobertura).

#### Tarea 3 — Cargar un archivo KMZ de un nuevo proveedor

**Contexto dado al participante:**
> *"Un nuevo proveedor de internet te ha enviado su archivo KMZ con la información de su infraestructura de red. Súbelo a la plataforma para que quede disponible para consultas futuras."*

**Criterio de completitud:** El archivo KMZ es cargado exitosamente y el sistema confirma la importación de geometrías.

#### Tarea 4 — Procesar una consulta masiva desde un archivo CSV

**Contexto dado al participante:**
> *"Te han compartido una lista de 30 direcciones de posibles clientes corporativos y necesitas saber cuáles tienen cobertura de fibra óptica. Tienes un archivo CSV con las direcciones. Procésalas en la plataforma y descarga el reporte de resultados."*

**Criterio de completitud:** El usuario sube el CSV correctamente, espera el procesamiento y descarga el archivo de resultados.

#### Tarea 5 — Explorar el mapa interactivo e identificar infraestructura de ISPs

**Contexto dado al participante:**
> *"El equipo de expansión quiere saber qué proveedores tienen infraestructura en la zona nororiental de Medellín. Usa el mapa de la plataforma para identificar los proveedores presentes en esa zona."*

**Criterio de completitud:** El usuario navega el mapa, hace zoom en la zona indicada e identifica al menos un proveedor con infraestructura visible.

#### Tarea 6 — Gestionar un usuario desde el panel administrativo

**Contexto dado al participante:**
> *"Acaba de ingresar al equipo una nueva analista de cobertura. Necesitas crearle una cuenta en la plataforma, asignarle el rol correspondiente y verificar que quedó activa correctamente."*

**Criterio de completitud:** El administrador crea el usuario, le asigna el rol de analista y confirma que aparece en la lista de usuarios activos.

#### Tarea 7 — Generar y descargar un reporte desde el Dashboard

**Contexto dado al participante:**
> *"Tu jefe te pide un reporte ejecutivo con las estadísticas de cobertura actuales para una reunión. Genera el reporte PDF desde la plataforma y descárgalo."*

**Criterio de completitud:** El usuario accede al Dashboard, genera el reporte en PDF y lo descarga exitosamente.

---

### Hipótesis y Preguntas de Investigación

Para cada tarea se define la hipótesis de diseño basada en supuestos previos, la pregunta de investigación alineada con la tarea y los criterios de evaluación medibles.

#### Tarea 1 — Inicio de sesión

| | |
|---|---|
| **Hipótesis** | El formulario de inicio de sesión es visible e intuitivo desde la página principal, por lo que el usuario puede autenticarse sin asistencia en el primer intento. |
| **Pregunta de investigación** | ¿Los usuarios identifican y completan el proceso de autenticación sin confusiones ni errores desde el primer intento? |
| **Criterios de evaluación** | Tiempo de completitud (objetivo: < 60 s) · Tasa de éxito en primer intento · Número de errores (campos incorrectos, intentos fallidos) · Satisfacción percibida (escala 1–5) |

#### Tarea 2 — Consulta de cobertura por dirección

| | |
|---|---|
| **Hipótesis** | El campo de búsqueda por dirección es visible en el módulo de mapa y el resultado de cobertura es interpretable sin conocimiento técnico previo. |
| **Pregunta de investigación** | ¿El usuario puede localizar la funcionalidad de consulta, ejecutarla e interpretar el resultado de cobertura de forma autónoma? |
| **Criterios de evaluación** | Tiempo hasta obtener el resultado (objetivo: < 2 min) · Tasa de éxito · Errores de navegación (acceder al módulo equivocado) · Comprensión correcta del resultado (pregunta post-tarea) · Satisfacción percibida (escala 1–5) |

#### Tarea 3 — Carga de archivo KMZ

| | |
|---|---|
| **Hipótesis** | El módulo de carga tiene instrucciones suficientes para que un usuario no técnico suba el archivo sin errores de formato o tamaño, y los mensajes de validación son claros. |
| **Pregunta de investigación** | ¿Los mensajes de validación y confirmación del sistema son suficientemente claros para que el usuario entienda si la carga fue exitosa o no? |
| **Criterios de evaluación** | Tiempo de completitud · Tasa de éxito · Número de intentos fallidos antes de completar la tarea · Comprensión del mensaje de resultado · Satisfacción percibida (escala 1–5) |

#### Tarea 4 — Consulta masiva por CSV

| | |
|---|---|
| **Hipótesis** | El flujo de carga de CSV es guiado, pero podría haber confusión con el formato esperado del archivo de entrada y con la interpretación del reporte de resultados descargado. |
| **Pregunta de investigación** | ¿El usuario comprende el formato requerido del CSV de entrada y puede interpretar correctamente el archivo de resultados descargado? |
| **Criterios de evaluación** | Tiempo total de la tarea · Tasa de éxito · Número de errores de formato al subir el archivo · Comprensión del reporte de resultados (pregunta post-tarea) · Satisfacción percibida (escala 1–5) |

#### Tarea 5 — Exploración del mapa interactivo

| | |
|---|---|
| **Hipótesis** | Los controles del mapa son familiares al ser similares a Google Maps, pero puede haber confusión al intentar filtrar o identificar proveedores específicos por zonas. |
| **Pregunta de investigación** | ¿Los usuarios pueden navegar el mapa e identificar la infraestructura de ISPs de forma autónoma sin instrucciones adicionales? |
| **Criterios de evaluación** | Tiempo para identificar un proveedor en la zona indicada (objetivo: < 3 min) · Tasa de éxito · Número de acciones de navegación innecesarias · Satisfacción percibida (escala 1–5) |

#### Tarea 6 — Gestión de usuario desde el panel administrativo

| | |
|---|---|
| **Hipótesis** | El panel de administración de usuarios es accesible desde el menú principal y el flujo de creación de usuario con asignación de rol es lo suficientemente guiado para que un administrador lo complete sin asistencia. |
| **Pregunta de investigación** | ¿El administrador puede crear un nuevo usuario, asignarle un rol y verificar su estado activo sin confusión en el flujo del panel administrativo? |
| **Criterios de evaluación** | Tiempo de completitud (objetivo: < 3 min) · Tasa de éxito · Número de pasos erróneos · Comprensión de los roles disponibles (pregunta post-tarea) · Satisfacción percibida (escala 1–5) |

#### Tarea 7 — Generación de reporte en Dashboard

| | |
|---|---|
| **Hipótesis** | El botón de generación de reporte PDF es visible en el Dashboard y el usuario asocia ese módulo con estadísticas y reportes ejecutivos, sin confundirlo con otras secciones. |
| **Pregunta de investigación** | ¿El usuario accede al Dashboard y ejecuta la generación del reporte PDF sin navegación errónea hacia otras funcionalidades? |
| **Criterios de evaluación** | Tiempo de completitud · Tasa de éxito · Número de clics erróneos antes de encontrar la opción · Satisfacción con la información del reporte (escala 1–5) |

---

### Criterios de Evaluación Generales

| Métrica | Descripción | Instrumento de medición |
|---|---|---|
| **Tiempo de completitud** | Tiempo desde que se presenta la tarea hasta que el usuario la finaliza | Cronómetro del moderador |
| **Tasa de éxito** | Porcentaje de participantes que completan la tarea sin asistencia del moderador | Observación directa |
| **Número de errores** | Cantidad de acciones incorrectas o intentos fallidos durante la tarea | Notas del observador |
| **Satisfacción post-tarea** | Evaluación subjetiva del participante sobre la facilidad percibida de la tarea | Escala Likert 1–5 |
| **Satisfacción global** | Evaluación general de la usabilidad de toda la plataforma | Cuestionario SUS (System Usability Scale) al final de la sesión |

---

### Guion de la Sesión de Prueba

#### Antes de comenzar (5 min)
- Presentación del moderador y objetivo de la sesión.
- Firma del consentimiento informado (grabación de pantalla y uso de datos con fines académicos).
- Explicación de que se evalúa el sistema, no las habilidades del participante.
- Indicación de que deben pensar en voz alta mientras realizan las tareas.

#### Ejecución de tareas (30–40 min)
- Presentación de cada tarea en orden (Tarea 1 a Tarea 7).
- El moderador no da pistas; solo interviene si el participante lleva más de 3 minutos completamente bloqueado.
- Se registran: tiempo por tarea, errores observados y comentarios espontáneos.

#### Cuestionario post-sesión (10 min)
- Aplicación del cuestionario SUS (10 preguntas estándar).
- Preguntas abiertas: ¿Qué fue lo más difícil? ¿Qué cambiarías de la plataforma?

---

### Metas de Éxito

| Tarea | Perfil | Tiempo objetivo | Tasa de éxito mínima |
|---|---|---|---|
| Tarea 1 — Inicio de sesión | Todos los perfiles | < 1 minuto | 100% |
| Tarea 2 — Consulta de cobertura | Analista de cobertura | < 2 minutos | 80% |
| Tarea 3 — Carga de KMZ | ISP externo | < 3 minutos | 80% |
| Tarea 4 — Consulta masiva CSV | Analista de cobertura | < 5 minutos | 70% |
| Tarea 5 — Exploración del mapa | Equipo de expansión | < 3 minutos | 80% |
| Tarea 6 — Gestión de usuario | Administrador del sistema | < 3 minutos | 80% |
| Tarea 7 — Generación de reporte | Analista de cobertura | < 2 minutos | 80% |

> **Meta global de satisfacción:** Puntaje SUS ≥ 70 puntos (categoría "Bueno" según la escala estándar de Jakob Nielsen).