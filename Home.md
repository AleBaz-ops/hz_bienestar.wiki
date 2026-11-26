
# Hz Bienestar Mental

Aplicación móvil y de escritorio para generar y reproducir tonos y ruido, con controles de frecuencia y volumen y visualizaciones animadas.

> **Aviso:** La aplicación es una herramienta de audio y bienestar personal; no es un dispositivo médico ni sustituye atención profesional. Las descripciones de beneficios asociadas a las frecuencias son orientativas y no deben interpretarse como resultados médicos garantizados. Escucha a un volumen cómodo y detén la reproducción si te causa molestias.

## Funciones

- **Presets de frecuencia:** Delta, Theta, Alpha, Beta, Gamma, Solfeggio 528 Hz, Solfeggio 432 Hz y Schumann.
- **Frecuencia personalizada:** ajuste mediante un control deslizante de 0,5 a 1000 Hz.
- **Tipos de onda:** senoidal, binaural, isocrónica, ruido rosa y ruido blanco.
- **Control de volumen:** ajuste entre 0 % y 100 %.
- **Visualizaciones:** onda animada y pulso visual.
- **Temporizador de sesión:** muestra el tiempo transcurrido mientras se reproduce el audio.
- **Audio multiplataforma:** usa `AudioTrack` de Android o un backend de audio de escritorio disponible.

## Requisitos

### Android

La configuración de Buildozer incluye:

- Python 3
- Kivy
- NumPy
- SciPy
- Pyjnius

El proyecto está configurado para Android API 33, API mínima 21 y arquitecturas `arm64-v8a` y `armeabi-v7a`. La aplicación reproduce audio y no solicita permisos especiales.

### Escritorio

Se necesita Python 3, Kivy, NumPy y SciPy. Para reproducir audio, instala además **PyAudio** o **sounddevice**. Si no hay un backend de audio disponible, la interfaz puede indicar que no hay audio instalado.

## Instalación y ejecución en escritorio

1. Clona el repositorio:

   ```bash
   git clone https://github.com/AleBaz-ops/hz_bienestar.git
   cd hz_bienestar
   ```

2. Instala las dependencias necesarias para tu entorno. Como mínimo, la aplicación utiliza Kivy, NumPy y SciPy; instala también PyAudio o sounddevice para habilitar la salida de audio.

3. Ejecuta la aplicación:

   ```bash
   python main.py
   ```

La disponibilidad de PyAudio puede depender del sistema operativo y de las herramientas de audio instaladas.

## Compilación para Android

Instala y configura Buildozer según las instrucciones de su documentación y, desde la raíz del repositorio, ejecuta:

```bash
buildozer android debug
```

La primera compilación puede tardar porque Buildozer descarga y prepara las herramientas y dependencias de Android. El archivo `buildozer.spec` contiene la configuración de la aplicación.

## Uso

1. Elige un preset de la lista **Frecuencias de Bienestar**, o ajusta la frecuencia manualmente.
2. Selecciona el tipo de onda.
3. Ajusta el volumen a un nivel cómodo.
4. Pulsa **INICIAR** para comenzar la reproducción y **DETENER** para finalizarla.
5. Mientras el audio está reproduciéndose, puedes activar el temporizador para ver cuánto tiempo lleva la sesión.

El temporizador muestra el tiempo transcurrido; no configura una duración límite ni detiene la reproducción automáticamente.

## Frecuencias disponibles

| Preset | Frecuencia inicial | Categoría mostrada en la app |
|---|---:|---|
| Delta | 2 Hz | Sueño |
| Theta | 6 Hz | Meditación |
| Alpha | 10 Hz | Relajación |
| Beta | 20 Hz | Enfoque |
| Gamma | 40 Hz | Cognición |
| Solfeggio 528 | 528 Hz | Solfeggio |
| Solfeggio 432 | 432 Hz | Solfeggio |
| Schumann | 7,83 Hz | Tierra |

Las categorías y descripciones son etiquetas de la aplicación, no recomendaciones clínicas.

## Estructura del proyecto

- `main.py`: interfaz Kivy, presets, controles, temporizador, visualizaciones y generación de audio.
- `buildozer.spec`: metadatos, dependencias y opciones de compilación Android.
- `README.md`: descripción breve del proyecto.

## Notas técnicas

- La generación de audio usa una frecuencia de muestreo de 44 100 Hz y bloques de 1024 muestras.
- En Android, el audio se envía mediante `AudioTrack` usando Pyjnius.
- En escritorio, la aplicación intenta usar PyAudio y luego sounddevice.
- La opción llamada **Binaural** genera dos tonos, pero actualmente los combina en una señal mono. Para una experiencia binaural real se requiere emitir tonos diferenciados por los canales izquierdo y derecho.
- El temporizador cuenta el tiempo de sesión, pero no detiene la reproducción al alcanzar un límite.
````