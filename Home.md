Welcome to the Citas wiki!

Se crea una aplicación por la cual nos facilite la generación de citas medicas según el padecimiento o problema que presente la persona o el paciente y ya se le asignara un doctor según las especificaciones.

Diagrama de Flujo:

Sistema de Administración de Citas Médicas:

Inicio
 |
 v
[Ingresar usuario y contraseña]
 |
 v
[¿Es administrador?] -- No --> [Acceso denegado] --> Fin
 |
 Sí
 v
[Menú Principal]
 |
 |-- (1) Agregar Doctor --> [Ingresar Nombre, Especialidad] --> [Guardar en archivo] --> [Mostrar ID generado] --> [Volver al Menú]
 |
 |-- (2) Agregar Paciente --> [Ingresar Nombre] --> [Guardar en archivo] --> [Mostrar ID generado] --> [Volver al Menú]
 |
 |-- (3) Agendar Cita --> [Seleccionar Doctor y Paciente] --> [Ingresar Fecha y Motivo] --> [Guardar en archivo] --> [Mostrar ID generado] --> [Volver al Menú]
 |
 |-- (4) Mostrar Citas --> [Leer archivo] --> [Mostrar lista de citas] --> [Volver al Menú]
 |
 |-- (5) Salir --> Fin
