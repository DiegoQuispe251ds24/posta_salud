# Pruebas de autenticación y roles (Guía 05)

Fecha: 30/11/2026 · Responsable: DIEGO QUISPE MENDEZ

| Caso | Acción / Escenario | Resultado | Observación |
|------|--------------------|-----------|-------------|
| CP01 | Ingresar como admin con los datos correctos | OK | Muestra rol Administrador y botón Salir |
| CP02 | Contraseña equivocada | OK | Muestra error único y conserva el correo |
| CP03 | Correo que no existe | OK | Muestra el mismo error del CP02 |
| CP04 | Enviar el formulario vacío | OK | Muestra dos mensajes de campo obligatorio |
| CP05 | Seis intentos fallidos seguidos | OK | Responde 429 Too Many Requests |
| CP06 | Sin sesión, abrir /pacientes | OK | Redirige a /login y luego regresa a /pacientes |
| CP07 | Con sesión, abrir /login | OK | Redirige al inicio |
| CP08 | Pulsar Salir y luego abrir /pacientes | OK | Pide iniciar sesión nuevamente |
| CP09 | Recepción: registrar un paciente | OK | Registra correctamente con aviso verde |
| CP10 | Recepción: abrir /personal-medico y /usuarios | OK | Responde 403 Acceso denegado en ambas |
| CP11 | Recepción: ficha de paciente | OK | Muestra Editar pero oculta botón Eliminar |
| CP12 | Médico: abrir /pacientes y una ficha | OK | Modo lectura sin Registrar, Editar ni Eliminar |
| CP13 | Médico: escribir /pacientes/create | OK | Bloqueado con error 403 |
| CP14 | Admin: eliminar un paciente sin citas | OK | Elimina el registro con aviso |
| CP15 | Admin: crear usuario con clave de 3 caracteres | OK | Valida mínimo 8 caracteres |
| CP16 | Admin: crear usuario y entrar con él | OK | Inicia sesión y ve solo opciones de su rol |
| CP17 | Admin: editar un usuario sin escribir clave | OK | Conserva la contraseña anterior |
| CP18 | Admin: cambiar su propio rol o eliminarse | OK | Bloquea cambio de rol y oculta botón Eliminar |
| CP19 | route:list -v --path=pacientes | OK | Muestra RolMiddleware según matriz de permisos |