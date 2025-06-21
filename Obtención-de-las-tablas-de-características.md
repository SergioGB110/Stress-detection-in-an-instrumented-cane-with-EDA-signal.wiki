# Obtener las tablas de características.

Para obtener las tablas de características de cada sensor, se debe utilizar la función loadAllData.m, la cual requiere como argumento la dirección de la carpeta donde se encuentran los datos. Al ejecutarla, se genera una estructura (struct) que contiene la información principal de cada participante.

Sin embargo, esta estructura no incluye directamente las tablas de características. Para generarlas, es necesario ejecutar la función calculateAllWindows.m, encargada de calcular y devolver dichas tablas.

Esta función, a su vez, depende de:

calculateFeaturesM.m: calcula las características de un único participante.

calculateWindowFeature.m: se encarga de calcular las características dentro de una única ventana de tiempo.

Peaks.m: calcula las características relacionadas con los picos de la señal, necesarias dentro de cada ventana.

De este modo, la ejecución en cascada de estas funciones permite generar de forma automatizada las tablas de características correspondientes a cada participante a partir de los datos originales.
