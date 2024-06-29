# Status

Aprobado.

# Contexto

Con la topología básica definida para el backend, se requiere determinar su framework. Partiendo del conocimiento del equipo de desarrollo, se identificaron los frameworks .NET Framework, .NET Core y Spring boot. La primera resalta por su dominio por parte de los desarrolladores, la segunda por su uso en diferentes plataformas y la tercera por su popularidad.

# Decisión

Se decide usar la librería .NET Core. Se considera el desarrollo backend como pilar fundamental del desarrollo del aplicativo y resulta fundamental mantener la curva de aprendizaje en niveles mínimos. Si bien .NET Framework ha sido usado ampliamente por el equipo de desarrollo, .NET Core también registra implementaciones en proyectos pasados. Este framework es maduro y recibe actualizaciones periódicamente, en contraste con .NET Framework que cada vez se vuelve más obsoleto.

# Consecuencias

El soporte de .NET Core no es tan amplio como en otros frameworks como Spring boot. En caso de migrar a topología distribuida (Microservicios), otros frameworks resultan más robustos.

# Cumplimiento

Se creará el proyecto inicial siguiendo el framework indicado.

# Notas

Autor: Oscar Rojas

Fecha de aprobación: 22 de jun. de 24.
