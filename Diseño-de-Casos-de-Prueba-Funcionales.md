<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diseño de Casos de Pruebas Funcionales - Sprint 1</h1>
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
<p>El Sprint 1 alcanzó una cobertura de pruebas del 100%, con todos los casos de prueba ejecutados exitosamente. Los 2 bugs identificados fueron resueltos durante el sprint, resultando en un producto funcional y estable. La documentación de pruebas establece una base sólida para los sprints futuros y facilita la trazabilidad entre requisitos, casos de prueba y defectos.</p></body></html><!--EndFragment-->
</body>
</html>