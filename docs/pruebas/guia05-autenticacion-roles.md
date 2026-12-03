# Pruebas de autenticación y roles (Guía 05)

Fecha: 03/12/2026 · Responsable: José Rodrigo Qquecaño Covarrubias

| Caso | Resultado | Observación |
|------|-----------|-------------|
| CP01 | OK        | Ingreso como admin muestra «Administrador» y botón Salir |
| CP02 | OK        | Contraseña equivocada muestra error y conserva el correo |
| CP03 | OK        | Correo inexistente muestra el mismo mensaje genérico |
| CP04 | OK        | Formulario vacío muestra dos mensajes obligatorios |
| CP05 | OK        | Sexto intento fallido devuelve 429 Too Many Requests |
| CP06 | OK        | Sin sesión redirige a /login y al ingresar vuelve a /pacientes |
| CP07 | OK        | Con sesión activa, /login redirige a inicio |
| CP08 | OK        | Tras pulsar Salir, /pacientes pide iniciar sesión |
| CP09 | OK        | Recepción registra paciente correctamente con aviso verde |
| CP10 | OK        | Recepción recibe 403 en /personal-medico y /usuarios |
| CP11 | OK        | Recepción no ve botón Eliminar en ficha de paciente |
| CP12 | OK        | Médico consulta pacientes sin botones Registrar, Editar ni Eliminar |
| CP13 | OK        | Médico recibe 403 al escribir /pacientes/create |
| CP14 | OK        | Admin elimina paciente sin citas con aviso verde |
| CP15 | OK        | Contraseña de 3 caracteres muestra «al menos 8 caracteres» |
| CP16 | OK        | Usuario nuevo inicia sesión y ve solo opciones de su rol |
| CP17 | OK        | Edición sin contraseña conserva la clave anterior |
| CP18 | OK        | Admin no puede cambiar su propio rol ni eliminar su cuenta |
| CP19 | OK        | route:list -v muestra RolMiddleware según matriz |