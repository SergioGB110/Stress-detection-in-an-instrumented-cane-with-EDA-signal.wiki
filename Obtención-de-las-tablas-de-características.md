## Consideraciones para cargar los datos en MATLAB

Para cargar los datos en MATLAB de forma automática, es necesario descargar la carpeta correspondiente a los participantes que se deseen estudiar. Existen dos conjuntos disponibles:

- **Participantes_pruebas_sin_artefactos**: contiene las pruebas realizadas con los participantes en estado inmóvil sobre la cinta.
- **Participantes_pruebas_con_artefactos**: incluye las pruebas con introducción de artefactos, causados por el movimiento de los participantes sobre la cinta.

## Cargar los datos en MATLAB

Una vez descargada la carpeta correspondiente, es importante que la estructura de directorios sea la adecuada. Las subcarpetas deben comenzar con la letra **`S`** seguida de un número, tal como se muestra en la Figura 1.

<p align="center">
  <img src="https://github.com/user-attachments/assets/38c23907-16bd-40fb-83e7-45511051c2cd" alt="Carpetas" />
</p>
<p align="center"><em>Figura 1. Subcarpetas del directorio de una prueba con participantes.</em></p>

Cada subcarpeta debe incluir los siguientes archivos, donde **`n`** representa el número del participante:

- `Sn_empaticaDataExperiment.mat`
- `Sn_caneDataExperiment.mat`
- `Sn_audioEventVector.mat`

Esta estructura se muestra en la Figura 2.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3326ad35-9589-4218-8235-c12fdf8a2fca" alt="Estructura de participante" />
</p>
<p align="center"><em>Figura 2. Subcarpetas del directorio de un participante.</em></p>

La función `loadAllData.m` es la encargada de recorrer el directorio proporcionado como argumento y cargar los datos de forma automática. A continuación se muestra un ejemplo de llamada a esta función:

```matlab
datos = loadAllData('C:\Users\CASH\Downloads\TFG\Ring_PrimerasPruebas\Ring_PrimerasPruebas\features_extraction_and_data\Toma de datos - Experimento cinta (13-06-25)');
```

Esta función devuelve una estructura (`struct`) que contiene la información principal de cada participante.

## Obtener las tablas de características

Para obtener las tablas de características a partir de los datos cargados, se debe ejecutar la función `calculateAllWindows.m`. Esta función se encarga de calcular y devolver **cuatro tablas por participante**, correspondientes a:

- Pre-evento (Cane)
- Post-evento (Cane)
- Pre-evento (Empatica)
- Post-evento (Empatica)

La función `calculateAllWindows.m` se apoya en las siguientes funciones auxiliares:

- `calculateFeaturesM.m`: calcula las características de un único participante.
- `calculateWindowFeature.m`: extrae las características dentro de una única ventana temporal.
- `Peaks.m`: calcula las características relacionadas con los picos de la señal, necesarias en cada ventana.

La ejecución encadenada de estas funciones permite generar de forma automática las tablas de características de todos los participantes. En la Figura 3 se muestra un ejemplo del resultado.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1bc8246f-4c66-4670-888b-e1c55d35f6aa" alt="Tablas generadas" />
</p>
<p align="center"><em>Figura 3. Tablas generadas por la función <code>calculateAllWindows.m</code>.</em></p>
