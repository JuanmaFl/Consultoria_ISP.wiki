# Sprint 2 — MVP Versión 2

---
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. Finanzas</h1>
<h2>Presupuesto Pre-Operación</h2>
<p>Elaboramos un presupuesto global para la ejecución del proyecto, considerando los recursos necesarios para el desarrollo, despliegue y puesta en marcha del Sistema de Consulta de Cobertura ISP.</p>


RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL
-- | -- | -- | -- | --
**PERSONAL** |   |   |   |  
Desarrollador Full-Stack | Mes | $2,500,000 | 3 | $7,500,000
Scrum Master / Product Owner | Mes | $3,500,000 | 1.5 | $5,250,000
Diseñador UX/UI | Mes | $2,000,000 | 0.5 | $1,000,000
**EQUIPOS** |   |   |   |  
Servidor Contabo VPS 8GB | Mes | €25 (~$110,000) | 4 | $440,000
Computadores desarrollo | Unidad | $3,000,000 | 3 | $9,000,000
Almacenamiento backup externo | Unidad | $300,000 | 2 | $600,000
**LICENCIAS Y ACTIVOS DIGITALES** |   |   |   |  
Google Maps API (desarrollo) | Mes | $200 (~$880,000) | 4 | $3,520,000
GitHub Pro (repositorio privado) | Mes | $4 (~$18,000) | 4 | $72,000
Certificado SSL comercial | Año | $150 (~$660,000) | 1 | $660,000
Licencia PostgreSQL + PostGIS | N/A | $0 (Open Source) | 1 | $0
Licencia Django Framework | N/A | $0 (Open Source) | 1 | $0
**TRANSPORTE** |   |   |   |  
Reuniones con cliente (gasolina) | Visita | $50,000 | 8 | $400,000
REGISTRO DE PROPIEDAD INTELECTUAL |   |   |   |  
Registro de software | Trámite | $500,000 | 1 | $500,000
Asesoría legal contratos | Hora | $200,000 | 5 | $1,000,000
**PUBLICIDAD** |   |   |   |  
Sitio web corporativo | Proyecto | $1,500,000 | 1 | $1,500,000
Material presentación comercial | Set | $300,000 | 1 | $300,000
Demos y pruebas concepto | Evento | $200,000 | 3 | $600,000
**TOTAL** |   |   |   | $31,342,000

<html>
<body>
<!--StartFragment--><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Costos Fijos</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Costos que se mantienen independientes del número de productos o clientes, estimamos su valor aproximado mensual.</p>
<div class="overflow-x-auto w-full px-2 mb-6">

 
| **Rubro** | **Valor Mensual** |
|-------|---------------|
| Servidor Contabo VPS 8GB RAM | $110,000 |
| Dominio y SSL | $60,000 |
| Google Maps API (base) | $200,000 |
| Mantenimiento y soporte técnico | $1,500,000 |
| Backup y almacenamiento en nube | $80,000 |
| Monitoreo y seguridad (Cloudflare, etc.) | $40,000 |
| Gestor de proyectos (Jira/Trello Pro) | $30,000 |
| Comunicaciones (Slack, email corporativo) | $20,000 |
| **TOTAL COSTOS FIJOS** | **$2,040,000** |

</div><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Costos Variables</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Son costos asociados a la cantidad de productos o clientes.</p>
<div class="overflow-x-auto w-full px-2 mb-6">

| **Rubro** | **Valor por Unidad o Cliente** |
|-------|----------------------------|
| API calls adicionales Google Maps | $15,000 |
| Almacenamiento adicional por cliente (KMZ) | $5,000 |
| Procesamiento de datos (queries) | $3,000 |
| Soporte técnico dedicado | $25,000 |
| Backup incremental por cliente | $2,000 |
| **TOTAL POR CLIENTE** | **$50,000** |

</div><!--EndFragment-->
</body>
</html>

## Modelo de Negocio B2B
 
### Segmentación de Clientes
 
El sistema está diseñado como una plataforma B2B (Business-to-Business) dirigida a empresas y entidades del sector de telecomunicaciones:
 
| **Tipo de Cliente** | **Descripción** | **Perfil de Uso** |
|-----------------|-------------|---------------|
| **Empresas Consultoras** | Empresas que asesoran a ISPs en expansión | 3-5 usuarios, 500 consultas/mes |
| **ISPs Pequeños** | Proveedores locales evaluando competencia | 2-3 usuarios, 300 consultas/mes |
| **ISPs Medianos/Grandes** | Proveedores analizando mercado y expansión | 5-10 usuarios, 1000+ consultas/mes |
| **Instituciones Gubernamentales** | Entidades reguladoras del sector telecomunicaciones | 3-5 usuarios, acceso ilimitado |

### Estructura de Precios (Suscripción Mensual)
 
| Plan | Usuarios | Consultas/Mes | KMZ Almacenados | Precio Mensual | Margen |
|------|----------|---------------|-----------------|----------------|--------|
| **Básico** | 2 | 300 | 5 | $800,000 | 61% |
| **Profesional** | 5 | 1,000 | 15 | $1,800,000 | 72% |
| **Enterprise** | 10 | Ilimitadas | 50 | $3,500,000 | 78% |
| **Gobierno** | 5 | Ilimitadas | 30 | $2,500,000 | 75% |
 
**Servicios Adicionales:**
- Consultoría técnica: $300,000/hora
- Migración de datos: $1,500,000 (una vez)
- Capacitación presencial: $800,000/sesión
- Soporte 24/7 dedicado: +$500,000/mes

## Proyección de Clientes (Año 1)
 
| Trimestre | Clientes Básico | Clientes Pro | Clientes Enterprise | Ingreso Mensual Promedio |
|-----------|-----------------|--------------|---------------------|--------------------------|
| Q1 (Mes 1-3) | 2 | 1 | 0 | $3,400,000 |
| Q2 (Mes 4-6) | 3 | 2 | 1 | $9,700,000 |
| Q3 (Mes 7-9) | 4 | 3 | 1 | $12,100,000 |
| Q4 (Mes 10-12) | 5 | 4 | 2 | $18,200,000 |
 
**Proyección de Ingresos Anual Año 1:** $129,600,000

### Punto de Equilibrio
 
**Costos Fijos Mensuales:** $2,040,000
 
**Escenario Conservador (solo clientes Básico):**
- Costo variable por cliente: $50,000
- Precio por cliente: $800,000
- Margen de contribución: $750,000
**Punto de equilibrio:** 2,040,000 ÷ 750,000 = **2.72 clientes ≈ 3 clientes Básico**
 
**Escenario con Mix de Clientes (Q2):**
- 3 Básico + 2 Pro + 1 Enterprise = $9,700,000 ingreso mensual
- Costos variables (6 clientes × $50,000) = $300,000
- Costos fijos = $2,040,000
- **Utilidad neta mensual: $7,360,000**

### Retorno de Inversión (ROI)
 
**Inversión Inicial (Pre-operación):** $31,342,000
 
**Escenario Proyectado Año 1:**
- Mes 1-3: 2 clientes → Ingreso promedio $3,400,000/mes
- Mes 4-6: 4 clientes → Ingreso promedio $6,550,000/mes
- Mes 7-9: 5 clientes → Ingreso promedio $8,625,000/mes
- Mes 10-12: 7 clientes → Ingreso promedio $12,475,000/mes
**Análisis Financiero Anual:**
- Ingresos totales año 1: $129,600,000
- Costos operación año 1 (12 meses): $30,000,000
- **Utilidad neta año 1: $99,600,000**
**ROI Año 1:** (99,600,000 - 31,342,000) ÷ 31,342,000 = **218%**
 
**Recuperación de inversión:** **Mes 4-5** aproximadamente

<h3>Conclusiones</h3>
<ol>
<li>
<p><strong>Viabilidad Financiera Alta:</strong> El proyecto presenta un ROI superior al 200% en el primer año, con recuperación de inversión en menos de 6 meses.</p>
</li>
<li>
<p><strong>Modelo Escalable:</strong> Los costos variables por cliente ($50,000) son significativamente menores que el precio de venta, permitiendo márgenes saludables.</p>
</li>
<li>
<p><strong>Bajo Punto de Equilibrio:</strong> Con solo 3 clientes básicos se cubren los costos fijos, reduciendo el riesgo financiero.</p>
</li>
<li>
<p><strong>Modelo de Seguridad Justificado:</strong> La creación manual de perfiles está plenamente justificada por la naturaleza confidencial de los datos y el modelo B2B del negocio.</p>
</li>
<li>
<p><strong>Crecimiento Sostenible:</strong> La proyección conservadora de captación de clientes permite un crecimiento controlado y sostenible.</p>
</li>
</ol></body></html><!--EndFragment-->

---
<html>
<body>
<!--StartFragment--><html><head></head><body><h2>2. Inventario de Riesgos</h2>
<p>Identifique los posibles riesgos asociados al desarrollo y operación del proyecto:</p>

Código | Riesgo | Descripción
-- | -- | --
R1 | Falla del servidor | Interrupción de la potencia durante 5 minutos por falla en la UPS o caída del servidor VPS Contabo
R2 | Limitaciones de procesamiento KMZ | El servidor actual (8GB RAM) no puede procesar archivos KMZ masivos (>500MB) causando timeouts
R3 | Exceso de costos Google Maps API | Superación del límite de API calls mensuales ($200) por uso excesivo de geocodificación
R4 | Integración fallida con APIs externas | Errores de comunicación o cambios en endpoints de Google Maps API causando funcionalidades rotas
R5 | Corrupción de base de datos PostGIS | Pérdida o corrupción de datos geoespaciales por fallas de disco o transacciones incompletas
R6 | Filtración de datos confidenciales | Acceso no autorizado a archivos KMZ con infraestructura crítica de ISPs
R7 | Falta de escalabilidad de almacenamiento | Límite de almacenamiento alcanzado por acumulación de archivos KMZ históricos
R8 | Degradación de performance | Consultas lentas (>10 segundos) por volumen de datos sin optimización de índices
R9 | Backup fallido | Sistema de respaldo no funciona correctamente resultando en pérdida de datos
R10 | Ataques de seguridad | Intentos maliciosos de DDoS o SQL Injection explotando vulnerabilidades del sistema
R11 | Incompatibilidad de archivos KMZ | Clientes suben archivos con formatos no estándar causando errores de parseo
R12 | Pérdida de clientes por downtime | Disponibilidad <99% mensual genera pérdida de confianza y cancelación de contratos
R13 | Falta de recursos humanos | Desarrollador principal no disponible sin documentación adecuada de transferencia
R14 | Cambios en requisitos legales | Nuevas regulaciones de protección de datos requieren modificaciones mayores
R15 | Falta de capacidad del servidor | Hardware insuficiente para escalar (requiere mínimo 16GB RAM y 500GB almacenamiento)

---
### Clasificación de Riesgos en la Matriz
 
| Código | Riesgo | Probabilidad | Impacto | Clasificación | Nivel de Riesgo |
|--------|--------|--------------|---------|---------------|-----------------|
| **R1** | Falla del servidor | Poco Probable | Crítico | Poco Probable + Crítico | 🟡 **Riesgo Moderado** |
| **R2** | Limitaciones procesamiento KMZ | Muy Probable | Moderado | Muy Probable + Moderado | 🟡 **Riesgo Moderado** |
| **R3** | Exceso costos Google Maps API | Posible | Moderado | Posible + Moderado | 🟡 **Riesgo Moderado** |
| **R4** | Integración fallida APIs | Posible | Crítico | Posible + Crítico | 🟡 **Riesgo Moderado** |
| **R5** | Corrupción base datos PostGIS | Poco Probable | Catastrófico | Poco Probable + Catastrófico | 🟡 **Riesgo Alto** |
| **R6** | Filtración datos confidenciales | Poco Probable | Catastrófico | Poco Probable + Catastrófico | 🟡 **Riesgo Alto** |
| **R7** | Falta escalabilidad almacenamiento | Muy Probable | Moderado | Muy Probable + Moderado | 🟡 **Riesgo Moderado** |
| **R8** | Degradación performance | Muy Probable | Moderado | Muy Probable + Moderado | 🟡 **Riesgo Moderado** |
| **R9** | Backup fallido | Posible | Crítico | Posible + Crítico | 🟡 **Riesgo Moderado** |
| **R10** | Ataques seguridad | Poco Probable | Crítico | Poco Probable + Crítico | 🟡 **Riesgo Moderado** |
| **R11** | Incompatibilidad archivos KMZ | Muy Probable | Marginal | Muy Probable + Marginal | 🟢 **Riesgo Bajo** |
| **R12** | Pérdida clientes downtime | Posible | Catastrófico | Posible + Catastrófico | 🟡 **Riesgo Alto** |
| **R13** | Falta recursos humanos | Poco Probable | Moderado | Poco Probable + Moderado | 🟢 **Riesgo Bajo** |
| **R14** | Cambios requisitos legales | Raro | Moderado | Raro + Moderado | 🟢 **Riesgo Bajo** |
| **R15** | Falta capacidad servidor | Muy Probable | Crítico | Muy Probable + Crítico | 🟡 **Riesgo Moderado** |
 
---
 
### Resumen por Nivel de Riesgo
 
| Nivel | Cantidad | Riesgos |
|-------|----------|---------|
| 🔴 **Riesgo Extremo** | 0 | - |
| 🟡 **Riesgo Alto** | 3 | R5, R6, R12 |
| 🟡 **Riesgo Moderado** | 9 | R1, R2, R3, R4, R7, R8, R9, R10, R15 |
| 🟢 **Riesgo Bajo** | 3 | R11, R13, R14 |
 
---
## Matriz RACI
 
Use la matriz RACI (R: Responsible, A: Accountable, C: Consulted, I: Informed) para establecer el nivel de involucramiento de las personas en el proyecto; incluido el Product Owner.
 
| Actividad de Gestión de Riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Desarrolladores | Stakeholder ISPs |
|----------------------------------|-------------------|-------------------|----------------|-----------------|------------------|
| **1. Identificar riesgos** | A | R | C | I | I |
| **2. Evaluar probabilidad e impacto** | C | A | R | C | I |
| **3. Definir estrategias de mitigación** | A | C | R | C | I |
| **4. Implementar controles técnicos** | I | C | A | R | I |
| **5. Monitoreo continuo de riesgos** | I | A | R | C | I |
| **6. Comunicar incidentes críticos** | A | R | R | C | I |
| **7. Aprobar upgrades de infraestructura** | A | C | R | I | I |
| **8. Revisar backups y recuperación** | C | A | R | C | I |
| **9. Auditoría de seguridad** | A | C | R | C | C |
| **10. Actualizar documentación de riesgos** | C | A | R | C | I |
 
---
## Estrategias de Mitigación
 
Después de identificar y analizar los riesgos asociados al proyecto, se debe plantear al menos una estrategia para mitigar o contener cada uno de ellos.
 
Dichas estrategias deben ser coherentes con los responsables, pertinentes a la probabilidad y efectivas frente al impacto de sus respectivos riesgos.
 
### R1: Falla del Servidor
**Nivel:** 🟡 Moderado | **Responsable:** Tech Lead
 
**Estrategias:**
1. Implementar UPS en datacenter para manejar cortes de luz de hasta 15 minutos
2. Configurar monitoreo 24/7 con alertas automáticas (UptimeRobot/Pingdom)
3. Documentar procedimiento de recuperación ante desastres
4. Verificar SLA de Contabo (uptime garantizado 99.9%)
 
### R2: Limitaciones de Procesamiento KMZ
**Nivel:** 🟡 Moderado | **Responsable:** Desarrolladores + Tech Lead
 
**Estrategias:**
1. **Upgrade inmediato:** Migrar a VPS 16GB RAM (Contabo Cloud VPS M)
2. Implementar procesamiento asíncrono con Celery + Redis
3. Validar tamaño de archivos: rechazar uploads >2GB
4. Optimizar parseo con `ogr2ogr` usando chunk processing
5. Implementar caché de geometrías procesadas
**Costo:** €10/mes adicional + 40 horas desarrollo
 

### R3: Exceso de Costos Google Maps API
**Nivel:** 🟡 Moderado | **Responsable:** Tech Lead + Product Owner
 
**Estrategias:**
1. Configurar alertas en Google Cloud Console al 80% del presupuesto
2. Implementar caché local de resultados de geocoding
3. Limitar consultas por cliente (100/día plan Básico)
4. Usar Static Maps API en reportes PDF (más económico)
5. Evaluar alternativas (Mapbox/OpenStreetMap) como backup
**Costo:** Buffer $100/mes adicional
 
 
### R4: Integración Fallida con APIs Externas
**Nivel:** 🟡 Moderado | **Responsable:** Tech Lead + Desarrolladores
 
**Estrategias:**
1. Usar versiones estables de Google Maps API (v=3.55 fijo)
2. Implementar retry logic (3 intentos con backoff exponencial)
3. Fallback gracioso: mostrar mensaje en lugar de error 500
4. Monitoreo automático de endpoints con alertas
5. Tests automatizados de integración cada 6 horas
**Costo:** 20 horas desarrollo
 
 
### R5: Corrupción de Base de Datos PostGIS
**Nivel:** 🟡 Alto | **Responsable:** Tech Lead + Scrum Master
 
**Estrategias:**
1. Backups automáticos diarios con `pg_dump` (2 AM, retención 30 días)
2. Implementar WAL archiving para recuperación point-in-time
3. Réplica standby en servidor secundario (consideración futura)
4. Script semanal de validación: `VACUUM ANALYZE` + `ST_IsValid()`
5. Usar `@transaction.atomic` en todas las operaciones críticas
**Costo:** $50,000/mes (almacenamiento backups) + 16 horas configuración
 
 
### R6: Filtración de Datos Confidenciales
**Nivel:** 🟡 Alto | **Responsable:** Product Owner + Tech Lead
 
**Estrategias:**
1. **2FA obligatorio** para todos los usuarios sin excepción
2. Encriptación AES-256 de archivos KMZ en disco
3. Auditoría completa de accesos (tabla `AccessLog`)
4. No permitir descarga directa de KMZ, solo visualización
5. Firewall Nginx bloqueando acceso a `/media/kmz/`
6. NDAs legales con todos los clientes
**Costo:** 30 horas desarrollo
 
 
### R7: Falta de Escalabilidad de Almacenamiento
**Nivel:** 🟡 Moderado | **Responsable:** Tech Lead + Product Owner
 
**Estrategias:**
1. **Upgrade a 500GB SSD** desde el inicio
2. Script mensual de limpieza (archivos >6 meses sin acceso)
3. Compresión de archivos para ahorrar 30-40% espacio
4. Considerar AWS S3/Backblaze B2 para archivos históricos
5. Alertas automáticas al alcanzar 80% capacidad (400GB)
**Costo:** €15/mes adicional o $5/mes (S3 Glacier)
 
 
### R8: Degradación de Performance
**Nivel:** 🟡 Moderado | **Responsable:** Desarrolladores + Tech Lead
 
**Estrategias:**
1. Crear índices GIST en columnas `geom` de tablas PostGIS
2. Paginación: limitar mapa a 500 registros visibles
3. Implementar Redis para cachear queries frecuentes
4. Usar `ST_DWithin` en lugar de `ST_Distance` para proximidad
5. CDN Cloudflare para assets estáticos
**Costo:** 24 horas desarrollo
 
 
### R9: Backup Fallido
**Nivel:** 🟡 Moderado | **Responsable:** Scrum Master + Tech Lead
 
**Estrategias:**
1. Script de verificación automática de integridad (`pg_restore --list`)
2. Email diario confirmando éxito/fallo de backup
3. Almacenamiento remoto en Backblaze B2/Google Drive
4. Testing de restauración completa cada trimestre
5. Múltiples generaciones: diario (7 días), semanal (4), mensual (12)
**Costo:** $5/mes (Backblaze B2) + 8 horas configuración
 
 
### R10: Ataques de Seguridad (DDoS, SQL Injection)
**Nivel:** 🟡 Moderado | **Responsable:** Tech Lead + Desarrolladores
 
**Estrategias:**
1. Activar Cloudflare como proxy con protección DDoS y WAF gratuito
2. Rate limiting Nginx: 10 requests/segundo por IP
3. Usar Django ORM exclusivamente (prevenir SQL injection)
4. Sanitizar todos los inputs con Django Forms
5. Aplicar parches de seguridad en <48 horas
**Costo:** $0 (Cloudflare free) + 12 horas configuración
 
 
### R11: Incompatibilidad de Archivos KMZ
**Nivel:** 🟢 Bajo | **Responsable:** Desarrolladores + Product Owner
 
**Estrategias:**
1. Validación pre-upload: verificar ZIP válido con .kml
2. Mensajes de error claros indicando qué geometría falló
3. Modo tolerante: `ogr2ogr -skipfailures`
4. Documentación de formato compatible para clientes
5. Canal de soporte para archivos problemáticos
**Costo:** 8 horas desarrollo
 
 
### R12: Pérdida de Clientes por Downtime
**Nivel:** 🟡 Alto | **Responsable:** Product Owner + Scrum Master
 
**Estrategias:**
1. SLA contractual: garantizar 99.5% uptime mensual
2. Créditos por incumplimiento: descontar 10% si uptime <99%
3. Página de status pública (Statuspage.io)
4. Notificaciones proactivas 24 horas antes de mantenimientos
5. Ventana de mantenimiento: Domingos 2-4 AM
**Costo:** Incluido en estrategia R1
 
 
### R13: Falta de Recursos Humanos
**Nivel:** 🟢 Bajo | **Responsable:** Scrum Master + Tech Lead
 
**Estrategias:**
1. Documentación completa: README, diagramas, runbooks en GitHub
2. Pair programming para conocimiento compartido
3. Bus factor >1: mínimo 2 personas capaces de deployar
4. Onboarding checklist documentado (<1 semana)
5. Contrato con consultora externa para emergencias
**Costo:** 20 horas documentación
 
 
### R14: Cambios en Requisitos Legales
**Nivel:** 🟢 Bajo | **Responsable:** Product Owner + Asesor Legal
 
**Estrategias:**
1. Cumplimiento preventivo: implementar GDPR/Habeas Data desde inicio
2. Asesoría legal trimestral con especialista en protección de datos
3. Arquitectura modular para agregar/quitar features
4. Cláusula contractual permitiendo modificaciones por cambios legales
5. Suscripción a newsletter de CRC (Comisión de Regulación)
**Costo:** $500,000/trimestre (asesoría legal)
 
 
### R15: Falta de Capacidad del Servidor
**Nivel:** 🟡 Moderado | **Responsable:** Tech Lead + Product Owner
 
**Estrategias:**
1. **CRÍTICO:** Migrar a Contabo Cloud VPS L (16GB RAM, 500GB SSD, 8 cores)
2. Arquitectura preparada para escalamiento horizontal futuro
3. Monitoreo de recursos: Grafana + Prometheus en tiempo real
4. Considerar auto-scaling (Kubernetes/Docker Swarm) al superar 100 clientes
5. Proyección trimestral de crecimiento para planear upgrades
**Costo:** €30/mes (upgrade VPS L) + 16 horas migración  
**Timeline:** ⚠️ **CRÍTICO - Sprint 3 Semanas 1-2**

---
 
## Resumen de Acciones Prioritarias
 
### 🔴 Acción Inmediata (Esta Semana)
 
| Riesgo | Acción | Responsable | Deadline | Inversión |
|--------|--------|-------------|----------|-----------|
| **R15** | Upgrade servidor 16GB/500GB | Tech Lead | Sprint 3 - Semana 1 | €30/mes |
| **R2** | Implementar Celery asíncrono | Desarrolladores | Sprint 3 - Semana 2 | 40 horas |
 
### 🟡 Monitoreo Continuo
 
| Riesgo | Métrica | Frecuencia |
|--------|---------|------------|
| **R3** | Costos Google Maps API | Mensual |
| **R7** | Almacenamiento usado | Mensual |
| **R8** | Performance queries | Semanal |
 
### 🟢 Bajo Control
 
Riesgos R11, R13, R14 tienen mitigaciones planificadas y probabilidad baja.
 
---
 
## Inversión Total en Mitigación de Riesgos
 
| Categoría | Inversión |
|-----------|-----------|
| **Infraestructura (mensual)** | €45/mes (~$198,000 COP) |
| **Desarrollo (una vez)** | 170 horas (~$8,500,000 COP) |
| **Servicios externos** | $505,000 COP/mes |
| **Asesoría legal** | $500,000 COP/trimestre |
 
**Total estimado año 1:** ~$17,000,000 COP (pre-operación) + $8,500,000/año (operación)
 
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

# Pruebas Automáticas de Software 

> **Sistema de Consulta de Cobertura ISP**

---

## 1. Estrategia de Pruebas

Las siguientes 6 historias de usuario del Sprint 2 fueron cubiertas con pruebas de integración, validando el contrato real de cada endpoint de la API.

| HU | Funcionalidad | Tipo | Justificación |
|---|---|---|---|
| **HU-002** | Validar formato KMZ | Integración | La validación del archivo ocurre en el backend a través del endpoint `/api/upload-kmz/`. Una prueba de integración verifica el contrato real de la API. |
| **HU-003** | Ver lista de archivos KMZ cargados | Integración | El listado consulta la base de datos. La prueba valida que `/api/listar-kmz/` retorna la estructura correcta con todos los campos requeridos. |
| **HU-004** | Eliminar archivos KMZ obsoletos | Integración | La eliminación requiere interacción con la base de datos. La prueba valida el endpoint DELETE con archivo existente e inexistente. |
| **HU-007** | Filtrar resultados por ISP específico | Integración | El filtro por ISP se implementa en `/api/detalle-isp/<nombre>/`. La prueba valida respuesta correcta para ISP existente e inexistente. |
| **HU-015** | Activar/desactivar capas de ISPs en el mapa | Integración | Las capas se alimentan de `/api/detalle-kmz/<archivo>/`. La prueba valida geometrías correctas y manejo de error. |
| **HU-011** | Descargar reporte CSV con resultados | Integración | La consulta masiva implica cargar un CSV y procesarlo. La prueba valida `/api/bulk-query/upload/` con CSV válido e inválido. |

> **Nota:** Las pruebas automáticas no reemplazan las pruebas manuales. Estas deben enfocarse en la experiencia del mapa interactivo, la usabilidad del drag & drop y la legibilidad visual de los resultados.

---

## 2. Pruebas Ejecutadas

Las siguientes 12 pruebas cubren las 6 historias de usuario del Sprint 2 con una prueba de happy path y una de flujo alternativo por cada una.

---

### HU-002 — Validar formato KMZ

#### TEST-HU002-01 · Subida de archivo KMZ con formato válido es aceptada

- **Tipo:** Integración — Happy Path
- **Descripción:** Se envía un archivo `.kmz` bien formado cuyo nombre contiene el nombre del proveedor. El sistema debe procesarlo y retornar las estadísticas del archivo.

| Campo | Valor |
|---|---|
| **Método** | `POST` |
| **URL** | `https://86.48.21.76/cobertura/api/upload-kmz/` |
| **Content-Type** | `multipart/form-data` |
| **Archivo** | `avidtel_zona_test.kmz` — archivo KMZ válido (ZIP con doc.kml) |

**Resultado esperado:** HTTP 201 · JSON con campo `estadisticas` que incluye `total_elementos >= 1`, `guardados >= 1`, `errores = 0`

**Resultado obtenido:**
```json
HTTP 201
{
  "mensaje": "Archivo procesado exitosamente",
  "proveedor": "Avidtel",
  "estadisticas": {
    "total_elementos": 1,
    "guardados": 1,
    "errores": 0
  }
}
```

**Estado: ✅ PASSED**

---

#### TEST-HU002-02 · Subida de archivo con extensión no permitida es rechazada

- **Tipo:** Integración — Flujo Alternativo
- **Descripción:** Se envía un archivo `.txt` que no corresponde a un formato KMZ válido. El sistema debe rechazarlo con un error descriptivo.

| Campo | Valor |
|---|---|
| **Método** | `POST` |
| **URL** | `https://86.48.21.76/cobertura/api/upload-kmz/` |
| **Content-Type** | `multipart/form-data` |
| **Archivo** | `archivo_invalido.txt` — contenido de texto plano |

**Resultado esperado:** HTTP 400 · JSON con campo `error` describiendo el problema de formato

**Resultado obtenido:**
```json
HTTP 400
{
  "error": "Formato no válido. Solo se permiten archivos .kmz o .kml"
}
```

**Estado: ✅ PASSED**

---

### HU-003 — Ver lista de archivos KMZ cargados

#### TEST-HU003-01 · Listado de archivos KMZ retorna todos los registros con estructura correcta

- **Tipo:** Integración — Happy Path
- **Descripción:** Se consulta el endpoint de listado con una sesión autenticada. El sistema debe retornar todos los archivos cargados con sus campos completos.

| Campo | Valor |
|---|---|
| **Método** | `GET` |
| **URL** | `https://86.48.21.76/cobertura/api/listar-kmz/` |
| **Parámetros** | Ninguno |

**Resultado esperado:** HTTP 200 · JSON con `total_archivos > 0` y lista de archivos con campos: `nombre`, `proveedor`, `total_elementos`, `fecha_subida`

**Resultado obtenido:**
```json
HTTP 200
{
  "total_archivos": 34,
  "archivos": [
    { "nombre": "Ruta Medellín Pajarito...", "..." : "..." }
  ]
}
```

**Estado: ✅ PASSED**

---

#### TEST-HU003-02 · Acceso al listado sin autenticación es denegado

- **Tipo:** Integración — Flujo Alternativo
- **Descripción:** Se intenta consultar el listado de archivos sin una sesión activa. El sistema debe denegar el acceso.

| Campo | Valor |
|---|---|
| **Método** | `GET` |
| **URL** | `https://86.48.21.76/cobertura/api/listar-kmz/` |
| **Parámetros** | Ninguno — sin cookies de sesión |

**Resultado esperado:** HTTP 401 o HTTP 403 · Respuesta de error de autenticación

**Resultado obtenido:**
```json
HTTP 403
{
  "detail": "Las credenciales de autenticación no se proveyeron."
}
```

**Estado: ✅ PASSED**

---

### HU-004 — Eliminar archivos KMZ obsoletos

#### TEST-HU004-01 · Eliminación de un archivo KMZ existente es exitosa

- **Tipo:** Integración — Happy Path
- **Descripción:** Se solicita la eliminación de un archivo KMZ que existe en el sistema usando su nombre como identificador.

| Campo | Valor |
|---|---|
| **Método** | `DELETE` |
| **URL** | `https://86.48.21.76/cobertura/api/archivos-kmz/Fibra%20ERT.kmz/` |
| **Parámetros** | Nombre del archivo en la URL |

**Resultado esperado:** HTTP 200 · JSON con mensaje de confirmación y número de geometrías eliminadas

**Resultado obtenido:**
```json
HTTP 200
{
  "mensaje": "Archivo eliminado exitosamente",
  "archivo": "Fibra ERT.kmz",
  "elementos_eliminados": 96
}
```

**Estado: ✅ PASSED**

---

#### TEST-HU004-02 · Intento de eliminar un archivo KMZ inexistente retorna error 404

- **Tipo:** Integración — Flujo Alternativo
- **Descripción:** Se intenta eliminar un archivo que no existe en el sistema.

| Campo | Valor |
|---|---|
| **Método** | `DELETE` |
| **URL** | `https://86.48.21.76/cobertura/api/archivos-kmz/archivo_que_no_existe.kmz/` |
| **Parámetros** | Nombre de archivo inexistente en la URL |

**Resultado esperado:** HTTP 404 · JSON con mensaje indicando que el archivo no fue encontrado

**Resultado obtenido:**
```json
HTTP 404
{
  "error": "Archivo KMZ 'archivo_que_no_existe.kmz' no encontrado en el sistema"
}
```

**Estado: ✅ PASSED**

---

### HU-007 — Filtrar resultados por ISP específico

#### TEST-HU007-01 · Consultar detalle de ISP existente retorna información completa

- **Tipo:** Integración — Happy Path
- **Descripción:** Se consulta el detalle de un ISP que existe en el sistema. Debe retornar el resumen completo con totales.

| Campo | Valor |
|---|---|
| **Método** | `GET` |
| **URL** | `https://86.48.21.76/cobertura/api/detalle-isp/Fibra%20Óptica%20Antioquia/` |
| **Parámetros** | Nombre del ISP en la URL |

**Resultado esperado:** HTTP 200 · JSON con `nombre_isp`, `resumen` con totales y lista de zonas con coordenadas centrales

**Resultado obtenido:**
```json
HTTP 200
{
  "nombre_isp": "Fibra Óptica Antioquia",
  "resumen": {
    "total_registros": 8759
  },
  "zonas": ["..."]
}
```

**Estado: ✅ PASSED**

---

#### TEST-HU007-02 · Consultar un ISP que no existe retorna error 404

- **Tipo:** Integración — Flujo Alternativo
- **Descripción:** Se consulta el detalle de un ISP con un nombre que no está registrado en el sistema.

| Campo | Valor |
|---|---|
| **Método** | `GET` |
| **URL** | `https://86.48.21.76/cobertura/api/detalle-isp/ISP_NO_EXISTE/` |
| **Parámetros** | Nombre de ISP inexistente en la URL |

**Resultado esperado:** HTTP 404 · JSON con mensaje de error descriptivo

**Resultado obtenido:**
```json
HTTP 404
{
  "error": "ISP \"ISP_NO_EXISTE\" no encontrado"
}
```

**Estado: ✅ PASSED**

---

### HU-015 — Activar/desactivar capas de ISPs en el mapa

#### TEST-HU015-01 · Obtener geometrías de un archivo KMZ para renderizar capa en el mapa

- **Tipo:** Integración — Happy Path
- **Descripción:** Se consulta el detalle completo de un archivo KMZ existente. Debe retornar todas las geometrías necesarias para activar la capa visual.

| Campo | Valor |
|---|---|
| **Método** | `GET` |
| **URL** | `https://86.48.21.76/cobertura/api/detalle-kmz/CONSOLIDADO%20ACCESO%20BOGOTA.../` |
| **Parámetros** | Nombre del archivo KMZ en la URL |

**Resultado esperado:** HTTP 200 · JSON con `proveedor`, resumen de elementos, lista de elementos con tipo y geometría

**Resultado obtenido:**
```json
HTTP 200
{
  "archivo_kmz": "CONSOLIDADO ACCESO BOGOTA...",
  "proveedor": "Somos Bogota",
  "resumen": {
    "total_registros": 129
  }
}
```

**Estado: ✅ PASSED**

---

#### TEST-HU015-02 · Solicitar capa de un archivo KMZ inexistente retorna error controlado

- **Tipo:** Integración — Flujo Alternativo
- **Descripción:** Se solicita la geometría de un archivo KMZ que no existe. El sistema debe responder con error 404.

| Campo | Valor |
|---|---|
| **Método** | `GET` |
| **URL** | `https://86.48.21.76/cobertura/api/detalle-kmz/archivo_inexistente.kmz/` |
| **Parámetros** | Nombre de archivo inexistente en la URL |

**Resultado esperado:** HTTP 404 · JSON con mensaje indicando que el archivo no fue encontrado

**Resultado obtenido:**
```json
HTTP 404
{
  "error": "Archivo KMZ 'archivo_inexistente.kmz' no encontrado en el sistema"
}
```

**Estado: ✅ PASSED**

---

### HU-011 — Descargar reporte CSV con resultados

#### TEST-HU011-01 · Procesamiento de CSV con coordenadas válidas es exitoso

- **Tipo:** Integración — Happy Path
- **Descripción:** Se sube un archivo CSV con columnas `latitud` y `longitud` con coordenadas válidas de Colombia.

| Campo | Valor |
|---|---|
| **Método** | `POST` |
| **URL** | `https://86.48.21.76/cobertura/api/bulk-query/upload/` |
| **Content-Type** | `multipart/form-data` |
| **Archivo** | `consulta_prueba.csv` — 2 registros con coordenadas de Bogotá y Medellín |

**Resultado esperado:** HTTP 200 · JSON con `tipo` (sincrono/asincrono), `total_registros = 2`

**Resultado obtenido:**
```json
HTTP 200
{
  "tipo": "sincrono",
  "total_registros": 2,
  "archivo_salida_url": "/cobertura/media/bulk_results/resultado_consulta_20260428.csv"
}
```

**Estado: ✅ PASSED**

---

#### TEST-HU011-02 · CSV con columnas incorrectas es rechazado con mensaje de error

- **Tipo:** Integración — Flujo Alternativo
- **Descripción:** Se sube un archivo CSV que no tiene las columnas requeridas (`latitud`/`longitud` o `direccion`).

| Campo | Valor |
|---|---|
| **Método** | `POST` |
| **URL** | `https://86.48.21.76/cobertura/api/bulk-query/upload/` |
| **Content-Type** | `multipart/form-data` |
| **Archivo** | `archivo_malo.csv` — columnas incorrectas sin datos geográficos |

**Resultado esperado:** HTTP 400 · JSON con campo `error` explicando que las columnas no son válidas

**Resultado obtenido:**
```json
HTTP 400
{
  "error": "El archivo CSV debe contener columnas 'latitud' y 'longitud', o una columna 'direccion'"
}
```

**Estado: ✅ PASSED**

---

## 3. Resumen de Resultados

| ID | HU | Prueba | Tipo | Estado |
|---|---|---|---|---|
| TEST-HU002-01 | HU-002 | Subida de KMZ válido aceptada | Happy Path | ✅ PASSED |
| TEST-HU002-02 | HU-002 | Archivo con extensión inválida rechazado | Flujo Alternativo | ✅ PASSED |
| TEST-HU003-01 | HU-003 | Listado retorna 34 archivos con estructura correcta | Happy Path | ✅ PASSED |
| TEST-HU003-02 | HU-003 | Acceso sin autenticación denegado | Flujo Alternativo | ✅ PASSED |
| TEST-HU004-01 | HU-004 | Eliminación de archivo existente exitosa | Happy Path | ✅ PASSED |
| TEST-HU004-02 | HU-004 | Eliminación de archivo inexistente retorna 404 | Flujo Alternativo | ✅ PASSED |
| TEST-HU007-01 | HU-007 | Detalle de ISP existente con 8759 registros | Happy Path | ✅ PASSED |
| TEST-HU007-02 | HU-007 | ISP inexistente retorna error 404 | Flujo Alternativo | ✅ PASSED |
| TEST-HU015-01 | HU-015 | Geometrías del KMZ de Bogotá con 129 elementos | Happy Path | ✅ PASSED |
| TEST-HU015-02 | HU-015 | KMZ inexistente retorna error controlado | Flujo Alternativo | ✅ PASSED |
| TEST-HU011-01 | HU-011 | CSV con 2 coordenadas procesado exitosamente | Happy Path | ✅ PASSED |
| TEST-HU011-02 | HU-011 | CSV con columnas incorrectas rechazado | Flujo Alternativo | ✅ PASSED |

| Total | Pasaron | Fallaron | Cobertura HUs |
|---|---|---|---|
| **12** | **12** | **0** | **6 / 6 (100%)** |

---

## 4. Deuda Técnica

Los siguientes ítems representan deuda técnica identificada durante el Sprint 2 que debe abordarse en sprints posteriores.

| Ítem | Descripción | Impacto | Plan de Cierre |
|---|---|---|---|
| **Coverage del código** | No se tiene configurada herramienta de medición de cobertura integrada al pipeline de CI/CD |  Medio | Configurar `pytest-cov` en Sprint 3 y agregar reporte al pipeline |
| **Análisis estático** | No se corrigieron todos los warnings detectados en Sprint 1 por ESLint / Flake8 |  Bajo | Ejecutar y corregir en Sprint 3 como parte de la revisión de PR |
| **Pruebas E2E del mapa** | Las interacciones del mapa no tienen cobertura automatizada | Alto | Implementar pruebas E2E con Cypress o Playwright en Sprint 3 |
| **Ejecución automática en PR** | Las pruebas no están configuradas para ejecutarse automáticamente en cada pull request |  Medio | Configurar pipeline CI/CD en Sprint 3 |

---

## 5. Imagenes

### Pruebas Automáticas de Software

<img width="1536" height="510" alt="Evidencia ejecución pruebas - vista 1" src="https://github.com/user-attachments/assets/b8649f9d-74ce-4c4c-b3e9-9e48e4447a19" />

<img width="1536" height="517" alt="Evidencia ejecución pruebas - vista 2" src="https://github.com/user-attachments/assets/948578da-93a5-41cc-8b07-51d1b425f400" />
