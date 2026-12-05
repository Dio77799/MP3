# MP3, reproductor de música web

Reproductor de música en un solo archivo (`index.html`), con HTML, CSS y JavaScript puro. Sin frameworks, sin dependencias y sin internet.

## Qué hace

- Carga canciones desde el teléfono o la computadora con el botón **Agregar canciones** (o arrastrándolas).
- Las guarda en el navegador del teléfono: al volver a abrirlo siguen ahí. No se suben a ningún lado.
- Reproducir, pausar, anterior, siguiente, aleatorio y repetir (todas o una).
- Barra de progreso con tiempos, que permite saltar a cualquier punto.
- Controles en la pantalla de bloqueo y en los audífonos.
- Toma artista y título del nombre del archivo (`Artista - Título.mp3`).

## Cómo funciona

```mermaid
flowchart LR
    A[Archivos de audio<br/>del teléfono] -->|Agregar canciones| B[Lista de reproducción]
    B -->|se guarda| C[(IndexedDB<br/>en el navegador)]
    C -->|al volver a abrir| B
    B --> D[Reproductor]
    D --> E[Pantalla de bloqueo<br/>y audífonos]
    classDef verde fill:#1db954,stroke:#0f1a14,color:#08130c
    classDef oscuro fill:#0f1a14,stroke:#1db954,color:#ffffff
    class B,D verde
    class A,C,E oscuro
```

## Usarlo

1. En el teléfono abre https://dio77799.github.io/MP3/ con Chrome. También sirve descargar `index.html` y abrirlo sin internet.
2. Si quieres, en el menú de Chrome toca **Agregar a la pantalla principal**.
3. Toca **Agregar canciones** y elige tus archivos de audio.

No se incluyen canciones por derechos de autor.

## Versión móvil

Existe una versión para Android hecha en Flutter (just_audio) con la misma idea.

## Licencia

© 2026 James V. Todos los derechos reservados. Ver [LICENSE](LICENSE).
