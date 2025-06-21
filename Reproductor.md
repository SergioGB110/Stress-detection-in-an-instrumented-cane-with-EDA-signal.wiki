# Funcionamiento del Reproductor

El reproductor de base relajante con eventos de estrés es una parte importante de este TFG, ya que permite crear un evento de estrés conociendo el instante en el que ocurre. Esto posibilita observar la señal EDA, su componente tónica y fásica, en una ventana cercana al punto de inicio del evento, y comprobar si estas señales se han visto influenciadas.

El funcionamiento general del reproductor consiste en crear una base de audio que contenga el primer minuto sin ningún evento de estrés. A partir de ese primer minuto y hasta los 3 minutos totales que dura la música, se incorporan 6 eventos de estrés, cada uno con una duración de 5 segundos y separados por un intervalo aleatorio de entre 5 y 25 segundos.

---

# Explicación del Código Implementado

El algoritmo `Reproductor.m` realiza dos tareas principales: la generación y la reproducción del audio. En la figura 1 se presenta la primera parte de generación del audio en el Reproductor

<p align="center">
  <img src="https://github.com/user-attachments/assets/b8a08cfd-9225-40fd-8486-0c0f9dabc526" alt="Parte 1 del código del Reproductor">
</p>
<p align="center"><em>Figura 1. Parte 1 del código del Reproductor</em></p>

En este algoritmo se solicita el número de audio deseado (por ejemplo, 1). Si ya existe en la carpeta `Audios`, se carga; de lo contrario, se genera y guarda como `Audio01.mat` (si `n_audio = 1`). Para generar el audio se llama a la función `genAudio.m`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/03fd64aa-4e68-41c6-aa41-0b8fbbcd882e" alt="Parte primera del script genAudio.m">
</p>
<p align="center"><em>Figura 2. Parte primera del script `genAudio.m`</em></p>

### Entradas de `genAudio.m`:
- `total_time`: duración total del audio (180 segundos).
- `initial_silence`: tiempo inicial de relax (60 segundos).
- `silence_duration`: intervalo aleatorio entre eventos (por ejemplo, entre 5 y 25 segundos).
- `event_duration`: duración del evento.

### Salidas:
- `audio`: mezcla de base relajante y estímulos.
- `secuencia`: vector con valores `1` durante eventos y `0` en el resto.
- `fs`: frecuencia de muestreo del audio.

Las líneas 3 a 6 cargan datos desde carpetas como las mostradas en la siguiente figura:

<p align="center">
  <img src="https://github.com/user-attachments/assets/97f8112d-4f0d-413c-a8ca-7082bd9c4e95" alt="Estructura de carpetas">
</p>
<p align="center"><em>Figura 3. Carpetas con bases y eventos de estrés</em></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/aae320df-aaff-48e2-bfd7-4a0ab09a09f5" alt="Bases tranquilas">
</p>
<p align="center"><em>Figura 4. Bases tranquilas</em></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/51539908-85fd-4355-b338-4995771f6890" alt="Eventos de estrés">
</p>
<p align="center"><em>Figura 5. Eventos de estrés</em></p>

Se selecciona aleatoriamente una base. Si no es estéreo, se duplica el canal. A continuación, se muestra la segunda parte del script:

<p align="center">
  <img src="https://github.com/user-attachments/assets/d0bef449-75bd-4053-b592-db892e5f1a81" alt="Parte segunda del script">
</p>
<p align="center"><em>Figura 6. Parte segunda del script `genAudio.m`</em></p>

Se recorta la base para que cumpla la duración total. El siguiente bucle (desde la línea 33) se encarga de añadir los eventos de estrés:

<p align="center">
  <img src="https://github.com/user-attachments/assets/b1e6c8ba-d004-4ea2-98bb-b987aef43d46" alt="Parte tercera del script">
</p>
<p align="center"><em>Figura 7. Parte tercera del script `genAudio.m`</em></p>

En cada iteración del bucle:
- Se selecciona un audio de evento.
- Se remuestrea y convierte en estéreo.
- Se ajusta su duración.
- Se incorpora al vector `audio_malo` con un silencio aleatorio anterior.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b74b292c-eca7-4e12-a212-32a2c481ca62" alt="Parte cuarta del código">
</p>
<p align="center"><em>Figura 8. Parte cuarta del código `genAudio.m`</em></p>

Finalmente, se ajustan las longitudes de `audio_malo` y `secuencia`, y se suman con la base relajante. El resultado se visualiza con una gráfica:

<p align="center">
  <img src="https://github.com/user-attachments/assets/35d88d40-7cee-4f9b-8861-1cbb1aa37e68" alt="Gráfica generada">
</p>
<p align="center"><em>Figura 9. Gráfica generada por el script `genAudio.m`</em></p>

---

## Parte de Reproducción

La reproducción se muestra en la siguiente figura:

<p align="center">
  <img src="https://github.com/user-attachments/assets/40fed0a4-48d1-46c9-b4fb-8f696b7dc6f3" alt="Parte de reproducción">
</p>
<p align="center"><em>Figura 10. Parte de reproducción del script `Reproductor.m`</em></p>

- Se crea una carpeta `Datos\Audio01` (si `n_audio = 1`).
- Un bucle bloqueante (líneas 27-30) espera a que el experimentador escriba `PLAY` en consola.
- Se crea la carpeta `Datos\Audio01\Prueba01`.
- Se llama a `playAudio.m`, cuyo código se muestra a continuación:

<p align="center">
  <img src="https://github.com/user-attachments/assets/faa73e32-f2f5-4885-9717-9ae34d072b0a" alt="Función de reproducción">
</p>
<p align="center"><em>Figura 11. Código implementado para la ejecución del audio</em></p>

### Entradas:
- `audio`, `secuencia`, `fs` (provenientes de `genAudio.m`).

### Salidas:
- `vec_time`: vector con tiempo en formato hh:mm:ss:ms.
- `vec_secuencia`: valores de la secuencia cada 10000 muestras (~44100 Hz).

- Se reproduce el audio con `sound(audio, fs)`.
- Se actualiza una gráfica en tiempo real durante la reproducción.

<p align="center">
  <img src="https://github.com/user-attachments/assets/xxx" alt="Audio con eventos de estrés">
</p>
<p align="center"><em>Figura 12. Audio con eventos de estrés</em></p>

El bucle `for` (líneas 10 a 25):
- Registra el tiempo actual.
- Guarda el valor actual de la secuencia.
- Actualiza la gráfica del progreso del audio.
- Ajusta el tiempo de espera para mantener sincronización con el muestreo.
