# Viabilidad del Proyecto

## 6.1 Análisis de Viabilidad

### Viabilidad Técnica

El proyecto demuestra viabilidad técnica a través de evidencia concreta de implementación. Al cierre del Sprint 3, la plataforma se encuentra desplegada y operativa en un servidor de producción (Contabo VPS), procesando datos reales de múltiples ISPs de la región de Antioquia.

**Infraestructura tecnológica validada:**

| Componente | Tecnología | Estado |
|---|---|---|
| Backend | Django + Django REST Framework |  Operativo |
| Base de datos geoespacial | PostgreSQL + PostGIS |  Operativo |
| Servidor web | Nginx + Gunicorn |  Operativo |
| Gestión de procesos | Supervisor |  Operativo |
| Mapas e integración geoespacial | Google Maps API + Geocoding API |  Operativo |
| Análisis con IA | OpenAI GPT-4o-mini |  Operativo |
| Autenticación | JWT + 2FA (TOTP) |  Operativo |

**Métricas del sistema en producción:**

- **15,049 registros geoespaciales** procesados correctamente (700 rutas de fibra, 14,236 nodos, 113 áreas de cobertura)
- **24 proveedores ISP** con infraestructura cargada mediante 44 archivos KMZ
- **146 municipios** con datos demográficos reales (DANE 2018)
- **1,809 ISPs** del directorio nacional con información de contacto
- **761,179 filas** de datos MinTIC Q4-2024 procesadas e integradas

**Cumplimiento de requisitos no funcionales:**

| RNF | Meta definida | Resultado real |
|---|---|---|
| Consulta individual | < 1 segundo |  Cumplido |
| Carga del mapa | < 2 segundos |  Cumplido |
| Procesamiento masivo CSV | < 60 segundos |  Cumplido (hasta 500 registros) |
| Usuarios concurrentes | 10 – 20 |  Arquitectura validada |
| Disponibilidad | 99.5% mensual |  Servidor activo desde Sprint 1 |

**Riesgos técnicos gestionados:**

- *Heterogeneidad de archivos KMZ:* Resuelta mediante normalización automática del campo proveedor desde el nombre del archivo y soporte para múltiples tipos de geometría (LineString, MultiLineString, Point, MultiPoint, Polygon, MultiPolygon).
- *Confidencialidad de datos ISP:* Resuelta con sistema de tokens únicos por proveedor, autenticación 2FA y audit log de accesos.
- *Escalabilidad de consultas geoespaciales:* PostGIS con índices espaciales garantiza consultas en menos de 1 segundo sobre 15,000+ registros.

### Viabilidad Operativa

La plataforma resuelve un problema operativo real y medible. El proceso manual que realizan actualmente las empresas de telecomunicaciones —abrir archivos KMZ en Google Earth y verificar cobertura dirección por dirección— puede tomar varios días para proyectos con cientos de ubicaciones. El sistema automatiza este proceso reduciéndolo a minutos.

**Impacto operativo demostrado:**

- Consulta individual de cobertura: de 5-10 minutos manuales a menos de 1 segundo
- Análisis masivo de 500 direcciones: de varios días a menos de 60 segundos
- Análisis de factibilidad de zona: de investigación manual multi-fuente (2-3 horas) a análisis automatizado con datos reales MinTIC en menos de 30 segundos

**Adopción y curva de aprendizaje:**

El sistema está diseñado para que un usuario nuevo sea productivo en menos de 15 minutos, sin necesidad de conocimientos técnicos especializados. La interfaz web es accesible desde cualquier navegador estándar sin instalación de software adicional. Los ISPs externos pueden subir archivos KMZ mediante un portal simplificado con enlace tokenizado, sin requerir acceso al sistema principal.

**Sostenibilidad operativa:**

- Backup automático diario de la base de datos con retención de 7 días
- Audit log de accesos para trazabilidad y cumplimiento
- Headers de seguridad en producción (HSTS, CSP, X-Frame-Options)
- Arquitectura monolítica que simplifica el mantenimiento para un equipo pequeño
- SSL con Let's Encrypt pendiente de configurar al recibir el dominio

### Viabilidad Económica

**Costos de operación estimados (mensuales):**

| Concepto | Costo estimado |
|---|---|
| Servidor VPS (Contabo) | ~$20 USD/mes |
| Google Maps API (nivel de uso actual) | ~$15–30 USD/mes |
| OpenAI API (análisis de factibilidad) | ~$5–15 USD/mes |
| Dominio (.co o .com) | ~$1 USD/mes |
| **Total operativo** | **~$41–66 USD/mes** |

**Propuesta de valor para el cliente:**

El sistema reemplaza horas de trabajo manual de analistas especializados. Considerando que un análisis de factibilidad manual puede tomar 2-3 horas de un profesional en telecomunicaciones (con costo promedio de $50,000-$80,000 COP/hora en Colombia), el sistema amortiza su costo operativo con tan solo 1-2 análisis por mes.

El precio objetivo de comercialización de $10,000,000 COP como implementación inicial, más un costo de operación mensual transferible al cliente, es consistente con el valor generado: la plataforma centraliza información de múltiples ISPs que de otra forma requeriría herramientas, procesos y personal dedicado.

---

## 6.2 Conclusión del Caso de Negocio

El análisis de viabilidad presentado en las secciones anteriores demuestra que **Consultorias_ISP es un proyecto viable técnica, operativa y económicamente**.

Desde la perspectiva técnica, el sistema no es una propuesta teórica: es una plataforma funcionando en producción con datos reales, cumpliendo los requisitos no funcionales definidos en la arquitectura y gestionando exitosamente los riesgos identificados en las etapas tempranas del proyecto. La elección de un stack maduro (Django, PostgreSQL/PostGIS, Nginx) sobre infraestructura en la nube reduce la incertidumbre técnica a un nivel mínimo.

Desde la perspectiva operativa, el sistema resuelve un problema concreto que enfrentan diariamente las empresas del sector de telecomunicaciones: la ineficiencia del análisis manual de cobertura mediante archivos KMZ. La automatización de este proceso genera un ahorro real y medible en tiempo y recursos humanos, con una curva de adopción baja gracias a una interfaz diseñada para usuarios sin perfil técnico.

Desde la perspectiva económica, el costo de operación mensual (~$41–66 USD) es significativamente inferior al valor generado por el sistema en términos de tiempo ahorrado y calidad de la información producida. El modelo de negocio —implementación inicial más soporte mensual— es sostenible y escalable a medida que se incorporen más clientes y proveedores ISP.

El análisis costo-beneficio presentado en las secciones anteriores es coherente con estas conclusiones: la inversión en desarrollo (ejecutada como proyecto académico con supervisión empresarial de Anexu) produce una herramienta con valor comercial real, con un mercado objetivo claro en el sector de telecomunicaciones colombiano y con capacidad de escalar hacia otros departamentos y regiones del país.

En consecuencia, se recomienda continuar con el desarrollo de las funcionalidades planificadas para los sprints siguientes, priorizando la consolidación del módulo de factibilidad, la integración del dominio y SSL, y la incorporación de funcionalidades adicionales orientadas a maximizar el valor comercial de la plataforma para clientes empresariales.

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