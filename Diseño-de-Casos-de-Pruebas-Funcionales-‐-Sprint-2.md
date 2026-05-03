# Casos de Prueba (CP) – Sprint 2
> Plataforma de Análisis de Cobertura de Fibra Óptica

---

## HU-002: Validar formato KMZ

**Criterios de Aceptación:**
- Verifica que sea ZIP válido
- Verifica que contenga archivo `.kml`
- Rechaza archivos inválidos
- Muestra mensaje de error específico

### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|--------------------|--------|
| CP-002-01 | Validación exitosa de KMZ válido | Usuario autenticado como admin. Servidor activo. | 1. Acceder al módulo de carga. 2. Seleccionar un archivo `.kmz` válido (ZIP con `.kml` interno). 3. Hacer clic en "Cargar archivo". | Sistema acepta el archivo. Muestra mensaje de éxito. Archivo aparece en la lista. | ✅ PASS |
| CP-002-02 | Rechazo de ZIP sin `.kml` interno | Usuario autenticado como admin. | 1. Seleccionar un `.zip` sin `.kml`. 2. Intentar cargar. | Error: "El archivo no contiene un .kml válido". No se almacena ningún registro. | ✅ PASS |
| CP-002-03 | Rechazo de archivo con extensión incorrecta | Usuario autenticado como admin. | 1. Seleccionar archivo `.pdf` o `.jpg`. 2. Intentar cargar. | Error: "Formato de archivo no permitido. Solo se aceptan archivos .kmz". Carga bloqueada. | ✅ PASS |
| CP-002-04 | Rechazo de archivo KMZ corrupto | Usuario autenticado como admin. | 1. Seleccionar un `.kmz` con estructura ZIP dañada. 2. Intentar cargar. | Error: "El archivo está corrupto o no es un ZIP válido". | ✅ PASS |

### Evidencia de Ejecución

**CP-002-01 – Validación exitosa de KMZ válido**
![CP-002-01]
<img width="1918" height="870" alt="image" src="https://github.com/user-attachments/assets/2e10a6f0-6bcb-44c4-b78a-5d40df1ab4c0" />


**CP-002-02 – Rechazo de ZIP sin .kml**
![CP-002-02]
<img width="1919" height="875" alt="image" src="https://github.com/user-attachments/assets/0243a61d-b48d-4c7b-9e56-4aae947d1996" />


**CP-002-03 – Rechazo de extensión incorrecta**
![CP-002-03]<img width="1919" height="871" alt="image" src="https://github.com/user-attachments/assets/8608d91c-c312-4225-8b45-eab961458ed9" />

**CP-002-04 – Rechazo de KMZ corrupto**
![CP-002-04]
<img width="1919" height="874" alt="image" src="https://github.com/user-attachments/assets/b44cbaf7-e28c-4975-b840-1ba761d84274" />


---

## HU-003: Ver lista de archivos KMZ cargados

**Criterios de Aceptación:**
- Muestra tabla con: nombre archivo, ISP, fecha, tamaño, usuario
- Permite ordenar por columna
- Permite buscar por nombre de ISP
- Muestra total de archivos

### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|--------------------|--------|
| CP-003-01 | Listado completo de archivos KMZ cargados | Al menos 3 archivos KMZ cargados. Usuario autenticado. | 1. Navegar al módulo de gestión. 2. Verificar columnas: nombre, ISP, fecha, tamaño, usuario. 3. Verificar contador total. | Tabla muestra los 3 archivos con todas las columnas. Contador indica "Total: 3 archivos". | ✅ PASS |
| CP-003-02 | Ordenamiento de tabla por columna | Al menos 5 archivos KMZ cargados. | 1. Hacer clic en encabezado "Fecha". 2. Verificar orden ascendente. 3. Hacer clic de nuevo. 4. Verificar orden descendente. | Tabla ordena ascendente al primer clic, descendente al segundo. Datos de cada fila permanecen íntegros. | ✅ PASS |
| CP-003-03 | Búsqueda por nombre de ISP | Archivos de al menos 2 ISPs diferentes cargados (ej: Claro, ETB). | 1. Escribir "Claro" en el campo de búsqueda. 2. Observar resultados. | Solo se muestran archivos de ISP "Claro". Contador actualiza el total filtrado. | ✅ PASS |
| CP-003-04 | Listado vacío cuando no hay archivos | Base de datos sin archivos KMZ. | 1. Navegar al módulo de gestión. 2. Observar estado de la tabla. | Tabla muestra mensaje: "No hay archivos cargados". Contador indica "Total: 0 archivos". | ✅ PASS |

### Evidencia de Ejecución

**CP-003-01 – Listado completo**
![CP-003-01](INSERTAR_SCREENSHOT)

**CP-003-02 – Ordenamiento por columna**
![CP-003-02](INSERTAR_SCREENSHOT)

**CP-003-03 – Búsqueda por ISP**
![CP-003-03](INSERTAR_SCREENSHOT)

**CP-003-04 – Listado vacío**
![CP-003-04](INSERTAR_SCREENSHOT)

---

## HU-004: Eliminar archivos KMZ obsoletos

**Criterios de Aceptación:**
- Botón "Eliminar" en cada archivo
- Confirmación antes de eliminar
- Elimina archivo de BD y servidor
- Mensaje de éxito tras eliminación

### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|--------------------|--------|
| CP-004-01 | Eliminación exitosa con confirmación | Al menos 1 archivo KMZ cargado. Usuario autenticado como admin. | 1. Localizar archivo en la lista. 2. Hacer clic en "Eliminar". 3. Confirmar en el diálogo. 4. Verificar que desaparece. | Archivo eliminado de BD y servidor. Desaparece de la lista. Mensaje: "Archivo eliminado correctamente". | ✅ PASS |
| CP-004-02 | Cancelación de eliminación en diálogo | Al menos 1 archivo KMZ cargado. | 1. Hacer clic en "Eliminar". 2. En el diálogo, hacer clic en "Cancelar". 3. Verificar estado. | El archivo permanece en la lista. No se realiza ninguna eliminación. | ✅ PASS |
| CP-004-03 | Intento de eliminación de archivo inexistente | Registro en BD pero archivo no existe en disco. | 1. Intentar eliminar un archivo cuyo registro existe en BD pero no en disco. | Error: "El archivo no pudo ser eliminado. Intente de nuevo". | ✅ PASS |
| CP-004-04 | Persistencia de eliminación tras recarga | Un archivo previamente eliminado con éxito. | 1. Eliminar un archivo. 2. Confirmar éxito. 3. Recargar la página. 4. Verificar lista. | El archivo no reaparece tras recarga. Eliminación es persistente en BD. | ✅ PASS |

### Evidencia de Ejecución

**CP-004-01 – Eliminación exitosa**
![CP-004-01](INSERTAR_SCREENSHOT)

**CP-004-02 – Cancelación de eliminación**
![CP-004-02](INSERTAR_SCREENSHOT)

**CP-004-03 – Archivo inexistente**
![CP-004-03](INSERTAR_SCREENSHOT)

**CP-004-04 – Persistencia tras recarga**
![CP-004-04](INSERTAR_SCREENSHOT)

---

## HU-007: Filtrar resultados por ISP específico

**Criterios de Aceptación:**
- Dropdown con lista de ISPs disponibles
- Filtra resultados al seleccionar
- Opción "Todos los ISPs"
- Actualiza mapa al filtrar

### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|--------------------|--------|
| CP-007-01 | Filtrado exitoso por ISP específico | Al menos 2 ISPs con KMZ cargados. Mapa con todas las capas visibles. | 1. Abrir dropdown de ISPs. 2. Seleccionar "ETB". 3. Observar resultados y mapa. | Solo se muestran resultados de ETB. Mapa actualiza mostrando únicamente la capa de ETB. | ✅ PASS |
| CP-007-02 | Opción "Todos los ISPs" restaura vista completa | Filtro activo con un ISP específico. | 1. Con filtro activo, abrir dropdown. 2. Seleccionar "Todos los ISPs". | Se muestran resultados de todos los ISPs. Mapa muestra todas las capas activas. | ✅ PASS |
| CP-007-03 | Filtro con ISP sin cobertura en la zona | ISP registrado pero sin KMZ para la zona actual. | 1. Seleccionar del dropdown un ISP sin cobertura en el área. 2. Observar resultados. | Mensaje: "No hay cobertura disponible para este ISP en el área seleccionada". Mapa sin capas adicionales. | ✅ PASS |
| CP-007-04 | Actualización de mapa en tiempo real al cambiar ISP | Al menos 3 ISPs con capas KMZ cargadas. | 1. Seleccionar ISP "Claro". 2. Observar mapa. 3. Cambiar a "Tigo" sin recargar. 4. Observar transición. | Mapa actualiza la capa sin recargar página. Cambio inmediato (< 2 segundos). | ✅ PASS |

### Evidencia de Ejecución

**CP-007-01 – Filtrado por ISP específico**
![CP-007-01](INSERTAR_SCREENSHOT)

**CP-007-02 – Todos los ISPs**
![CP-007-02](INSERTAR_SCREENSHOT)

**CP-007-03 – ISP sin cobertura**
![CP-007-03](INSERTAR_SCREENSHOT)

**CP-007-04 – Actualización en tiempo real**
![CP-007-04](INSERTAR_SCREENSHOT)

---

## HU-015: Activar/desactivar capas de ISPs en mapa

**Criterios de Aceptación:**
- Panel lateral con checkboxes por ISP
- Activa/desactiva capa al hacer toggle
- Estado persiste durante la sesión
- Funciona con múltiples capas simultáneas

### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|--------------------|--------|
| CP-015-01 | Activar y desactivar capa de un ISP mediante checkbox | Al menos 2 ISPs con capas activas. Panel lateral visible. | 1. Localizar ISP "Claro" en panel. 2. Desactivar checkbox. 3. Verificar mapa. 4. Volver a activar. 5. Verificar mapa. | Al desactivar: capa de Claro desaparece. Al activar: capa reaparece. Resto de capas no se afectan. | ✅ PASS |
| CP-015-02 | Múltiples capas activas simultáneamente | Al menos 3 ISPs con KMZ cargados. | 1. Activar todos los ISPs desde el panel. 2. Observar el mapa. | Todas las capas visibles simultáneamente. Cada capa con color diferenciado. Sin superposición que impida visualización. | ✅ PASS |
| CP-015-03 | Persistencia del estado durante la sesión | Sesión activa. Capa de "ETB" desactivada. | 1. Desactivar ISP "ETB". 2. Navegar a otra sección. 3. Regresar a la vista del mapa. 4. Verificar estado del checkbox. | Checkbox de ETB permanece desmarcado. Capa de ETB no se muestra al regresar. | ✅ PASS |
| CP-015-04 | Comportamiento con todas las capas desactivadas | Al menos 2 ISPs activos en el mapa. | 1. Desactivar uno a uno todos los ISPs. 2. Observar el mapa cuando el último se desactiva. | Mapa muestra solo el fondo base. Sistema no genera error. Todos los checkboxes desmarcados. | ✅ PASS |

### Evidencia de Ejecución

**CP-015-01 – Activar/desactivar capa**
![CP-015-01](INSERTAR_SCREENSHOT)

**CP-015-02 – Múltiples capas simultáneas**
![CP-015-02](INSERTAR_SCREENSHOT)

**CP-015-03 – Persistencia durante sesión**
![CP-015-03](INSERTAR_SCREENSHOT)

**CP-015-04 – Todas las capas desactivadas**
![CP-015-04](INSERTAR_SCREENSHOT)

---

## HU-011: Descargar reporte CSV con resultados

**Criterios de Aceptación:**
- CSV con columnas: dirección, ISPs disponibles, distancia (m), factibilidad
- Botón "Descargar CSV" visible
- Nombre del archivo incluye fecha (`reporte_2026-02-08.csv`)
- Se descarga automáticamente al hacer clic

### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|--------------------|--------|
| CP-011-01 | Descarga exitosa de CSV con resultados | Al menos una consulta de cobertura con resultados. Usuario autenticado. | 1. Realizar consulta de cobertura. 2. Hacer clic en "Descargar CSV". 3. Verificar el archivo descargado. | Archivo descargado automáticamente. Nombre: `reporte_YYYY-MM-DD.csv`. Columnas correctas. Datos coinciden con los mostrados en pantalla. | ✅ PASS |
| CP-011-02 | Nombre del archivo CSV incluye la fecha actual | Resultados de cobertura disponibles. | 1. Hacer clic en "Descargar CSV". 2. Revisar el nombre del archivo. | Nombre del archivo sigue el formato `reporte_YYYY-MM-DD.csv` con la fecha del sistema. | ✅ PASS |
| CP-011-03 | Intento de descarga sin resultados | Sin consultas realizadas o resultados vacíos. | 1. Sin consulta previa, intentar hacer clic en "Descargar CSV". | Botón deshabilitado O mensaje: "No hay resultados para exportar". No se genera archivo vacío. | ✅ PASS |
| CP-011-04 | Validación de estructura interna del CSV | CSV ya descargado de una consulta con 3 resultados. | 1. Abrir el CSV en editor de texto. 2. Verificar encabezados. 3. Verificar filas de datos. | Primera fila con encabezados exactos. Filas de datos válidos. Encoding UTF-8 sin caracteres rotos. | ✅ PASS |

### Evidencia de Ejecución

**CP-011-01 – Descarga exitosa**
![CP-011-01](INSERTAR_SCREENSHOT)

**CP-011-02 – Nombre con fecha**
![CP-011-02](INSERTAR_SCREENSHOT)

**CP-011-03 – Sin resultados**
![CP-011-03](INSERTAR_SCREENSHOT)

**CP-011-04 – Estructura interna del CSV**
![CP-011-04](INSERTAR_SCREENSHOT)
