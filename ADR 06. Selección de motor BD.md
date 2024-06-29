# Status

Aprobado.

# Contexto

Con la topología básica definida para la base de datos, se requiere determinar su framework. Partiendo del conocimiento del equipo de desarrollo, se identificaron los motores Oracle, MySQL y Microsoft SQL Server. La primera es la opción preferida para grandes corporaciones, la segunda es la más sencilla y la tercera resulta más compatible con proyectos Microsoft.

# Decisión

Se decide usar el motor SQL Server. La compatibilidad con el framework backend y su dominio por parte del equipo de desarrollo la prefieren sobre otras alternativas. Este motor posee facilidad para su uso gracias a una interfaz intuitiva. Como las transacciones distribuidas entre esquemas serán coordinadas por el backend, se requiere una funcionalidad amplia y compleja de operaciones entre esquemas.

# Consecuencias

El desempeño y la escalabilidad de este motor es menor al ofrecido por el motor Oracle. Su costo afectaría la competitividad del producto final.

# Cumplimiento

Se crearán los esquemas de Base de Datos con el motor indicado.

# Notas

Autor: Oscar Rojas

Fecha de aprobación: 22 de jun. de 24.
