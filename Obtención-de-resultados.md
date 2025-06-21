# Análisis Estadístico de Resultados

Para realizar el análisis estadístico de los resultados, se dispone de dos enfoques según la naturaleza de los grupos:

- Si se asume que los grupos son **independientes**, se debe ejecutar la función `caracteristicas_no_pareadas.m`, la cual realiza automáticamente el cálculo completo de los contrastes.

- Si, por el contrario, se parte de la hipótesis de que los grupos están **emparejados** (es decir, existe dependencia entre los pares de muestras), se deben utilizar dos funciones según el objetivo del análisis:

  - `estudionormalidad.m`: analiza la distribución de las variables para comprobar si siguen una distribución normal.

  - `estudio_significancia.m`: evalúa la significancia estadística de las características calculadas.

Ambas funciones pueden ejecutarse de forma independiente; no es necesario que una preceda a la otra.

---

# Visualización de Señales

Para visualizar las señales correspondientes a un participante específico, se proporciona la función `grafica1senal.m`. Esta función genera las gráficas correspondientes a los componentes EDA, tónica y fásica de cada sensor, así como el instante en el que ocurre el evento de estrés.

Las señales mostradas en estas gráficas han sido normalizadas, lo que permite una comparación más clara entre participantes y sensores.
