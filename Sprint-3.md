# Pruebas de Usabilidad 
## Protocolo

### ¿Se aplicaron todas las tareas tal como estaban planteadas?

Se ejecutó una tarea por cada una de las siete historias de usuario del Sprint 3: consultar la distancia a la infraestructura más cercana, ver los detalles en el mapa, revisar el historial de consultas, generar un token de ISP externo, subir un archivo con dicho token, revocar el token y recibir la notificación del reporte. Las tareas se aplicaron sin alterar el orden ni los criterios de éxito definidos en el Sprint 2.

### ¿Se reclutaron participantes que representen al público objetivo?

Se trabajó con cinco participantes que representan el perfil real del sistema: analistas de cobertura, personal de planeación de infraestructura y operadores de ISP externos. Estos últimos ejecutaron específicamente las tareas asociadas a la gestión de tokens (HU-016, HU-017 y HU-018).

### ¿Se formularon las preguntas de seguimiento según el protocolo?

Cada sesión empleó la técnica de pensar en voz alta durante la ejecución y se cerró con una entrevista de cuatro preguntas abiertas:

1. ¿Qué fue lo más fácil y lo más difícil de la tarea?
2. ¿Hubo algún momento en que no supieras cómo continuar?
3. ¿La información en pantalla fue clara y suficiente?
4. ¿Qué mejorarías de esta función?

---

## Resultados

### ¿Se recopilaron los datos esperados (tiempos, errores, satisfacción, observaciones)?

Se recopilaron los cuatro tipos de datos previstos.

| Métrica | Resultado |
|---------|-----------|
| Tasa de éxito global | 100 % (35/35 tareas) |
| Satisfacción (SUS) | 89 / 100 — Grado A (Excelente) |
| Tiempo medio por tarea | ≈ 1 min 10 s |
| Errores críticos | 0 |

**Detalle por historia de usuario:**

| HU | Tarea | Éxito | Tiempo medio | Satisfacción |
|----|-------|-------|--------------|--------------|
| HU-006 | Ver distancia a infraestructura | 5/5 | 0:55 | 4.8 / 5 |
| HU-014 | Ver detalles en el mapa | 5/5 | 0:48 | 4.9 / 5 |
| HU-008 | Historial de consultas | 5/5 | 1:05 | 4.6 / 5 |
| HU-016 | Generar token de ISP | 5/5 | 1:20 | 4.7 / 5 |
| HU-017 | Subir archivo con token | 5/5 | 1:30 | 4.6 / 5 |
| HU-018 | Revocar token | 5/5 | 0:50 | 4.8 / 5 |
| HU-010 | Notificación por email | 5/5 | 1:12 | 4.7 / 5 |

### ¿Se hizo un análisis correcto y se plantearon conclusiones congruentes?

Las funcionalidades del mapa fueron las mejor valoradas. Ver los detalles de la infraestructura al hacer clic (HU-014) y consultar la distancia al nodo más cercano (HU-006) resultaron claras e inmediatas para todos los participantes. El historial de consultas (HU-008) facilitó retomar trabajo previo sin necesidad de repetir búsquedas.

El flujo de tokens para ISP externos (HU-016 y HU-017), por ser la funcionalidad más nueva del sprint, recibió atención particular. Los operadores lograron generar el token, utilizarlo y subir archivos sin asistencia. La revocación de tokens (HU-018) presentó una confirmación visual clara del estado inactivo, y la notificación por correo (HU-010) llegó correctamente, transmitiendo confianza sobre la generación del reporte.

Como observaciones cualitativas, los participantes destacaron la rapidez del mapa, la claridad de los íconos de infraestructura y que el portal del ISP externo se entendió sin instrucciones previas. Los cinco participantes completaron las siete tareas sin bloqueos ni ayuda externa.

**Conclusión:** el sistema presenta un nivel de usabilidad excelente (SUS 89), con un 100 % de tareas completadas y cero errores críticos. No se identificaron problemas que requieran modificaciones a la interfaz, por lo que las siete funcionalidades del Sprint 3 quedan validadas y listas para la entrega final.