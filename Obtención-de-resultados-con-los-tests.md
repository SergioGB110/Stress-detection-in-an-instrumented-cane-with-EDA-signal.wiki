# Obtención de resultados con los tests

En esta página se describe cómo emplear los algoritmos desarrollados para obtener histogramas, Q-Q plots y tablas con los valores proporcionados por los tests estadísticos, para cada característica analizada.

En la memoria del TFG se han establecido dos suposiciones al tratar las características:

- **Primera suposición**: Las muestras están *pareadas*, es decir, un valor del grupo pre-evento de un participante tiene un par en el mismo participante del grupo post-evento.
- **Segunda suposición**: Las muestras de ambos grupos son *totalmente independientes*.

A continuación, se presentan brevemente los algoritmos implementados para cada suposición.

---

# Algoritmos para la primera suposición

Para esta suposición, se han implementado dos scripts: uno para analizar la normalidad y generar los gráficos, y otro para realizar los tests de significancia.

## Algoritmo `qqplotyhistogramadiferencias.m`

A continuación se muestra la primera parte del script:

<p align="center">
  <img src="https://github.com/user-attachments/assets/c22f87fd-37cd-43ef-9c81-ac22c69219ce" alt="Figura 1">
</p>

<p align="center"><b>Figura 1:</b> Primera parte del código <code>qqplotyhistogramadiferencias.m</code></p>

En esta sección se realiza la inicialización de variables y se crea la carpeta donde se almacenarán los gráficos. También se inicia un bucle que recorre todas las características.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b59d9a25-95da-4d26-9471-c75a158766cd" alt="Figura 2">
</p>

<p align="center"><b>Figura 2:</b> Segunda parte del código <code>qqplotyhistogramadiferencias.m</code></p>

Aquí se recorre cada sensor, generando el histograma y el Q-Q plot de las diferencias entre condiciones. También se aplica el test de Shapiro-Wilk (línea 54).

<p align="center">
  <img src="https://github.com/user-attachments/assets/be5a8445-ee2f-4efb-b023-b3f8a8200242" alt="Figura 3">
</p>

<p align="center"><b>Figura 3:</b> Última parte del código <code>qqplotyhistogramadiferencias.m</code></p>

Esta parte final del script almacena los resultados en tablas.

## Algoritmo `estudiosignificancia.m`

Este script aplica el test de Shapiro-Wilk a las diferencias de cada característica. Si la diferencia tiene una distribución normal, se aplica el test t de Student pareado; de lo contrario, se usa el test de Wilcoxon de rangos con signo.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cbe6dfad-befb-4a0c-b631-b0b9581ed4d9" alt="Figura 4">
</p>

<p align="center"><b>Figura 4:</b> Primera parte del código <code>estudiosignificancia.m</code></p>

La figura muestra la parte inicial del código, donde se realiza la preparación de datos y se comprueba la normalidad.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2b4f6b50-b20a-4fb6-a14b-5f787abc7ea0" alt="Figura 5">
</p>

<p align="center"><b>Figura 5:</b> Última parte del código <code>estudiosignificancia.m</code></p>

Aquí se aplican los tests de significancia y se generan las tablas con los resultados.

---

# Algoritmo para la segunda suposición

Para esta suposición se ha implementado un único script que genera tanto los gráficos como las tablas de resultados.

<p align="center">
  <img src="https://github.com/user-attachments/assets/52ac3983-cb80-4381-9d31-95605a031d38" alt="Figura 6">
</p>

<p align="center"><b>Figura 6:</b> Primera parte del código <code>analizar_caracteristicas_no_pareadas.m</code></p>

En esta primera parte se inicializan variables, se definen los nombres y tipos de las columnas (líneas 12-13) y se filtran valores no válidos (NaN o Inf).

<p align="center">
  <img src="https://github.com/user-attachments/assets/ea77e14c-94a3-4d12-be80-71505be88e0d" alt="Figura 7">
</p>

<p align="center"><b>Figura 7:</b> Segunda parte del código <code>analizar_caracteristicas_no_pareadas.m</code></p>

En esta sección se generan los Q-Q plots y los histogramas del sensor bastón (cane), tanto en la condición pre-evento como post-evento.

<p align="center">
  <img src="https://github.com/user-attachments/assets/57287fcd-615f-4e32-91e7-e26ca8642af1" alt="Figura 8">
</p>

<p align="center"><b>Figura 8:</b> Tercera parte del código <code>analizar_caracteristicas_no_pareadas.m</code></p>

Aquí se realizan los mismos gráficos para el sensor Empatica.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5b9be5b1-98f6-4422-98dc-b3300a02573e" alt="Figura 9">
</p>

<p align="center"><b>Figura 9:</b> Cuarta parte del código <code>analizar_caracteristicas_no_pareadas.m</code></p>

Se aplica el test de Shapiro-Wilk a ambos grupos. Si ambos son normales, se utiliza el test t de Student para muestras independientes; si no, se aplica el test de Mann-Whitney U. También se generan las tablas con los resultados.

<p align="center">
  <img src="https://github.com/user-attachments/assets/94c71f07-f08c-4cf6-ace3-dfe36e1edb5d" alt="Figura 10">
</p>

<p align="center"><b>Figura 10:</b> Última parte del código <code>analizar_caracteristicas_no_pareadas.m</code></p>

Se definen funciones auxiliares como `clean_vector.m` para eliminar valores NaN o Inf, `shapiro_safe.m` para realizar el test de normalidad, y otra función para ajustar los límites de los ejes en los gráficos.
