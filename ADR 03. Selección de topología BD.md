# Status

Aprobado.

# Contexto

El planteamiento del MVP, el caso de estudio y el análisis quantum derivan en el diseño de la topología inicial para el aplicativo. El primer insumo implica un desarrollo simple con el fin de mostrar el prototipo lo más pronto posible, ejecutar de experimento de hipótesis y medir resultados. Previamente, las ADR 01y ADR 02 priorizaron una topología monolítica.

Por su parte, los otros dos insumos promueven una topología distribuida con particionamiento físico de base de datos para cada servicio.

# Decisión

Se decide una topología monolítica particionada lógicamente, con cuatro esquemas (Inscripción, Evaluación, Subsanación y Convocatoria).

La topología monolítica adoptada en las ADR 01 y ADR 02 impide el particionamiento físico. Sin embargo, el particionamiento lógico permite compensar la baja tolerancia a fallos y la pobre desplegabilidad del monolito modular.

# Consecuencias

La consistencia de los datos dependerá de la comunicación entre los servicios. La complejidad aumenta con la granularidad, así como el desempeño a la hora de realizar transacciones distribuidas.

# Cumplimiento

Se creará el proyecto inicial siguiendo la topología indicada, es decir, se crearán los esquemas indicados y se coordinarán las operaciones entre esquemas dentro del backend.

# Notas

Autor: Oscar Rojas

Fecha de aprobación: 20 de jun. de 24.
