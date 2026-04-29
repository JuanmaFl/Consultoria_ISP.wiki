<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Casos de Prueba (CP) – Sprint 2</h1>
<blockquote>
<p>Plataforma de Análisis de Cobertura de Fibra Óptica</p>
</blockquote>
<hr>
<h2>HU-002: Validar formato KMZ</h2>
<p><strong>Criterios de Aceptación:</strong></p>
<ul>
<li>Verifica que sea ZIP válido</li>
<li>Verifica que contenga archivo <code>.kml</code></li>
<li>Rechaza archivos inválidos</li>
<li>Muestra mensaje de error específico</li>
</ul>
<h3>Casos de Prueba</h3>

ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado
-- | -- | -- | -- | -- | --
CP-002-01 | Validación exitosa de KMZ válido | Usuario autenticado como admin. Servidor activo. | 1. Acceder al módulo de carga. 2. Seleccionar un archivo .kmz válido (ZIP con .kml interno). 3. Hacer clic en "Cargar archivo". | Sistema acepta el archivo. Muestra mensaje de éxito. Archivo aparece en la lista. | ✅ PASS
CP-002-02 | Rechazo de ZIP sin .kml interno | Usuario autenticado como admin. | 1. Seleccionar un .zip sin .kml. 2. Intentar cargar. | Error: "El archivo no contiene un .kml válido". No se almacena ningún registro. | ✅ PASS
CP-002-03 | Rechazo de archivo con extensión incorrecta | Usuario autenticado como admin. | 1. Seleccionar archivo .pdf o .jpg. 2. Intentar cargar. | Error: "Formato de archivo no permitido. Solo se aceptan archivos .kmz". Carga bloqueada. | ✅ PASS
CP-002-04 | Rechazo de archivo KMZ corrupto | Usuario autenticado como admin. | 1. Seleccionar un .kmz con estructura ZIP dañada. 2. Intentar cargar. | Error: "El archivo está corrupto o no es un ZIP válido". | ✅ PASS


<h3>Evidencia de Ejecución</h3>
<p><strong>CP-011-01 – Descarga exitosa</strong>
<img src="https://claude.ai/chat/INSERTAR_SCREENSHOT" alt="CP-011-01"></p>
<p><strong>CP-011-02 – Nombre con fecha</strong>
<img src="https://claude.ai/chat/INSERTAR_SCREENSHOT" alt="CP-011-02"></p>
<p><strong>CP-011-03 – Sin resultados</strong>
<img src="https://claude.ai/chat/INSERTAR_SCREENSHOT" alt="CP-011-03"></p>
<p><strong>CP-011-04 – Estructura interna del CSV</strong>
<img src="https://claude.ai/chat/INSERTAR_SCREENSHOT" alt="CP-011-04"></p></body></html><!--EndFragment-->
</body>
</html>