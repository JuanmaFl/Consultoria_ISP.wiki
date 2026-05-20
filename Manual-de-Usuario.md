# Manual de Usuario — Sistema de Cobertura ISP

**Versión:** 2.4 · Sprint 3  
**Proyecto:** Consultoría ISP — Universidad EAFIT  
**Fecha:** Mayo 2026

---

## Introducción

El **Sistema de Cobertura ISP** es una plataforma web diseñada para empresas del sector de telecomunicaciones que necesitan analizar, visualizar y gestionar la cobertura de su infraestructura de fibra óptica.

### ¿Qué puede hacer con este sistema?

| Funcionalidad | Descripción |
|---|---|
| Mapa interactivo | Consultar cobertura por dirección o coordenadas sobre Google Maps |
| Dashboard | Ver estadísticas consolidadas de todos los proveedores ISP |
| Análisis de factibilidad _(nuevo)_ | Evaluar con IA la viabilidad de expansión en una zona |
| Gestión KMZ | Cargar y administrar archivos de infraestructura de red |
| Consulta masiva CSV | Procesar cientos de ubicaciones simultáneamente |
| Portal ISP externo | Permitir a ISPs externos subir su propia cobertura |

### Requisitos de acceso

- Navegador moderno (Chrome, Firefox, Edge) en zoom 100 %
- Credenciales de usuario proporcionadas por el administrador
- Aplicación autenticadora (Google Authenticator, Authy o Microsoft Authenticator) para el 2FA

---

## 1. Acceso al sistema

### 1.1 Iniciar sesión

Ingrese a la URL del sistema. Verá la pantalla de inicio de sesión:

![Pantalla de login](images/login-principal.jpeg)

1. Escriba su **Usuario** en el primer campo
2. Escriba su **Contraseña** en el segundo campo
3. Haga clic en **Iniciar sesión →**

> El sistema está protegido con autenticación de dos factores (2FA). Después de ingresar sus credenciales correctas, el sistema le pedirá el código de verificación.

### 1.2 Verificación 2FA

Una vez validadas sus credenciales, aparece la pantalla de verificación:

![Verificación 2FA](images/login-2fa-verificacion.jpeg)

1. Abra su aplicación autenticadora (Google Authenticator, Authy, etc.)
2. Copie el código de 6 dígitos que muestra la app
3. Ingréselo en los campos de la pantalla
4. Haga clic en **Verificar →**

> El código cambia cada 30 segundos. Si expira antes de ingresarlo, espere el siguiente código.

### 1.3 Configuración de seguridad 2FA

Puede revisar el estado de su autenticación en **Seguridad** (menú superior derecho):

![Configuración 2FA](images/login-2fa-configuracion.jpeg)

Desde esta pantalla puede verificar que el 2FA esté **ACTIVO** y, si es necesario, desactivarlo (requiere confirmación del administrador).

---

## 2. Mapa de cobertura

El mapa es la pantalla principal del sistema. Permite consultar en tiempo real si una ubicación tiene cobertura de fibra óptica y qué proveedores están disponibles.

### 2.1 Vista general del mapa

![Vista general del mapa](images/mapa-vista-general.jpeg)

La interfaz tiene tres zonas:
- **Panel lateral izquierdo**: filtros y formulario de consulta
- **Mapa central**: visualización geográfica con capas de cobertura
- **Leyenda derecha**: referencia de colores (Nodos, Rutas, Áreas)

### 2.2 Filtrar por ISP

Para ver únicamente la cobertura de uno o varios proveedores específicos, haga clic en **Filtrar por ISP** (parte superior del panel lateral):

![Filtros ISP](images/mapa-filtros-isp.jpeg)

Marque o desmarque los proveedores que desea visualizar. El mapa se actualiza automáticamente.

### 2.3 Consultar cobertura por dirección

1. En el panel lateral, seleccione la pestaña **Dirección**
2. Escriba la dirección completa (ej. `Calle 10 #20-30, Medellín`)
3. Haga clic en **Consultar cobertura →**

Resultado cuando hay cobertura disponible:

![Resultado consulta por dirección](images/mapa-consulta-direccion-resultado.jpeg)

El panel muestra:
- Indicador **HAY COBERTURA** (verde)
- Coordenadas del punto consultado
- Distancia al elemento más cercano
- Número de ISPs disponibles
- Cantidad de **Nodos** y **Rutas** en la zona

### 2.4 Consultar cobertura por coordenadas

1. Seleccione la pestaña **Coordenadas** en el panel lateral
2. Ingrese la **Latitud** y **Longitud**
3. Haga clic en **Consultar cobertura →**

![Consulta por coordenadas](images/mapa-consulta-coordenadas.jpeg)

### 2.5 Panel de nodos cercanos

Haga clic en el número de nodos para expandir el listado:

![Panel de nodos cercanos](images/mapa-panel-nodos.jpeg)

Cada tarjeta muestra el ISP propietario, el nombre del nodo y la distancia desde el punto consultado.

### 2.6 Panel de rutas cercanas

Haga clic en el número de rutas para ver las fibras cercanas:

![Panel de rutas cercanas](images/mapa-panel-rutas.jpeg)

Haga clic en cualquier ruta para resaltarla sobre el mapa:

![Ruta resaltada en el mapa](images/mapa-ruta-resaltada.jpeg)

---

## 3. Dashboard y estadísticas

El **Dashboard** ofrece una vista ejecutiva del estado de toda la red cargada en el sistema.

### 3.1 Vista completa del dashboard

![Dashboard completo](images/dashboard-completo.jpeg)

### 3.2 Tarjetas de indicadores principales

![Tarjetas de estadísticas](images/dashboard-estadisticas.jpeg)

| Indicador | Descripción |
|---|---|
| **Puntos de cobertura** | Total de elementos geográficos activos |
| **Proveedores ISP** | Número de ISPs con datos cargados |
| **Archivos KMZ** | Archivos de infraestructura procesados |
| **Zonas geográficas** | Municipios o áreas con cobertura |
| **Rutas de fibra** | Trayectos lineales de fibra óptica |
| **Nodos** | Puntos de conexión en la red |
| **Áreas** | Polígonos de cobertura delimitados |
| **Municipios** | Municipios colombianos con datos |

### 3.3 Gráfico de distribución por proveedor

![Gráfico pastel distribución](images/dashboard-grafico-pastel.jpeg)

El gráfico de dona muestra el porcentaje de cobertura que aporta cada ISP. Haga clic en un ISP de la leyenda para abrir su **modal de detalle**.

### 3.4 Gráfico de tipos de geometría

![Gráfico de barras geometrías](images/dashboard-grafico-barras.jpeg)

Muestra la distribución entre Líneas (rutas de fibra), Puntos (nodos) y Áreas.

### 3.5 Detalle de un proveedor ISP

Al hacer clic en un ISP de la leyenda o de la lista inferior, se abre un modal con tres pestañas:

**Pestaña Resumen** — métricas totales del proveedor:

![Modal ISP - Resumen](images/dashboard-modal-isp-resumen.jpeg)

**Pestaña Por zona** — desglose por ruta/zona geográfica con opción de ir al mapa:

![Modal ISP - Por zona](images/dashboard-modal-isp-zona.jpeg)

**Pestaña Mapa** — distribución geográfica de las zonas del proveedor:

![Modal ISP - Mapa](images/dashboard-modal-isp-mapa.jpeg)

### 3.6 Generar reporte PDF ejecutivo

En la sección **Generador de reportes ejecutivos** seleccione el tipo de reporte:

![Generador de reportes PDF](images/dashboard-reportes-pdf.jpeg)

| Tipo | Contenido |
|---|---|
| **Reporte completo** | Todas las métricas y estadísticas del sistema |
| **Comparativa ISPs** | Análisis comparativo entre proveedores de servicio |
| **Análisis por zona** | Cobertura detallada por región geográfica |

Haga clic en **Generar reporte PDF ↓** para descargar el documento.

### 3.7 Lista de proveedores

La parte inferior del dashboard muestra todos los ISPs con su conteo de registros:

![Lista de proveedores](images/dashboard-lista-proveedores.jpeg)

Use el filtro **Filtrar proveedores** para buscar un ISP específico.

---

## 4. Análisis de factibilidad _(nuevo en Sprint 3)_

El módulo de **Factibilidad** utiliza inteligencia artificial (GPT-4o-mini) para evaluar la viabilidad de expansión de fibra óptica en una zona. Combina datos reales de infraestructura KMZ, datos demográficos DANE y datos de conectividad MinTIC Q4-2024.

### 4.1 Vista inicial

Acceda desde el menú superior haciendo clic en **Factibilidad**:

![Vista inicial de factibilidad](images/factibilidad-vista-inicial.jpeg)

El panel lateral muestra los **análisis recientes** con su score y fecha. El área principal solicita seleccionar una zona para comenzar.

### 4.2 Analizar por municipio

1. Seleccione la pestaña **Municipio**
2. Escoja el **Departamento** en el primer desplegable

![Dropdown de departamentos](images/factibilidad-municipio-dropdown.jpeg)

3. Escoja el **Municipio** en el segundo desplegable
4. Haga clic en **Generar análisis →**

### 4.3 Analizar por departamento

1. Seleccione la pestaña **Depto.**
2. Escoja el departamento
3. Haga clic en **Generar análisis →**

### 4.4 Analizar por zona de radio

Para analizar un área circular alrededor de un punto geográfico:

![Selección por radio](images/factibilidad-seleccion-radio.jpeg)

1. Seleccione la pestaña **Radio**
2. Ingrese la **Latitud** y **Longitud** del centro del área
3. Ingrese el **Radio en km** (ej. 10)
4. Haga clic en **Generar análisis →**

### 4.5 Interpretar el score y la recomendación

El sistema genera un score de **0 a 100** con código de color:

**Score alto (verde) — Alta factibilidad:**

![Resultado score alto](images/factibilidad-resultado-alto.jpeg)

**Score medio (amarillo) — Factibilidad media:**

![Resultado score medio](images/factibilidad-resultado-medio.jpeg)

| Rango | Color | Recomendación |
|---|---|---|
| 75 – 100 | 🟢 Verde | **Alta factibilidad** — zona con buena oportunidad de expansión |
| 50 – 74 | 🟡 Amarillo | **Factibilidad media** — evaluar con más detalle antes de invertir |
| 25 – 49 | 🟠 Naranja | **Factibilidad baja** — riesgo elevado, mercado con limitaciones |
| 0 – 24 | 🔴 Rojo | **Saturada** — zona con alta competencia o sin demanda adicional |

El panel de resultados también muestra: fibra tendida (km), ISPs en la zona, población, hogares, penetración de internet estimada y municipio más cercano al punto analizado.

### 4.6 Municipio cercano (análisis por radio)

Para análisis de tipo Radio, el sistema detecta automáticamente el municipio más cercano al centro del área:

![Municipio cercano detectado](images/factibilidad-municipio-cercano.jpeg)

### 4.7 ISPs contactables en la zona

Debajo del análisis, el sistema lista los ISPs con presencia en la zona que pueden ser contactados directamente:

![Tabla ISPs contactables](images/factibilidad-isps-contactables.jpeg)

La tabla incluye **empresa**, **teléfono** y **correo** de cada operador registrado en el directorio MinTIC.

### 4.8 Editar el análisis antes de exportar

El análisis generado por IA puede ser editado antes de descargarlo:

![Editor de análisis IA](images/factibilidad-editor-ia.jpeg)

1. Haga clic en **✎ Editar** (esquina superior derecha del análisis)
2. Modifique el texto directamente en el editor
3. Haga clic en **✓ Listo** para guardar los cambios
4. Use **↺ Restaurar** para volver al texto original generado por IA

### 4.9 Historial de análisis recientes

El panel lateral registra todos los análisis realizados con su score:

![Historial de análisis en sidebar](images/factibilidad-historial.jpeg)

Haga clic en cualquier análisis previo para volver a verlo sin consumir una nueva consulta a la IA (el sistema usa caché de 7 días).

---

## 5. Gestión de archivos KMZ

Esta sección permite cargar los archivos de infraestructura de red de cada proveedor ISP en formato KMZ o KML.

### 5.1 Formulario de carga

Acceda desde el menú **Upload**:

![Formulario de upload KMZ](images/upload-formulario-vacio.jpeg)

**Restricciones del archivo:**
- Formatos permitidos: `.kmz` o `.kml`
- Tamaño máximo: **50 MB**
- El nombre del archivo debe contener el nombre del proveedor (ej. `avidtel_zona1.kmz`)
- No se permiten archivos duplicados

### 5.2 Subir un archivo KMZ

1. Arrastre el archivo KMZ al área punteada, o haga clic en **Seleccionar archivo**
2. Verifique que el proveedor detectado es correcto en la vista previa

![Archivo KMZ seleccionado](images/upload-archivo-seleccionado.jpeg)

3. Haga clic en **Subir y procesar archivo →**

El sistema procesa el archivo e integra los datos al mapa automáticamente.

### 5.3 Lista de archivos cargados

La sección inferior muestra todos los archivos KMZ cargados en el sistema:

![Lista de archivos KMZ cargados](images/upload-archivos-cargados.jpeg)

Cada fila incluye el nombre del archivo, el proveedor detectado, el número de elementos y la fecha de carga. Use el botón **✕ Eliminar** para remover un archivo del sistema.

---

## 6. Consulta masiva CSV

Permite procesar múltiples ubicaciones simultáneamente cargando un archivo CSV con coordenadas o direcciones.

### 6.1 Formulario de carga CSV

Acceda desde el menú **CSV**:

![Formulario CSV vacío](images/csv-formulario-vacio.jpeg)

Haga clic en **Ver formato CSV** para descargar una plantilla de ejemplo con el formato requerido.

**Formato del archivo CSV:**
```
latitud,longitud
6.2442,-75.5812
6.1699,-75.6143
```

O con direcciones:
```
direccion
Calle 10 #20-30, Medellín
Carrera 43A #1-50, El Poblado
```

### 6.2 Cargar y procesar el archivo

1. Arrastre el archivo CSV al área, o haga clic para seleccionarlo
2. Verifique que el archivo aparezca en verde con el nombre y tamaño

![CSV procesando](images/csv-procesando.jpeg)

3. Haga clic en **Procesar consulta →**

La barra de progreso indica el avance del procesamiento. Para archivos grandes esto puede tomar varios segundos.

### 6.3 Descargar el resultado

Una vez completado, aparece el resultado de la consulta con el número de registros procesados:

![CSV resultado completado](images/csv-resultado-completado.jpeg)

Haga clic en **Descargar ↓** para obtener el archivo CSV con los resultados de cobertura de cada ubicación.

---

## 7. Portal ISP externo

El Portal ISP permite que proveedores externos carguen sus propios archivos de cobertura sin necesidad de una cuenta en el sistema, a través de un enlace tokenizado único.

### 7.1 Cómo funciona

El administrador genera un enlace único para cada ISP externo. Al acceder a ese enlace, el proveedor ve un formulario simplificado:

![Portal ISP externo](images/portal-isp-externo.jpeg)

El portal muestra:
- Nombre del ISP asignado
- Conteo de archivos subidos y última fecha de subida
- Área de arrastre para el archivo KMZ
- Botón **Subir archivo →**

**Restricciones:** solo archivos KMZ · máximo 10 MB por archivo

---

## 8. Preguntas frecuentes

**¿Qué significa cada color en el mapa?**  
Los colores siguen la leyenda del panel derecho: **Naranja** = Nodos (puntos de conexión), **Azul** = Rutas (líneas de fibra óptica), **Amarillo/Oliva** = Áreas (zonas de cobertura delimitadas).

**¿Qué es el score de factibilidad?**  
Es un valor de 0 a 100 calculado por inteligencia artificial que combina datos de infraestructura real (KMZ), demografía (DANE 2018) y conectividad (MinTIC Q4-2024). Un score alto indica mayor oportunidad de expansión con menor competencia.

**¿Cada cuánto se actualiza la información?**  
La información del mapa se actualiza cada vez que se carga un archivo KMZ. Los datos MinTIC corresponden al Q4-2024 (761,179 registros). Los análisis de factibilidad se guardan en caché por **7 días**: si ya se analizó la misma zona en ese período, el sistema devuelve el resultado guardado sin consumir una nueva consulta de IA.

**¿Cómo contactar soporte?**  
Contacte al administrador del sistema o al equipo de desarrollo del proyecto. Para reportar errores técnicos, incluya el nombre de la pantalla, la acción realizada y, si es posible, una captura de pantalla del error.

---

*Manual elaborado por el equipo de desarrollo — Proyecto Integrador 2 · Universidad EAFIT · Mayo 2026*
