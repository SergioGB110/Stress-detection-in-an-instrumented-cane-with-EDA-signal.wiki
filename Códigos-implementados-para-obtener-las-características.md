# Protocolo de tratamiento de los datos

En esta parte se presenta cómo obtener las características a partir de la ventana de `Music` de la señal captada en el experimento. Para esto se ha planteado una serie de algoritmos que permiten tratar los datos.

Para la obtención de las características, es necesario seguir un protocolo que permita crear dos grupos: uno con ventanas de relajación y otro con ventanas de estrés. Este protocolo se resume en la Figura 1.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a5ad6339-2746-4952-bbf7-156bf6baab47" alt="Protocolo de características">
</p>
<p align="center"><em>Figura 1. Protocolo para la obtención de características en un participante.</em></p>

Con el objetivo de aprovechar los datos obtenidos y dado que los participantes han respondido a los eventos, se seleccionan 6 ventanas para cada grupo por participante. Se consideran las ventanas *pre-evento*, anteriores a la ocurrencia del evento, y las ventanas *post-evento*, posteriores a dicho evento.

# Algoritmos implementados

El primer algoritmo, denominado `loadAllData.m`, ha sido planteado para obtener las carpetas de participantes y convertirlas en un `struct`. La entrada del algoritmo es un directorio donde están las carpetas con los participantes. Se muestra en las Figuras 2 y 3.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c7943e3f-1df6-48f8-9b75-b76288ea24d6" alt="loadAllData.m parte 1">
</p>
<p align="center"><em>Figura 2. Primera parte del script `loadAllData.m`.</em></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1893920c-9152-46a6-8901-3c43a4ff23d9" alt="loadAllData.m parte 2">
</p>
<p align="center"><em>Figura 3. Segunda parte del script `loadAllData.m`.</em></p>

El algoritmo busca todas las carpetas que empiecen por "S". En el bucle `for` que comienza en la línea 7 de la Figura 2 se realizan las siguientes acciones:

- Extrae el número de participante y crea un `struct`.
- Busca la ruta que tenga por nombre `signal` y extrae los archivos `caneDataExperiment.mat` y `empaticaDataExperiment.mat`.
- Extrae el archivo `audioEventVector.mat` desde la ruta actual almacenada en `folderName`.
- Los archivos son almacenados en la variable `dataStruct`.

Al ejecutar este algoritmo se obtiene una variable tipo `struct`, que se emplea como entrada en el algoritmo `calculateFeaturesAllwindows.m`. Este programa genera 4 tablas: 2 para el bastón y 2 para la Empatica, divididas en partes de *pre-evento* y *post-evento*. Se muestra en la Figura 4.

<p align="center">
  <img src="https://github.com/user-attachments/assets/33a32e4e-a947-494d-a74d-97b454e34ddd" alt="calculateFeaturesAllwindows.m">
</p>
<p align="center"><em>Figura 4. Script de `calculateFeaturesAllwindows.m`.</em></p>

Como se comentó, hay participantes rechazados. Este algoritmo contempla esta situación mediante la variable `rechazo`. Recorre cada participante y llama a la función `calculateFeaturesM.m`, que genera las tablas de características individuales. Además, se van uniendo las tablas para formar las finales.

## Funcionamiento de `calculateFeaturesM.m`

Esta función se muestra en las Figuras 5 a 9.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f9114b9e-97c5-479f-bfbb-b82e35a676b7" alt="calculateFeaturesM.m parte 1">
</p>
<p align="center"><em>Figura 5. Primera parte del código `calculateFeaturesM.m`.</em></p>

### Entradas:
- `data_struct`: contiene los datos del participante.
- `indice`: número identificador del participante.

### Salidas:
- `limit_preevent`: inicio y fin de las ventanas pre-evento en formato `datetime`.
- `limit_postevent`: inicio y fin de las ventanas post-evento.

Esta función usa como parámetros una frecuencia de muestreo de 4 Hz y tamaño de ventana de 5 segundos.

La detección del inicio del evento se realiza en las líneas 22–25. Se identifican las posiciones donde hay eventos y se calculan los inicios comparando diferencias sucesivas.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2e715dbd-546a-4c16-9146-227b23d27e56" alt="calculateFeaturesM.m parte 2">
</p>
<p align="center"><em>Figura 6. Segunda parte del script `calculateFeaturesM.m`.</em></p>

En el bucle `for` (líneas 31–47), se busca la correspondencia temporal en las señales GSR, fásica y tónica. Se almacenan los índices correspondientes a las ventanas pre y post-evento:

- *Pre-evento*: desde 5 s antes del evento hasta el momento del evento.
- *Post-evento*: desde el inicio del evento hasta 5 s después.

<p align="center">
  <img src="https://github.com/user-attachments/assets/91971899-1e8b-4352-a1e1-0d70db1bb969" alt="calculateFeaturesM.m parte 3">
</p>
<p align="center"><em>Figura 7. Tercera parte del script `calculateFeaturesM.m`.</em></p>

Las señales son normalizadas (líneas 56–68) para hacer comparables los valores entre participantes.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a344b03f-2512-4e4f-bebb-fd8bd10337e7" alt="calculateFeaturesM.m parte 4">
</p>
<p align="center"><em>Figura 8. Cuarta parte del script `calculateFeaturesM.m`.</em></p>

A continuación, se extraen las ventanas de las señales pre-evento y se llama a la función `calculateWindowFeature.m`. Esta función se explicó anteriormente, por lo que no se describe de nuevo. Además, se añade una columna con el ID del participante. Este proceso se realiza tanto para el bastón (líneas 72–79) como para la Empatica (líneas 83–88).

La misma lógica se aplica a las ventanas post-evento, mostradas en la Figura 9.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ccab2c62-d61f-43e3-80a6-0d8685956b51" alt="calculateFeaturesM.m parte 5">
</p>
<p align="center"><em>Figura 9. Quinta parte del script `calculateFeaturesM.m`.</em></p>

A modo de ejemplo, en la Figura 10 se presenta el formato de las tablas generadas.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fef61a1a-c09c-4f2f-88e5-0a632f71b369" alt="Ejemplo tabla generada">
</p>
<p align="center"><em>Figura 10. Ejemplo de tabla generada.</em></p>

