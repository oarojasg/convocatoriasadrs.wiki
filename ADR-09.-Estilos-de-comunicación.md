# Status

Aprobado.

# Contexto

Los portales del frontend se deben comunicar de alguna forma con el backend, que a su vez se debe comunicar de alguna forma con la Base de Datos. La comunicación puede ser síncrona, facilitando la testabilidad, o asíncrona para mayor escalabilidad.

# Decisión

Se decide un estilo de comunicación síncrono para la comunicación Portal Funcionario – Backend y Backend – Base de Datos, asíncrono para el canal Portal Aspirante – Backend.

Se prioriza la mantenibilidad del aplicativo y la consistencia de las transacciones, por lo tanto, el estilo de comunicación síncrono se considera apropiado para la comunicación entre los principales componentes excepto para el Portal Aspirante.

Debido al resultado del análisis quantum del Portal Aspirante, se busca escalabilidad para responder a aumento en el flujo de usuarios. Consecuentemente, la opción preferida para este caso es el canal asíncrono.

# Consecuencias

La transaccionabilidad será un aspecto a tener en cuenta en el Portal Aspirantes. La comunicación asíncrona dificulta la consistencia en las operaciones y el monitoreo de fallas se hace más complejo. Por su parte, La comunicación síncrona entre los demás componentes compromete el desempeño del sistema.

# Cumplimiento

Se creará el proyecto inicial siguiendo los estilos de comunicación indicados entre los componentes principales.

# Notas

Autor: Oscar Rojas

Fecha de aprobación: 29 de jun. de 24.
