# ADR 01 – Selección de topología backend.

# Status

Aprobado.

# Contexto

El planteamiento del MVP, el caso de estudio y el análisis quantum derivan en el diseño de la topología inicial para el aplicativo. El primer insumo implica un desarrollo simple con el fin de mostrar el prototipo lo más pronto posible, ejecutar de experimento de hipótesis y medir resultados. Por su parte, de los otros dos insumos identificaron 3 quantums, lo cual significa inclinación hacia una topología distribuida y particionada por dominios.

# Decisión

Se decide una topología de monolito modular. Se prioriza la simplicidad para evitar gasto innecesario de tiempo y dinero en la construcción del prototipo. Adicionalmente, el diseño modular permite particionar los componentes por dominio, disminuyendo el acople y aumentando la cohesión. En caso de modificar posteriormente la topología hacia un modelo distribuido como microservicios, el diseño modular facilita la transición al no tener que rediseñar los componentes.

# Consecuencias

La elasticidad, la tolerancia a fallos y la desplegabilidad se verán afectadas. La topología monolítica impide el aumento de la capacidad ante la concurrencia de usuarios. Por su parte, una falla en el sistema no se recupera rápidamente y se requiere desplegar el proyecto completo por más pequeña que sea la modificación en el código.

# Cumplimiento

Se creará el proyecto inicial siguiendo la topología indicada, es decir, no se crearán más de un proyecto desplegable para todos los servicios.

# Notas

Autor: Oscar Rojas

Fecha de aprobación: 20 de jun. de 24.
