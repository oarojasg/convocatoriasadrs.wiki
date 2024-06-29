# Status

Aprobado.

# Contexto

El frontend del proyecto requiere una organización por carpetas para facilitar su mantenibilidad, escalabilidad y entendimiento. Las mejores prácticas sugieren agrupamiento por tipos de archivo, donde cada archivo se encuentra en una carpeta junto con otros archivos del mismo tipo; o por funcionalidades, a través de la composición de archivos de varios tipos agrupados por su función en la página.

# Decisión

Se decide estructurar el proyecto frontend por funcionalidades. La carpeta fuente (/src) tendrá una subcarpeta /portales y dentro de cada portal una carpeta /funcionalidades donde se ubicarán los componentes agrupados por su rol dentro del aplicativo. La carpeta del portal incluirá una subcarpeta /paginas para cada una de las vistas y otra llamada /api para la comunicación con el backend, mientras /src incluirá las carpetas /activos para elementos fijos y gráficos y /configs para las configuraciones. La escalabilidad del aplicativo se verá beneficiada por este agrupamiento, compensando la topología monolítica. Igualmente se garantiza la modularidad.

# Consecuencias

El agrupamiento por funcionalidad está muy atado a la lógica de negocio. Un cambio en dicha lógica requiere modificar también el proyecto frontend, comprometiendo acople, desplegabilidad y evolución.

# Cumplimiento

Se crearán las carpetas del proyecto como se indicó anteriormente, previo al inicio del desarrollo.

# Notas

Autor: Oscar Rojas

Fecha de aprobación: 22 de jun. de 24.
