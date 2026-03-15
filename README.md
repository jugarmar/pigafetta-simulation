# pigafetta-simulation

Simulaciones físicas, navegación y cartografía del sistema Pigafetta.

Parte del proyecto [Pigafetta](https://github.com/jugarmar/pigafetta).

## Estructura

### Simulaciones
- **hydrodynamics/** — CFD: resistencia del casco, comportamiento en oleaje.
- **structural/** — FEA: resistencia a presión, fatiga del docking.
- **dynamics/** — Dinámica del tether, estabilidad de la boya, corrientes.
- **mission/** — Simulación de misiones completas: energía, tiempos, cobertura.
- **environment/** — Modelado de entorno: oleaje, corrientes, temperatura, visibilidad.
- **models/** — Meshes, geometrías de referencia.

### Navegación
- **navigation/charts/** — Cartas náuticas digitales (ENC/S-57).
- **navigation/bathymetry/** — Datos batimétricos.
- **navigation/routes/** — Rutas, waypoints, zonas de exclusión.
- **navigation/geodata/** — Capas GIS costeras.
- **navigation/tides/** — Mareas y corrientes.

### Datos
- **data/** — Telemetría, vídeo, sensores, mapas generados, exportaciones.

> **Nota:** archivos pesados (cartas, batimetría, vídeo) deben gestionarse con Git LFS.
