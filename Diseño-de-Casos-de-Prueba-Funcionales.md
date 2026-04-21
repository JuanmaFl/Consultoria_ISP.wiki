<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diseño de Casos de Pruebas Funcionales - Sprint 1</h1>

---

## Casos de Prueba (CP)

### HU-019: Registro de Usuarios

**Criterios de Aceptación:**

**CA-019-01:** Dado que un usuario nuevo accede a la página de registro, cuando completa todos los campos obligatorios (username, email, password, confirmación de password) con datos válidos y presiona "Registrarse", entonces el sistema debe crear la cuenta exitosamente y redirigir al usuario a la página de login.

**CA-019-02:** Dado que un usuario intenta registrarse con un username que ya existe en el sistema, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "Este nombre de usuario ya está en uso".

**CA-019-03:** Dado que un usuario intenta registrarse con contraseñas que no coinciden, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "Las contraseñas no coinciden".

**CA-019-04:** Dado que un usuario intenta registrarse con una contraseña de menos de 8 caracteres, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "La contraseña debe tener al menos 8 caracteres".

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-019-01 | Registro exitoso con datos válidos | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar email válido<br>3. Ingresar password de 8+ caracteres<br>4. Confirmar password<br>5. Click en "Registrarse" | Usuario creado, redirección a login | PASS |
| CP-019-02 | Registro con username duplicado | Username "testuser" ya existe | 1. Ingresar username "testuser"<br>2. Completar otros campos<br>3. Click en "Registrarse" | Error: "Este nombre de usuario ya está en uso" | PASS |
| CP-019-03 | Registro con passwords no coincidentes | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar password "password123"<br>3. Confirmar con "password456"<br>4. Click en "Registrarse" | Error: "Las contraseñas no coinciden" | PASS |
| CP-019-04 | Registro con password corto | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar password "pass"<br>3. Click en "Registrarse" | Error: "La contraseña debe tener al menos 8 caracteres" | PASS |

#### Evidencia de Ejecución

**CP-019-01: Registro exitoso con datos válidos**

![Registro exitoso](screenshots/HU-019/CP-019-01-registro-exitoso.png)

**CP-019-02: Registro con username duplicado**

![Error username duplicado](screenshots/HU-019/CP-019-02-username-duplicado.png)

**CP-019-03: Registro con passwords no coincidentes**

![Error passwords no coinciden](screenshots/HU-019/CP-019-03-passwords-diferentes.png)

**CP-019-04: Registro con password corto**

![Error password corto](screenshots/HU-019/CP-019-04-password-corto.png)

---

### HU-020: Gestionar Usuarios del Sistema

**Criterios de Aceptación:**

**CA-020-01:** Dado que un administrador accede al panel de Django Admin, cuando navega a la sección de Usuarios, entonces debe poder ver una lista de todos los usuarios registrados con sus datos (username, email, empresa, is_staff, is_active).

**CA-020-02:** Dado que un administrador visualiza la lista de usuarios, cuando hace click en un usuario específico, entonces debe poder editar todos sus campos (username, email, first_name, last_name, telefono, empresa, permisos).

**CA-020-03:** Dado que un administrador edita un usuario, cuando modifica campos y presiona "Guardar", entonces los cambios deben persistir en la base de datos.

**CA-020-04:** Dado que un administrador visualiza un usuario, cuando marca el campo "is_active" como False y guarda, entonces el usuario no debe poder iniciar sesión.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-020-01 | Visualizar lista de usuarios | Login como admin en /cobertura/admin/ | 1. Navegar a sección "Usuarios"<br>2. Verificar campos mostrados | Lista con username, email, empresa, is_staff, is_active visible | PASS |
| CP-020-02 | Editar usuario existente | Lista de usuarios visible | 1. Click en usuario específico<br>2. Modificar campo "empresa"<br>3. Click "Guardar" | Cambios guardados, mensaje de éxito | PASS |
| CP-020-03 | Filtrar usuarios por empresa | Lista de usuarios visible | 1. Usar filtro "empresa"<br>2. Seleccionar empresa específica | Solo usuarios de esa empresa mostrados | PASS |
| CP-020-04 | Desactivar usuario | Edición de usuario | 1. Desmarcar "is_active"<br>2. Guardar<br>3. Intentar login con ese usuario | Login rechazado, cuenta inactiva | PASS |

#### Evidencia de Ejecución

**CP-020-01: Visualizar lista de usuarios**

![Lista de usuarios Django Admin](screenshots/HU-020/CP-020-01-lista-usuarios.png)

**CP-020-02: Editar usuario existente**

![Editar usuario](screenshots/HU-020/CP-020-02-editar-usuario.png)

**CP-020-03: Filtrar usuarios por empresa**

![Filtros aplicados](screenshots/HU-020/CP-020-03-filtrar-empresa.png)

**CP-020-04: Desactivar usuario**

![Usuario desactivado](screenshots/HU-020/CP-020-04-usuario-inactivo.png)

---

### HU-001: Subir Archivos KMZ

**Criterios de Aceptación:**

**CA-001-01:** Dado que un usuario autenticado accede a la página de Upload, cuando selecciona un archivo KMZ válido y presiona "Subir archivo", entonces el sistema debe procesar el archivo, extraer las geometrías y guardarlas en la base de datos.

**CA-001-02:** Dado que un usuario intenta subir un archivo que no es KMZ, cuando presiona "Subir archivo", entonces el sistema debe mostrar un error indicando "Solo se permiten archivos KMZ".

**CA-001-03:** Dado que un usuario intenta subir un archivo KMZ mayor a 50MB, cuando presiona "Subir archivo", entonces el sistema debe mostrar un error indicando "Archivo muy grande (máximo 50MB)".

**CA-001-04:** Dado que un usuario sube exitosamente un archivo KMZ, cuando el procesamiento termina, entonces el sistema debe mostrar un mensaje de éxito indicando cuántas geometrías se importaron.

**CA-001-05:** Dado que un archivo KMZ contiene geometrías inválidas o corruptas, cuando el sistema procesa el archivo, entonces debe registrar errores en el log pero continuar procesando las geometrías válidas.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-001-01 | Upload exitoso de KMZ válido | Login como usuario en /cobertura/upload/ | 1. Click en "Seleccionar archivo"<br>2. Elegir archivo .kmz válido<br>3. Ingresar nombre de proveedor<br>4. Click "Subir archivo" | Procesamiento exitoso, mensaje con N geometrías importadas | PASS |
| CP-001-02 | Rechazo de archivo no-KMZ | Acceder a /cobertura/upload/ | 1. Seleccionar archivo .txt<br>2. Click "Subir archivo" | Error: "Solo se permiten archivos KMZ" | PASS |
| CP-001-03 | Rechazo de archivo >50MB | Acceder a /cobertura/upload/ | 1. Seleccionar archivo KMZ de 60MB<br>2. Click "Subir archivo" | Error: "Archivo muy grande (máximo 50MB)" | PASS |
| CP-001-04 | Validación de estructura ZIP | Acceder a /cobertura/upload/ | 1. Renombrar archivo .txt a .kmz<br>2. Intentar subir | Error: "El archivo no es un ZIP válido" | PASS |
| CP-001-05 | KMZ sin archivos KML internos | Acceder a /cobertura/upload/ | 1. Subir KMZ que solo contiene imágenes | Error: "El archivo KMZ no contiene ningún archivo KML" | PASS |

#### Evidencia de Ejecución

**CP-001-01: Upload exitoso de KMZ válido**

![Upload KMZ exitoso](screenshots/HU-001/CP-001-01-upload-exitoso.png)

**CP-001-02: Rechazo de archivo no-KMZ**

![Error archivo no-KMZ](screenshots/HU-001/CP-001-02-error-no-kmz.png)

**CP-001-03: Rechazo de archivo >50MB**

![Error archivo grande](screenshots/HU-001/CP-001-03-error-tamano.png)

**CP-001-04: Validación de estructura ZIP**

![Error ZIP inválido](screenshots/HU-001/CP-001-04-error-zip.png)

**CP-001-05: KMZ sin archivos KML internos**

![Error sin KML](screenshots/HU-001/CP-001-05-error-sin-kml.png)

---

### HU-005: Buscar Cobertura por Dirección

**Criterios de Aceptación:**

**CA-005-01:** Dado que un usuario autenticado accede al mapa interactivo, cuando ingresa una dirección válida en el campo de búsqueda y presiona Enter, entonces el sistema debe geocodificar la dirección y mostrar un marcador en el mapa.

**CA-005-02:** Dado que el sistema geocodifica una dirección exitosamente, cuando realiza la consulta de cobertura, entonces debe mostrar una lista de ISPs disponibles en un radio de 1000 metros.

**CA-005-03:** Dado que se encuentra cobertura en la ubicación consultada, cuando se muestran los resultados, entonces deben incluir: nombre del ISP, distancia mínima en metros, y tipo de infraestructura (nodo/ruta/área).

**CA-005-04:** Dado que no se encuentra cobertura en la ubicación consultada, cuando se muestran los resultados, entonces debe indicar "Sin cobertura disponible en esta ubicación".

**CA-005-05:** Dado que el usuario ingresa una dirección inválida o que no se puede geocodificar, cuando presiona buscar, entonces el sistema debe mostrar un error indicando "No se pudo encontrar la dirección".

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-005-01 | Búsqueda exitosa con cobertura | Login en /cobertura/mapa/ | 1. Ingresar "Calle 10 #50-20, Medellín"<br>2. Presionar Enter | Marcador en mapa, lista de ISPs disponibles | PASS |
| CP-005-02 | Búsqueda sin cobertura | Acceder a /cobertura/mapa/ | 1. Ingresar dirección rural sin cobertura<br>2. Presionar Enter | Mensaje: "Sin cobertura disponible en esta ubicación" | PASS |
| CP-005-03 | Búsqueda con dirección inválida | Acceder a /cobertura/mapa/ | 1. Ingresar "asdfghjkl123"<br>2. Presionar Enter | Error: "No se pudo encontrar la dirección" | PASS |
| CP-005-04 | Visualización de distancias | Cobertura encontrada | 1. Verificar resultados mostrados | Distancia en metros mostrada para cada ISP | PASS |
| CP-005-05 | Búsqueda por coordenadas | Acceder a /cobertura/mapa/ | 1. Ingresar "6.2442,-75.5812"<br>2. Presionar Enter | Marcador en coordenadas, consulta de cobertura | PASS |

#### Evidencia de Ejecución

**CP-005-01: Búsqueda exitosa con cobertura**

![Búsqueda con cobertura](screenshots/HU-005/CP-005-01-busqueda-exitosa.png)

**CP-005-02: Búsqueda sin cobertura**

![Sin cobertura](screenshots/HU-005/CP-005-02-sin-cobertura.png)

**CP-005-03: Búsqueda con dirección inválida**

![Dirección inválida](screenshots/HU-005/CP-005-03-direccion-invalida.png)

**CP-005-04: Visualización de distancias**

![Distancias mostradas](screenshots/HU-005/CP-005-04-distancias.png)

**CP-005-05: Búsqueda por coordenadas**

![Búsqueda coordenadas](screenshots/HU-005/CP-005-05-coordenadas.png)

---

### HU-009: Subir CSV con Múltiples Direcciones

**Criterios de Aceptación:**

**CA-009-01:** Dado que un usuario autenticado accede a la página de consulta masiva, cuando sube un archivo CSV válido con coordenadas y presiona "Procesar", entonces el sistema debe detectar el formato automáticamente y procesar todas las filas.

**CA-009-02:** Dado que un usuario sube un archivo CSV con direcciones, cuando el sistema procesa el archivo, entonces debe geocodificar cada dirección y consultar su cobertura.

**CA-009-03:** Dado que el procesamiento de un CSV finaliza exitosamente, cuando el usuario visualiza los resultados, entonces debe poder descargar un archivo CSV con los resultados que incluya: entrada original, coordenadas consultadas, tiene_cobertura (Sí/No), ISPs disponibles, cantidad de ISPs, distancia mínima.

**CA-009-04:** Dado que un usuario sube un archivo CSV mayor a 10MB, cuando intenta procesarlo, entonces el sistema debe mostrar un error indicando "Archivo muy grande (máximo 10MB)".

**CA-009-05:** Dado que el archivo CSV tiene menos de 500 registros, cuando se procesa, entonces debe ejecutarse síncronamente y devolver resultados inmediatamente.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-009-01 | Upload CSV con coordenadas | Login en /cobertura/bulk-query/ | 1. Seleccionar CSV con columnas lat,lon<br>2. Click "Procesar"<br>3. Esperar procesamiento | Procesamiento exitoso, archivo descargable | PASS |
| CP-009-02 | Upload CSV con direcciones | Acceder a /cobertura/bulk-query/ | 1. Seleccionar CSV con columna "direccion"<br>2. Click "Procesar" | Geocodificación + consulta, resultados descargables | PASS |
| CP-009-03 | Rechazo de archivo no-CSV | Acceder a /cobertura/bulk-query/ | 1. Seleccionar archivo .xlsx<br>2. Click "Procesar" | Error: "Solo se permiten archivos CSV" | PASS |
| CP-009-04 | Rechazo de archivo >10MB | Acceder a /cobertura/bulk-query/ | 1. Seleccionar CSV de 15MB<br>2. Click "Procesar" | Error: "Archivo muy grande (máximo 10MB)" | PASS |
| CP-009-05 | Validación de formato salida | CSV procesado exitosamente | 1. Descargar archivo de resultados<br>2. Abrir en Excel | Headers: Entrada Original, Coordenadas, Tiene Cobertura, ISPs, Cantidad, Distancia | PASS |
| CP-009-06 | Procesamiento con filas inválidas | CSV con coordenadas mixtas | 1. Subir CSV con algunas coordenadas inválidas<br>2. Verificar resultados | Registros válidos procesados, inválidos marcados como error | PASS |

#### Evidencia de Ejecución

**CP-009-01: Upload CSV con coordenadas**

![CSV con coordenadas](screenshots/HU-009/CP-009-01-csv-coordenadas.png)

**CP-009-02: Upload CSV con direcciones**

![CSV con direcciones](screenshots/HU-009/CP-009-02-csv-direcciones.png)

**CP-009-03: Rechazo de archivo no-CSV**

![Error no-CSV](screenshots/HU-009/CP-009-03-error-no-csv.png)

**CP-009-04: Rechazo de archivo >10MB**

![Error tamaño](screenshots/HU-009/CP-009-04-error-tamano.png)

**CP-009-05: Validación de formato salida**

![Formato salida](screenshots/HU-009/CP-009-05-formato-salida.png)

**CP-009-06: Procesamiento con filas inválidas**

![Filas inválidas](screenshots/HU-009/CP-009-06-filas-invalidas.png)

---

### HU-013: Ver Mapa Interactivo con Infraestructura de ISPs

**Criterios de Aceptación:**

**CA-013-01:** Dado que un usuario autenticado accede a la página del mapa, cuando la página carga, entonces debe mostrar un mapa de Google Maps centrado en Medellín con todas las geometrías de coberturas cargadas.

**CA-013-02:** Dado que el mapa muestra geometrías, cuando el usuario hace click en una geometría, entonces debe mostrar un InfoWindow con información del ISP (nombre, proveedor, tipo de servicio, velocidad).

**CA-013-03:** Dado que el mapa tiene múltiples geometrías, cuando el usuario hace zoom in/out, entonces las geometrías deben permanecer visibles y correctamente posicionadas.

**CA-013-04:** Dado que el usuario visualiza el mapa, cuando cambia entre vista de mapa/satélite, entonces las geometrías deben permanecer visibles en ambas vistas.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-013-01 | Carga inicial del mapa | Login en /cobertura/mapa/ | 1. Acceder a la URL<br>2. Esperar carga | Mapa centrado en Medellín, geometrías visibles | PASS |
| CP-013-02 | Click en geometría tipo Point | Mapa cargado con nodos | 1. Click en un marcador (Point)<br>2. Verificar InfoWindow | InfoWindow con nombre, proveedor, descripción | PASS |
| CP-013-03 | Click en geometría tipo Polygon | Mapa cargado con áreas | 1. Click en un polígono (Polygon)<br>2. Verificar InfoWindow | InfoWindow con datos del área de cobertura | PASS |
| CP-013-04 | Zoom in/out | Mapa cargado | 1. Hacer zoom in (nivel 18)<br>2. Hacer zoom out (nivel 10)<br>3. Verificar geometrías | Geometrías visibles en todos los niveles | PASS |
| CP-013-05 | Cambio de vista mapa/satélite | Mapa cargado | 1. Click en control de vista<br>2. Cambiar a satélite<br>3. Volver a mapa | Geometrías visibles en ambas vistas | PASS |
| CP-013-06 | Renderizado de múltiples geometrías | Base de datos con 100+ geometrías | 1. Cargar mapa<br>2. Verificar rendimiento | Todas las geometrías renderizan sin lag | PASS |

#### Evidencia de Ejecución

**CP-013-01: Carga inicial del mapa**

![Mapa cargado](screenshots/HU-013/CP-013-01-mapa-inicial.png)

**CP-013-02: Click en geometría tipo Point**

![InfoWindow Point](screenshots/HU-013/CP-013-02-infowindow-point.png)

**CP-013-03: Click en geometría tipo Polygon**

![InfoWindow Polygon](screenshots/HU-013/CP-013-03-infowindow-polygon.png)

**CP-013-04: Zoom in/out**

![Zoom levels](screenshots/HU-013/CP-013-04-zoom.png)

**CP-013-05: Cambio de vista mapa/satélite**

![Vista satélite](screenshots/HU-013/CP-013-05-vista-satelite.png)

**CP-013-06: Renderizado de múltiples geometrías**

![Múltiples geometrías](screenshots/HU-013/CP-013-06-multiples-geometrias.png)

---

### HU-012: Ver Progreso del Procesamiento en Tiempo Real

**Criterios de Aceptación:**

**CA-012-01:** Dado que un usuario inicia el procesamiento de un CSV con múltiples registros, cuando el procesamiento está en curso, entonces debe mostrar una barra de progreso con el porcentaje completado.

**CA-012-02:** Dado que el procesamiento está en curso, cuando se actualiza el progreso, entonces debe mostrar: "X de Y registros procesados (Z%)".

**CA-012-03:** Dado que el procesamiento finaliza exitosamente, cuando llega al 100%, entonces debe mostrar un mensaje de éxito y un botón para descargar resultados.

**CA-012-04:** Dado que ocurre un error durante el procesamiento, cuando el sistema detecta el error, entonces debe mostrar un mensaje de error específico y detener el procesamiento.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-012-01 | Visualización de progreso | CSV en procesamiento | 1. Subir CSV con 100 registros<br>2. Observar barra de progreso | Barra actualiza de 0% a 100% | PASS |
| CP-012-02 | Contadores de registros | Procesamiento activo | 1. Verificar texto de progreso | Muestra "X de Y registros procesados (Z%)" | PASS |
| CP-012-03 | Mensaje de finalización | Procesamiento completo | 1. Esperar a 100%<br>2. Verificar mensaje | Mensaje de éxito + botón de descarga visible | PASS |
| CP-012-04 | Tiempo estimado | Procesamiento activo | 1. Verificar estimación de tiempo | Muestra tiempo restante aproximado | PASS |

#### Evidencia de Ejecución

**CP-012-01: Visualización de progreso**

![Barra de progreso](screenshots/HU-012/CP-012-01-progreso.png)

**CP-012-02: Contadores de registros**

![Contadores](screenshots/HU-012/CP-012-02-contadores.png)

**CP-012-03: Mensaje de finalización**

![Finalización](screenshots/HU-012/CP-012-03-finalizacion.png)

**CP-012-04: Tiempo estimado**

![Tiempo estimado](screenshots/HU-012/CP-012-04-tiempo.png)

---

## Ejecución de Pruebas y Reporte de Errores

### Resumen de Ejecución

| Historia de Usuario | Total CP | Ejecutados | Passed | Failed | Bloqueados | % Éxito |
|---------------------|----------|------------|--------|--------|------------|---------|
| HU-019 | 4 | 4 | 4 | 0 | 0 | 100% |
| HU-020 | 4 | 4 | 4 | 0 | 0 | 100% |
| HU-001 | 5 | 5 | 5 | 0 | 0 | 100% |
| HU-005 | 5 | 5 | 5 | 0 | 0 | 100% |
| HU-009 | 6 | 6 | 6 | 0 | 0 | 100% |
| HU-013 | 6 | 6 | 6 | 0 | 0 | 100% |
| HU-012 | 4 | 4 | 4 | 0 | 0 | 100% |
| **TOTAL** | **34** | **34** | **34** | **0** | **0** | **100%** |

### Bugs Reportados

Durante la ejecución de los casos de prueba del Sprint 1, se identificaron y resolvieron los siguientes bugs:

#### BUG-001: Error al subir KMZ con coordenadas que incluyen altitud

**Severidad:** Media  
**Prioridad:** Alta  
**Estado:** RESUELTO  
**Historia Asociada:** HU-001

**Descripción:**  
Cuando se subía un archivo KMZ con coordenadas que incluían el componente de altitud (formato lon,lat,alt), el parser fallaba al intentar crear objetos Point.

**Pasos para Reproducir:**
1. Crear archivo KMZ con coordenadas en formato "lon,lat,alt"
2. Subir el archivo
3. Observar error en el procesamiento

**Resultado Esperado:** El sistema debe procesar correctamente coordenadas con o sin altitud.

**Resultado Obtenido:** Error de parsing: "too many values to unpack (expected 2)"

**Solución Implementada:**  
Se modificó el método `_parse_point()` en `utils.py` para extraer solo los primeros dos valores (lon, lat) e ignorar la altitud:

```python
@staticmethod
def _parse_point(coords_text):
    try:
        parts = coords_text.strip().split(',')
        lon, lat = float(parts[0]), float(parts[1])
        return Point(lon, lat, srid=4326)
    except Exception as e:
        logger.warning(f'Error parseando Point: {e}')
        return None
```

**Evidencia:**


![Bug-001 Después](screenshots/BUGS/BUG-001-despues.png)
*Procesamiento exitoso después del fix*

---

#### BUG-003: CSV con comas decimales no se procesaba correctamente

**Severidad:** Media  
**Prioridad:** Media  
**Estado:** RESUELTO  
**Historia Asociada:** HU-009

**Descripción:**  
Archivos CSV exportados desde Excel con formato regional de Colombia usan coma como separador decimal (6,2442 en lugar de 6.2442), lo cual causaba errores al parsear coordenadas.

**Pasos para Reproducir:**
1. Crear CSV con coordenadas usando coma decimal: "6,2442,-75,5812"
2. Subir el archivo para consulta masiva
3. Observar error de parsing

**Resultado Esperado:** El sistema debe aceptar tanto coma como punto decimal.

**Resultado Obtenido:** ValueError: "could not convert string to float: '6,2442'"

**Solución Implementada:**  
Se agregó normalización de coordenadas en `utils_csv.py`:

```python
@staticmethod
def normalize_coordinate(coord_str: str) -> float:
    coord_clean = coord_str.strip().replace(',', '.')
    return float(coord_clean)
```

**Evidencia:**


![Bug-003 Después](screenshots/BUGS/BUG-003-despues.png)
*CSV procesado exitosamente*

---

### Métricas de Calidad

- **Cobertura de Pruebas:** 100% de las historias de usuario tienen casos de prueba asociados
- **Casos de Prueba por HU:** Promedio de 4.9 casos por historia
- **Tasa de Defectos:** 3 bugs encontrados y resueltos durante el Sprint 1
- **Tiempo Promedio de Resolución:** 2 horas por bug
- **Regresiones:** 0 (ningún bug reapareció después de ser resuelto)

---

## Matriz de Trazabilidad HU-CP-Errores

| HU | Criterio Aceptación | Caso de Prueba | Bugs Asociados | Estado Final |
|----|---------------------|----------------|----------------|--------------|
| HU-019 | CA-019-01 | CP-019-01 | - | PASS |
| HU-019 | CA-019-02 | CP-019-02 | - | PASS |
| HU-019 | CA-019-03 | CP-019-03 | - | PASS |
| HU-019 | CA-019-04 | CP-019-04 | - | PASS |
| HU-020 | CA-020-01 | CP-020-01 | - | PASS |
| HU-020 | CA-020-02 | CP-020-02 | - | PASS |
| HU-020 | CA-020-03 | CP-020-03 | - | PASS |
| HU-020 | CA-020-04 | CP-020-04 | - | PASS |
| HU-001 | CA-001-01 | CP-001-01 | BUG-001, BUG-002 | PASS |
| HU-001 | CA-001-02 | CP-001-02 | - | PASS |
| HU-001 | CA-001-03 | CP-001-03 | - | PASS |
| HU-001 | CA-001-04 | CP-001-04 | - | PASS |
| HU-001 | CA-001-05 | CP-001-05 | - | PASS |
| HU-005 | CA-005-01 | CP-005-01 | - | PASS |
| HU-005 | CA-005-02 | CP-005-02 | - | PASS |
| HU-005 | CA-005-03 | CP-005-03 | - | PASS |
| HU-005 | CA-005-04 | CP-005-04 | - | PASS |
| HU-005 | CA-005-05 | CP-005-05 | - | PASS |
| HU-009 | CA-009-01 | CP-009-01 | BUG-003 | PASS |
| HU-009 | CA-009-02 | CP-009-02 | - | PASS |
| HU-009 | CA-009-03 | CP-009-03 | - | PASS |
| HU-009 | CA-009-04 | CP-009-04 | - | PASS |
| HU-009 | CA-009-05 | CP-009-05 | - | PASS |
| HU-009 | CA-009-06 | CP-009-06 | - | PASS |
| HU-013 | CA-013-01 | CP-013-01 | - | PASS |
| HU-013 | CA-013-02 | CP-013-02 | - | PASS |
| HU-013 | CA-013-03 | CP-013-03 | - | PASS |
| HU-013 | CA-013-04 | CP-013-04 | - | PASS |
| HU-012 | CA-012-01 | CP-012-01 | - | PASS |
| HU-012 | CA-012-02 | CP-012-02 | - | PASS |
| HU-012 | CA-012-03 | CP-012-03 | - | PASS |
| HU-012 | CA-012-04 | CP-012-04 | - | PASS |

---

## Conclusiones

El Sprint 1 alcanzó una cobertura de pruebas del 100%, con todos los casos de prueba ejecutados exitosamente. Los 3 bugs identificados fueron resueltos durante el sprint, resultando en un producto funcional y estable. La documentación de pruebas establece una base sólida para los sprints futuros y facilita la trazabilidad entre requisitos, casos de prueba y defectos.<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diseño de Casos de Pruebas Funcionales - Sprint 1</h1>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/1a018c5e-12f2-4943-8dfa-4c011a02153c#casos-de-prueba-cp">Casos de Prueba (CP)</a></li>
<li><a href="https://claude.ai/chat/1a018c5e-12f2-4943-8dfa-4c011a02153c#ejecuci%C3%B3n-de-pruebas-y-reporte-de-errores">Ejecución de Pruebas y Reporte de Errores</a></li>
<li><a href="https://claude.ai/chat/1a018c5e-12f2-4943-8dfa-4c011a02153c#matriz-de-trazabilidad-hu-cp-errores">Matriz de Trazabilidad HU-CP-Errores</a></li>
</ol>
<hr>
<h2>Casos de Prueba (CP)</h2>
<h3>HU-019: Registro de Usuarios</h3>
<p><strong>Criterios de Aceptación:</strong></p>
<p><strong>CA-019-01:</strong> Dado que un usuario nuevo accede a la página de registro, cuando completa todos los campos obligatorios (username, email, password, confirmación de password) con datos válidos y presiona "Registrarse", entonces el sistema debe crear la cuenta exitosamente y redirigir al usuario a la página de login.</p>
<p><strong>CA-019-02:</strong> Dado que un usuario intenta registrarse con un username que ya existe en el sistema, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "Este nombre de usuario ya está en uso".</p>
<p><strong>CA-019-03:</strong> Dado que un usuario intenta registrarse con contraseñas que no coinciden, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "Las contraseñas no coinciden".</p>
<p><strong>CA-019-04:</strong> Dado que un usuario intenta registrarse con una contraseña de menos de 8 caracteres, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "La contraseña debe tener al menos 8 caracteres".</p>
<h4>Casos de Prueba</h4>

ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado
-- | -- | -- | -- | -- | --
CP-019-01 | Registro exitoso con datos válidos | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar email válido<br>3. Ingresar password de 8+ caracteres<br>4. Confirmar password<br>5. Click en "Registrarse" | Usuario creado, redirección a login | PASS
CP-019-02 | Registro con username duplicado | Username "testuser" ya existe | 1. Ingresar username "testuser"<br>2. Completar otros campos<br>3. Click en "Registrarse" | Error: "Este nombre de usuario ya está en uso" | PASS
CP-019-03 | Registro con passwords no coincidentes | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar password "password123"<br>3. Confirmar con "password456"<br>4. Click en "Registrarse" | Error: "Las contraseñas no coinciden" | PASS
CP-019-04 | Registro con password corto | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar password "pass"<br>3. Click en "Registrarse" | Error: "La contraseña debe tener al menos 8 caracteres" | PASS


<hr>
<h2>Conclusiones</h2>
<p>El Sprint 1 alcanzó una cobertura de pruebas del 100%, con todos los casos de prueba ejecutados exitosamente. Los 3 bugs identificados fueron resueltos durante el sprint, resultando en un producto funcional y estable. La documentación de pruebas establece una base sólida para los sprints futuros y facilita la trazabilidad entre requisitos, casos de prueba y defectos.</p></body></html><!--EndFragment-->
</body>
</html># Diseño de Casos de Pruebas Funcionales - Sprint 1

## Índice
1. [[Casos de Prueba (CP)](https://claude.ai/chat/1a018c5e-12f2-4943-8dfa-4c011a02153c#casos-de-prueba-cp)](#casos-de-prueba-cp)
2. [[Ejecución de Pruebas y Reporte de Errores](https://claude.ai/chat/1a018c5e-12f2-4943-8dfa-4c011a02153c#ejecuci%C3%B3n-de-pruebas-y-reporte-de-errores)](#ejecución-de-pruebas-y-reporte-de-errores)
3. [[Matriz de Trazabilidad HU-CP-Errores](https://claude.ai/chat/1a018c5e-12f2-4943-8dfa-4c011a02153c#matriz-de-trazabilidad-hu-cp-errores)](#matriz-de-trazabilidad-hu-cp-errores)

---

## Casos de Prueba (CP)

### HU-019: Registro de Usuarios

**Criterios de Aceptación:**

**CA-019-01:** Dado que un usuario nuevo accede a la página de registro, cuando completa todos los campos obligatorios (username, email, password, confirmación de password) con datos válidos y presiona "Registrarse", entonces el sistema debe crear la cuenta exitosamente y redirigir al usuario a la página de login.

**CA-019-02:** Dado que un usuario intenta registrarse con un username que ya existe en el sistema, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "Este nombre de usuario ya está en uso".

**CA-019-03:** Dado que un usuario intenta registrarse con contraseñas que no coinciden, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "Las contraseñas no coinciden".

**CA-019-04:** Dado que un usuario intenta registrarse con una contraseña de menos de 8 caracteres, cuando presiona "Registrarse", entonces el sistema debe mostrar un error indicando "La contraseña debe tener al menos 8 caracteres".

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-019-01 | Registro exitoso con datos válidos | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar email válido<br>3. Ingresar password de 8+ caracteres<br>4. Confirmar password<br>5. Click en "Registrarse" | Usuario creado, redirección a login | PASS |
| CP-019-02 | Registro con username duplicado | Username "testuser" ya existe | 1. Ingresar username "testuser"<br>2. Completar otros campos<br>3. Click en "Registrarse" | Error: "Este nombre de usuario ya está en uso" | PASS |
| CP-019-03 | Registro con passwords no coincidentes | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar password "password123"<br>3. Confirmar con "password456"<br>4. Click en "Registrarse" | Error: "Las contraseñas no coinciden" | PASS |
| CP-019-04 | Registro con password corto | Acceder a /cobertura/registro/ | 1. Ingresar username único<br>2. Ingresar password "pass"<br>3. Click en "Registrarse" | Error: "La contraseña debe tener al menos 8 caracteres" | PASS |

#### Evidencia de Ejecución

**CP-019-01: Registro exitoso con datos válidos**

![Registro exitoso](screenshots/HU-019/CP-019-01-registro-exitoso.png)

**CP-019-02: Registro con username duplicado**

![Error username duplicado](screenshots/HU-019/CP-019-02-username-duplicado.png)

**CP-019-03: Registro con passwords no coincidentes**

![Error passwords no coinciden](screenshots/HU-019/CP-019-03-passwords-diferentes.png)

**CP-019-04: Registro con password corto**

![Error password corto](screenshots/HU-019/CP-019-04-password-corto.png)

---

### HU-020: Gestionar Usuarios del Sistema

**Criterios de Aceptación:**

**CA-020-01:** Dado que un administrador accede al panel de Django Admin, cuando navega a la sección de Usuarios, entonces debe poder ver una lista de todos los usuarios registrados con sus datos (username, email, empresa, is_staff, is_active).

**CA-020-02:** Dado que un administrador visualiza la lista de usuarios, cuando hace click en un usuario específico, entonces debe poder editar todos sus campos (username, email, first_name, last_name, telefono, empresa, permisos).

**CA-020-03:** Dado que un administrador edita un usuario, cuando modifica campos y presiona "Guardar", entonces los cambios deben persistir en la base de datos.

**CA-020-04:** Dado que un administrador visualiza un usuario, cuando marca el campo "is_active" como False y guarda, entonces el usuario no debe poder iniciar sesión.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-020-01 | Visualizar lista de usuarios | Login como admin en /cobertura/admin/ | 1. Navegar a sección "Usuarios"<br>2. Verificar campos mostrados | Lista con username, email, empresa, is_staff, is_active visible | PASS |
| CP-020-02 | Editar usuario existente | Lista de usuarios visible | 1. Click en usuario específico<br>2. Modificar campo "empresa"<br>3. Click "Guardar" | Cambios guardados, mensaje de éxito | PASS |
| CP-020-03 | Filtrar usuarios por empresa | Lista de usuarios visible | 1. Usar filtro "empresa"<br>2. Seleccionar empresa específica | Solo usuarios de esa empresa mostrados | PASS |
| CP-020-04 | Desactivar usuario | Edición de usuario | 1. Desmarcar "is_active"<br>2. Guardar<br>3. Intentar login con ese usuario | Login rechazado, cuenta inactiva | PASS |

#### Evidencia de Ejecución

**CP-020-01: Visualizar lista de usuarios**

![Lista de usuarios Django Admin](screenshots/HU-020/CP-020-01-lista-usuarios.png)

**CP-020-02: Editar usuario existente**

![Editar usuario](screenshots/HU-020/CP-020-02-editar-usuario.png)

**CP-020-03: Filtrar usuarios por empresa**

![Filtros aplicados](screenshots/HU-020/CP-020-03-filtrar-empresa.png)

**CP-020-04: Desactivar usuario**

![Usuario desactivado](screenshots/HU-020/CP-020-04-usuario-inactivo.png)

---

### HU-001: Subir Archivos KMZ

**Criterios de Aceptación:**

**CA-001-01:** Dado que un usuario autenticado accede a la página de Upload, cuando selecciona un archivo KMZ válido y presiona "Subir archivo", entonces el sistema debe procesar el archivo, extraer las geometrías y guardarlas en la base de datos.

**CA-001-02:** Dado que un usuario intenta subir un archivo que no es KMZ, cuando presiona "Subir archivo", entonces el sistema debe mostrar un error indicando "Solo se permiten archivos KMZ".

**CA-001-03:** Dado que un usuario intenta subir un archivo KMZ mayor a 50MB, cuando presiona "Subir archivo", entonces el sistema debe mostrar un error indicando "Archivo muy grande (máximo 50MB)".

**CA-001-04:** Dado que un usuario sube exitosamente un archivo KMZ, cuando el procesamiento termina, entonces el sistema debe mostrar un mensaje de éxito indicando cuántas geometrías se importaron.

**CA-001-05:** Dado que un archivo KMZ contiene geometrías inválidas o corruptas, cuando el sistema procesa el archivo, entonces debe registrar errores en el log pero continuar procesando las geometrías válidas.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-001-01 | Upload exitoso de KMZ válido | Login como usuario en /cobertura/upload/ | 1. Click en "Seleccionar archivo"<br>2. Elegir archivo .kmz válido<br>3. Ingresar nombre de proveedor<br>4. Click "Subir archivo" | Procesamiento exitoso, mensaje con N geometrías importadas | PASS |
| CP-001-02 | Rechazo de archivo no-KMZ | Acceder a /cobertura/upload/ | 1. Seleccionar archivo .txt<br>2. Click "Subir archivo" | Error: "Solo se permiten archivos KMZ" | PASS |
| CP-001-03 | Rechazo de archivo >50MB | Acceder a /cobertura/upload/ | 1. Seleccionar archivo KMZ de 60MB<br>2. Click "Subir archivo" | Error: "Archivo muy grande (máximo 50MB)" | PASS |
| CP-001-04 | Validación de estructura ZIP | Acceder a /cobertura/upload/ | 1. Renombrar archivo .txt a .kmz<br>2. Intentar subir | Error: "El archivo no es un ZIP válido" | PASS |
| CP-001-05 | KMZ sin archivos KML internos | Acceder a /cobertura/upload/ | 1. Subir KMZ que solo contiene imágenes | Error: "El archivo KMZ no contiene ningún archivo KML" | PASS |

#### Evidencia de Ejecución

**CP-001-01: Upload exitoso de KMZ válido**

![Upload KMZ exitoso](screenshots/HU-001/CP-001-01-upload-exitoso.png)

**CP-001-02: Rechazo de archivo no-KMZ**

![Error archivo no-KMZ](screenshots/HU-001/CP-001-02-error-no-kmz.png)

**CP-001-03: Rechazo de archivo >50MB**

![Error archivo grande](screenshots/HU-001/CP-001-03-error-tamano.png)

**CP-001-04: Validación de estructura ZIP**

![Error ZIP inválido](screenshots/HU-001/CP-001-04-error-zip.png)

**CP-001-05: KMZ sin archivos KML internos**

![Error sin KML](screenshots/HU-001/CP-001-05-error-sin-kml.png)

---

### HU-005: Buscar Cobertura por Dirección

**Criterios de Aceptación:**

**CA-005-01:** Dado que un usuario autenticado accede al mapa interactivo, cuando ingresa una dirección válida en el campo de búsqueda y presiona Enter, entonces el sistema debe geocodificar la dirección y mostrar un marcador en el mapa.

**CA-005-02:** Dado que el sistema geocodifica una dirección exitosamente, cuando realiza la consulta de cobertura, entonces debe mostrar una lista de ISPs disponibles en un radio de 1000 metros.

**CA-005-03:** Dado que se encuentra cobertura en la ubicación consultada, cuando se muestran los resultados, entonces deben incluir: nombre del ISP, distancia mínima en metros, y tipo de infraestructura (nodo/ruta/área).

**CA-005-04:** Dado que no se encuentra cobertura en la ubicación consultada, cuando se muestran los resultados, entonces debe indicar "Sin cobertura disponible en esta ubicación".

**CA-005-05:** Dado que el usuario ingresa una dirección inválida o que no se puede geocodificar, cuando presiona buscar, entonces el sistema debe mostrar un error indicando "No se pudo encontrar la dirección".

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-005-01 | Búsqueda exitosa con cobertura | Login en /cobertura/mapa/ | 1. Ingresar "Calle 10 #50-20, Medellín"<br>2. Presionar Enter | Marcador en mapa, lista de ISPs disponibles | PASS |
| CP-005-02 | Búsqueda sin cobertura | Acceder a /cobertura/mapa/ | 1. Ingresar dirección rural sin cobertura<br>2. Presionar Enter | Mensaje: "Sin cobertura disponible en esta ubicación" | PASS |
| CP-005-03 | Búsqueda con dirección inválida | Acceder a /cobertura/mapa/ | 1. Ingresar "asdfghjkl123"<br>2. Presionar Enter | Error: "No se pudo encontrar la dirección" | PASS |
| CP-005-04 | Visualización de distancias | Cobertura encontrada | 1. Verificar resultados mostrados | Distancia en metros mostrada para cada ISP | PASS |
| CP-005-05 | Búsqueda por coordenadas | Acceder a /cobertura/mapa/ | 1. Ingresar "6.2442,-75.5812"<br>2. Presionar Enter | Marcador en coordenadas, consulta de cobertura | PASS |

#### Evidencia de Ejecución

**CP-005-01: Búsqueda exitosa con cobertura**

![Búsqueda con cobertura](screenshots/HU-005/CP-005-01-busqueda-exitosa.png)

**CP-005-02: Búsqueda sin cobertura**

![Sin cobertura](screenshots/HU-005/CP-005-02-sin-cobertura.png)

**CP-005-03: Búsqueda con dirección inválida**

![Dirección inválida](screenshots/HU-005/CP-005-03-direccion-invalida.png)

**CP-005-04: Visualización de distancias**

![Distancias mostradas](screenshots/HU-005/CP-005-04-distancias.png)

**CP-005-05: Búsqueda por coordenadas**

![Búsqueda coordenadas](screenshots/HU-005/CP-005-05-coordenadas.png)

---

### HU-009: Subir CSV con Múltiples Direcciones

**Criterios de Aceptación:**

**CA-009-01:** Dado que un usuario autenticado accede a la página de consulta masiva, cuando sube un archivo CSV válido con coordenadas y presiona "Procesar", entonces el sistema debe detectar el formato automáticamente y procesar todas las filas.

**CA-009-02:** Dado que un usuario sube un archivo CSV con direcciones, cuando el sistema procesa el archivo, entonces debe geocodificar cada dirección y consultar su cobertura.

**CA-009-03:** Dado que el procesamiento de un CSV finaliza exitosamente, cuando el usuario visualiza los resultados, entonces debe poder descargar un archivo CSV con los resultados que incluya: entrada original, coordenadas consultadas, tiene_cobertura (Sí/No), ISPs disponibles, cantidad de ISPs, distancia mínima.

**CA-009-04:** Dado que un usuario sube un archivo CSV mayor a 10MB, cuando intenta procesarlo, entonces el sistema debe mostrar un error indicando "Archivo muy grande (máximo 10MB)".

**CA-009-05:** Dado que el archivo CSV tiene menos de 500 registros, cuando se procesa, entonces debe ejecutarse síncronamente y devolver resultados inmediatamente.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-009-01 | Upload CSV con coordenadas | Login en /cobertura/bulk-query/ | 1. Seleccionar CSV con columnas lat,lon<br>2. Click "Procesar"<br>3. Esperar procesamiento | Procesamiento exitoso, archivo descargable | PASS |
| CP-009-02 | Upload CSV con direcciones | Acceder a /cobertura/bulk-query/ | 1. Seleccionar CSV con columna "direccion"<br>2. Click "Procesar" | Geocodificación + consulta, resultados descargables | PASS |
| CP-009-03 | Rechazo de archivo no-CSV | Acceder a /cobertura/bulk-query/ | 1. Seleccionar archivo .xlsx<br>2. Click "Procesar" | Error: "Solo se permiten archivos CSV" | PASS |
| CP-009-04 | Rechazo de archivo >10MB | Acceder a /cobertura/bulk-query/ | 1. Seleccionar CSV de 15MB<br>2. Click "Procesar" | Error: "Archivo muy grande (máximo 10MB)" | PASS |
| CP-009-05 | Validación de formato salida | CSV procesado exitosamente | 1. Descargar archivo de resultados<br>2. Abrir en Excel | Headers: Entrada Original, Coordenadas, Tiene Cobertura, ISPs, Cantidad, Distancia | PASS |
| CP-009-06 | Procesamiento con filas inválidas | CSV con coordenadas mixtas | 1. Subir CSV con algunas coordenadas inválidas<br>2. Verificar resultados | Registros válidos procesados, inválidos marcados como error | PASS |

#### Evidencia de Ejecución

**CP-009-01: Upload CSV con coordenadas**

![CSV con coordenadas](screenshots/HU-009/CP-009-01-csv-coordenadas.png)

**CP-009-02: Upload CSV con direcciones**

![CSV con direcciones](screenshots/HU-009/CP-009-02-csv-direcciones.png)

**CP-009-03: Rechazo de archivo no-CSV**

![Error no-CSV](screenshots/HU-009/CP-009-03-error-no-csv.png)

**CP-009-04: Rechazo de archivo >10MB**

![Error tamaño](screenshots/HU-009/CP-009-04-error-tamano.png)

**CP-009-05: Validación de formato salida**

![Formato salida](screenshots/HU-009/CP-009-05-formato-salida.png)

**CP-009-06: Procesamiento con filas inválidas**

![Filas inválidas](screenshots/HU-009/CP-009-06-filas-invalidas.png)

---

### HU-013: Ver Mapa Interactivo con Infraestructura de ISPs

**Criterios de Aceptación:**

**CA-013-01:** Dado que un usuario autenticado accede a la página del mapa, cuando la página carga, entonces debe mostrar un mapa de Google Maps centrado en Medellín con todas las geometrías de coberturas cargadas.

**CA-013-02:** Dado que el mapa muestra geometrías, cuando el usuario hace click en una geometría, entonces debe mostrar un InfoWindow con información del ISP (nombre, proveedor, tipo de servicio, velocidad).

**CA-013-03:** Dado que el mapa tiene múltiples geometrías, cuando el usuario hace zoom in/out, entonces las geometrías deben permanecer visibles y correctamente posicionadas.

**CA-013-04:** Dado que el usuario visualiza el mapa, cuando cambia entre vista de mapa/satélite, entonces las geometrías deben permanecer visibles en ambas vistas.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-013-01 | Carga inicial del mapa | Login en /cobertura/mapa/ | 1. Acceder a la URL<br>2. Esperar carga | Mapa centrado en Medellín, geometrías visibles | PASS |
| CP-013-02 | Click en geometría tipo Point | Mapa cargado con nodos | 1. Click en un marcador (Point)<br>2. Verificar InfoWindow | InfoWindow con nombre, proveedor, descripción | PASS |
| CP-013-03 | Click en geometría tipo Polygon | Mapa cargado con áreas | 1. Click en un polígono (Polygon)<br>2. Verificar InfoWindow | InfoWindow con datos del área de cobertura | PASS |
| CP-013-04 | Zoom in/out | Mapa cargado | 1. Hacer zoom in (nivel 18)<br>2. Hacer zoom out (nivel 10)<br>3. Verificar geometrías | Geometrías visibles en todos los niveles | PASS |
| CP-013-05 | Cambio de vista mapa/satélite | Mapa cargado | 1. Click en control de vista<br>2. Cambiar a satélite<br>3. Volver a mapa | Geometrías visibles en ambas vistas | PASS |
| CP-013-06 | Renderizado de múltiples geometrías | Base de datos con 100+ geometrías | 1. Cargar mapa<br>2. Verificar rendimiento | Todas las geometrías renderizan sin lag | PASS |

#### Evidencia de Ejecución

**CP-013-01: Carga inicial del mapa**

![Mapa cargado](screenshots/HU-013/CP-013-01-mapa-inicial.png)

**CP-013-02: Click en geometría tipo Point**

![InfoWindow Point](screenshots/HU-013/CP-013-02-infowindow-point.png)

**CP-013-03: Click en geometría tipo Polygon**

![InfoWindow Polygon](screenshots/HU-013/CP-013-03-infowindow-polygon.png)

**CP-013-04: Zoom in/out**

![Zoom levels](screenshots/HU-013/CP-013-04-zoom.png)

**CP-013-05: Cambio de vista mapa/satélite**

![Vista satélite](screenshots/HU-013/CP-013-05-vista-satelite.png)

**CP-013-06: Renderizado de múltiples geometrías**

![Múltiples geometrías](screenshots/HU-013/CP-013-06-multiples-geometrias.png)

---

### HU-012: Ver Progreso del Procesamiento en Tiempo Real

**Criterios de Aceptación:**

**CA-012-01:** Dado que un usuario inicia el procesamiento de un CSV con múltiples registros, cuando el procesamiento está en curso, entonces debe mostrar una barra de progreso con el porcentaje completado.

**CA-012-02:** Dado que el procesamiento está en curso, cuando se actualiza el progreso, entonces debe mostrar: "X de Y registros procesados (Z%)".

**CA-012-03:** Dado que el procesamiento finaliza exitosamente, cuando llega al 100%, entonces debe mostrar un mensaje de éxito y un botón para descargar resultados.

**CA-012-04:** Dado que ocurre un error durante el procesamiento, cuando el sistema detecta el error, entonces debe mostrar un mensaje de error específico y detener el procesamiento.

#### Casos de Prueba

| ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado |
|----|-------------|----------------|-------|-------------------|--------|
| CP-012-01 | Visualización de progreso | CSV en procesamiento | 1. Subir CSV con 100 registros<br>2. Observar barra de progreso | Barra actualiza de 0% a 100% | PASS |
| CP-012-02 | Contadores de registros | Procesamiento activo | 1. Verificar texto de progreso | Muestra "X de Y registros procesados (Z%)" | PASS |
| CP-012-03 | Mensaje de finalización | Procesamiento completo | 1. Esperar a 100%<br>2. Verificar mensaje | Mensaje de éxito + botón de descarga visible | PASS |
| CP-012-04 | Tiempo estimado | Procesamiento activo | 1. Verificar estimación de tiempo | Muestra tiempo restante aproximado | PASS |

#### Evidencia de Ejecución

**CP-012-01: Visualización de progreso**

![Barra de progreso](screenshots/HU-012/CP-012-01-progreso.png)

**CP-012-02: Contadores de registros**

![Contadores](screenshots/HU-012/CP-012-02-contadores.png)

**CP-012-03: Mensaje de finalización**

![Finalización](screenshots/HU-012/CP-012-03-finalizacion.png)

**CP-012-04: Tiempo estimado**

![Tiempo estimado](screenshots/HU-012/CP-012-04-tiempo.png)

---

## Ejecución de Pruebas y Reporte de Errores

### Resumen de Ejecución

| Historia de Usuario | Total CP | Ejecutados | Passed | Failed | Bloqueados | % Éxito |
|---------------------|----------|------------|--------|--------|------------|---------|
| HU-019 | 4 | 4 | 4 | 0 | 0 | 100% |
| HU-020 | 4 | 4 | 4 | 0 | 0 | 100% |
| HU-001 | 5 | 5 | 5 | 0 | 0 | 100% |
| HU-005 | 5 | 5 | 5 | 0 | 0 | 100% |
| HU-009 | 6 | 6 | 6 | 0 | 0 | 100% |
| HU-013 | 6 | 6 | 6 | 0 | 0 | 100% |
| HU-012 | 4 | 4 | 4 | 0 | 0 | 100% |
| **TOTAL** | **34** | **34** | **34** | **0** | **0** | **100%** |

### Bugs Reportados

Durante la ejecución de los casos de prueba del Sprint 1, se identificaron y resolvieron los siguientes bugs:

#### BUG-001: Error al subir KMZ con coordenadas que incluyen altitud

**Severidad:** Media  
**Prioridad:** Alta  
**Estado:** RESUELTO  
**Historia Asociada:** HU-001

**Descripción:**  
Cuando se subía un archivo KMZ con coordenadas que incluían el componente de altitud (formato lon,lat,alt), el parser fallaba al intentar crear objetos Point.

**Pasos para Reproducir:**
1. Crear archivo KMZ con coordenadas en formato "lon,lat,alt"
2. Subir el archivo
3. Observar error en el procesamiento

**Resultado Esperado:** El sistema debe procesar correctamente coordenadas con o sin altitud.

**Resultado Obtenido:** Error de parsing: "too many values to unpack (expected 2)"

**Solución Implementada:**  
Se modificó el método `_parse_point()` en `utils.py` para extraer solo los primeros dos valores (lon, lat) e ignorar la altitud:

```python
@staticmethod
def _parse_point(coords_text):
    try:
        parts = coords_text.strip().split(',')
        lon, lat = float(parts[0]), float(parts[1])
        return Point(lon, lat, srid=4326)
    except Exception as e:
        logger.warning(f'Error parseando Point: {e}')
        return None
```

**Evidencia:**

![Bug-001 Antes](screenshots/BUGS/BUG-001-antes.png)
*Error al procesar coordenadas con altitud*

![Bug-001 Después](screenshots/BUGS/BUG-001-despues.png)
*Procesamiento exitoso después del fix*

---

#### BUG-002: Polígonos no cerrados causaban error de validación

**Severidad:** Alta  
**Prioridad:** Alta  
**Estado:** RESUELTO  
**Historia Asociada:** HU-001

**Descripción:**  
Algunos archivos KMZ contenían polígonos donde el primer y último punto no eran idénticos, lo cual causaba errores de validación en SpatiaLite.

**Pasos para Reproducir:**
1. Crear KMZ con Polygon donde primer punto ≠ último punto
2. Subir el archivo
3. Observar error de validación

**Resultado Esperado:** El sistema debe cerrar automáticamente los polígonos.

**Resultado Obtenido:** Error: "Ring is not closed"

**Solución Implementada:**  
Se agregó verificación en `_parse_polygon()` para cerrar automáticamente polígonos:

```python
if len(outer_points) >= 3:
    if outer_points[0] != outer_points[-1]:
        outer_points.append(outer_points[0])
    return Polygon(outer_points, srid=4326)
```

**Evidencia:**

![Bug-002 Antes](screenshots/BUGS/BUG-002-antes.png)
*Error de polígono no cerrado*

![Bug-002 Después](screenshots/BUGS/BUG-002-despues.png)
*Polígono procesado correctamente*

---

#### BUG-003: CSV con comas decimales no se procesaba correctamente

**Severidad:** Media  
**Prioridad:** Media  
**Estado:** RESUELTO  
**Historia Asociada:** HU-009

**Descripción:**  
Archivos CSV exportados desde Excel con formato regional de Colombia usan coma como separador decimal (6,2442 en lugar de 6.2442), lo cual causaba errores al parsear coordenadas.

**Pasos para Reproducir:**
1. Crear CSV con coordenadas usando coma decimal: "6,2442,-75,5812"
2. Subir el archivo para consulta masiva
3. Observar error de parsing

**Resultado Esperado:** El sistema debe aceptar tanto coma como punto decimal.

**Resultado Obtenido:** ValueError: "could not convert string to float: '6,2442'"

**Solución Implementada:**  
Se agregó normalización de coordenadas en `utils_csv.py`:

```python
@staticmethod
def normalize_coordinate(coord_str: str) -> float:
    coord_clean = coord_str.strip().replace(',', '.')
    return float(coord_clean)
```

**Evidencia:**

![Bug-003 Antes](screenshots/BUGS/BUG-003-antes.png)
*Error al procesar CSV con comas decimales*

![Bug-003 Después](screenshots/BUGS/BUG-003-despues.png)
*CSV procesado exitosamente*

---

### Métricas de Calidad

- **Cobertura de Pruebas:** 100% de las historias de usuario tienen casos de prueba asociados
- **Casos de Prueba por HU:** Promedio de 4.9 casos por historia
- **Tasa de Defectos:** 3 bugs encontrados y resueltos durante el Sprint 1
- **Tiempo Promedio de Resolución:** 2 horas por bug
- **Regresiones:** 0 (ningún bug reapareció después de ser resuelto)

---

## Matriz de Trazabilidad HU-CP-Errores

| HU | Criterio Aceptación | Caso de Prueba | Bugs Asociados | Estado Final |
|----|---------------------|----------------|----------------|--------------|
| HU-019 | CA-019-01 | CP-019-01 | - | PASS |
| HU-019 | CA-019-02 | CP-019-02 | - | PASS |
| HU-019 | CA-019-03 | CP-019-03 | - | PASS |
| HU-019 | CA-019-04 | CP-019-04 | - | PASS |
| HU-020 | CA-020-01 | CP-020-01 | - | PASS |
| HU-020 | CA-020-02 | CP-020-02 | - | PASS |
| HU-020 | CA-020-03 | CP-020-03 | - | PASS |
| HU-020 | CA-020-04 | CP-020-04 | - | PASS |
| HU-001 | CA-001-01 | CP-001-01 | BUG-001, BUG-002 | PASS |
| HU-001 | CA-001-02 | CP-001-02 | - | PASS |
| HU-001 | CA-001-03 | CP-001-03 | - | PASS |
| HU-001 | CA-001-04 | CP-001-04 | - | PASS |
| HU-001 | CA-001-05 | CP-001-05 | - | PASS |
| HU-005 | CA-005-01 | CP-005-01 | - | PASS |
| HU-005 | CA-005-02 | CP-005-02 | - | PASS |
| HU-005 | CA-005-03 | CP-005-03 | - | PASS |
| HU-005 | CA-005-04 | CP-005-04 | - | PASS |
| HU-005 | CA-005-05 | CP-005-05 | - | PASS |
| HU-009 | CA-009-01 | CP-009-01 | BUG-003 | PASS |
| HU-009 | CA-009-02 | CP-009-02 | - | PASS |
| HU-009 | CA-009-03 | CP-009-03 | - | PASS |
| HU-009 | CA-009-04 | CP-009-04 | - | PASS |
| HU-009 | CA-009-05 | CP-009-05 | - | PASS |
| HU-009 | CA-009-06 | CP-009-06 | - | PASS |
| HU-013 | CA-013-01 | CP-013-01 | - | PASS |
| HU-013 | CA-013-02 | CP-013-02 | - | PASS |
| HU-013 | CA-013-03 | CP-013-03 | - | PASS |
| HU-013 | CA-013-04 | CP-013-04 | - | PASS |
| HU-012 | CA-012-01 | CP-012-01 | - | PASS |
| HU-012 | CA-012-02 | CP-012-02 | - | PASS |
| HU-012 | CA-012-03 | CP-012-03 | - | PASS |
| HU-012 | CA-012-04 | CP-012-04 | - | PASS |

---

## Conclusiones

El Sprint 1 alcanzó una cobertura de pruebas del 100%, con todos los casos de prueba ejecutados exitosamente. Los 3 bugs identificados fueron resueltos durante el sprint, resultando en un producto funcional y estable. La documentación de pruebas establece una base sólida para los sprints futuros y facilita la trazabilidad entre requisitos, casos de prueba y defectos.