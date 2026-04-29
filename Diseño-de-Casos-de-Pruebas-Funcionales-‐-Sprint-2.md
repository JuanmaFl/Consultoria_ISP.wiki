<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">HU-002: Validar formato KMZ</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Criterios de Aceptación:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Verifica que sea ZIP válido</li>
<li class="whitespace-normal break-words pl-2">Verifica que contenga archivo <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">.kml</code></li>
<li class="whitespace-normal break-words pl-2">Rechaza archivos inválidos</li>
<li class="whitespace-normal break-words pl-2">Muestra mensaje de error específico</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Casos de Prueba</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
ID | Descripción | Precondiciones | Pasos | Resultado Esperado | Estado
-- | -- | -- | -- | -- | --
CP-002-01 | Validación exitosa de KMZ válido | Usuario autenticado como admin. Servidor activo. | 1. Acceder al módulo de carga. 2. Seleccionar un archivo .kmz válido (ZIP con .kml interno). 3. Hacer clic en "Cargar archivo". | Sistema acepta el archivo. Muestra mensaje de éxito. Archivo aparece en la lista. | ✅ PASS
CP-002-02 | Rechazo de ZIP sin .kml interno | Usuario autenticado como admin. | 1. Seleccionar un .zip sin .kml. 2. Intentar cargar. | Error: "El archivo no contiene un .kml válido". No se almacena ningún registro. | ✅ PASS
CP-002-03 | Rechazo de archivo con extensión incorrecta | Usuario autenticado como admin. | 1. Seleccionar archivo .pdf o .jpg. 2. Intentar cargar. | Error: "Formato de archivo no permitido. Solo se aceptan archivos .kmz". Carga bloqueada. | ✅ PASS
CP-002-04 | Rechazo de archivo KMZ corrupto | Usuario autenticado como admin. | 1. Seleccionar un .kmz con estructura ZIP dañada. 2. Intentar cargar. | Error: "El archivo está corrupto o no es un ZIP válido". | ✅ PASS

</div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Evidencia de Ejecución</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>CP-011-01 – Descarga exitosa</strong>
<button class="bg-bg-300 border-border-300 font-ui text-text-300 inline-block grid h-32 w-40 items-center justify-items-center rounded-xl border p-4">Mostrar imagen</button></p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>CP-011-02 – Nombre con fecha</strong>
<button class="bg-bg-300 border-border-300 font-ui text-text-300 inline-block grid h-32 w-40 items-center justify-items-center rounded-xl border p-4">Mostrar imagen</button></p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>CP-011-03 – Sin resultados</strong>
<button class="bg-bg-300 border-border-300 font-ui text-text-300 inline-block grid h-32 w-40 items-center justify-items-center rounded-xl border p-4">Mostrar imagen</button></p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>CP-011-04 – Estructura interna del CSV</strong>
<button class="bg-bg-300 border-border-300 font-ui text-text-300 inline-block grid h-32 w-40 items-center justify-items-center rounded-xl border p-4">Mostrar imagen</button></p><!--EndFragment-->
</body>
</html>