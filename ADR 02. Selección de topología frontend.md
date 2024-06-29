# Status

Reemplazada por ADR 08.

# Contexto

El planteamiento del MVP, el caso de estudio y el análisis quantum derivan en el diseño de la topología inicial para el aplicativo. El primer insumo implica un desarrollo simple con el fin de mostrar el prototipo lo más pronto posible, ejecutar de experimento de hipótesis y medir resultados.

Por su parte, los otros dos insumos entregan características diferentes por del usuario. Los aspirantes requieren elasticidad durante tiempos de alto ingreso. Para el administrador, la característica Personalizable es más importante. Una topología distribuida es preferible.

# Decisión

Se decide una topología monolítica dividida en componentes, uno para cada tipo de usuario (aspirante, evaluador, aprobador y administrador). Se prioriza la simplicidad para evitar gasto innecesario de tiempo y dinero en la construcción del prototipo.

# Consecuencias

La elasticidad y la tolerancia a fallos se verán considerablemente afectadas. La topología monolítica impide el aumento de la capacidad ante la concurrencia de usuarios. Por su parte, una falla en el sistema no se recupera rápidamente. La desplegabilidad se verá afectada por los componentes de las librerías, cuya modificación lleva a la publicación de todo el proyecto.

# Cumplimiento

Se creará el proyecto inicial siguiendo la topología indicada, es decir, no se crearán más de un proyecto desplegable para todos los servicios.

# Notas

Autor: Oscar Rojas

Fecha de aprobación: 20 de jun. de 24.

Fecha de reemplazo: 27 de jun. de 24.
