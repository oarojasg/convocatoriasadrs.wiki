# Status

Aprobado, reemplaza ADR 02.

# Contexto

El análisis de los roles y de las características llevaron a la identificación de una inconsistencia con respecto a los quanta, representados en frontend. Se decidió en principio utilizar una topología monolítica, sin embargo, el frontend requiere de diferentes características dependiendo del usuario (Aspirante o funcionario).

# Decisión

Se decide una topología distribuida formada por dos portales, uno para los aspirantes y otro para los funcionarios. Dentro de este último, se mantendrá la división en componentes por funcionario (Administrador, aprobador y evaluador).

La topología distribuida facilita el diseño del sistema orientado hacia las características identificadas para cada quantum, permitiendo seleccionar un framework y canal de comunicación distinto para cada portal.

# Consecuencias

La complejidad del proyecto aumenta con cada partición realizada a cualquier componente del sistema. La reusabilidad se reduce al separar el frontend, incurriendo en posible duplicidad. En caso tal de necesitar comunicación entre los dos portales (Lo cual ya ocurre con el aplicativo actual), aumentaría el nivel de acople.

# Cumplimiento

Se creará el proyecto inicial siguiendo la topología indicada. Se revisará manualmente el aislamiento entre los dos portales.

# Notas

Autor: Oscar Rojas

Fecha de aprobación: 27 de jun. de 24.
