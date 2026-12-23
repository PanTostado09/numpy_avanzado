# Numpy avanzado — Checkpoint 3

**Alumno:** Ian Zaid (PanTostado09)
**Materia:** Ciencia de datos — Hybridge Education
**Checkpoint 3:** Aplicando Numpy

Repositorio de trabajo a partir de la plantilla de la materia
(`mendiolaleonel2002-debug/numpy`), con los notebooks ejecutados, verificados
y completados con análisis propio.

## Contenido

- `1_numpy_avanzado.ipynb` — Arreglos multidimensionales: atributos `ndim`,
  `shape` y `size`; generación de matrices aleatorias de 5x5, 10x10 y 20x20
  con una función reutilizable y semilla fija (`random.seed(42)`) para
  resultados reproducibles.
- `2_ejercicios.ipynb` — Análisis de una imagen como arreglo tridimensional
  (1024x1024x3): píxeles RGB, estadísticas de intensidad (media 119.40,
  desviación estándar 60.94), canales rojo/verde/azul por separado, intensidad
  promedio por canal, conversión a DataFrame de Pandas e histograma del canal
  azul. Análisis propio: el canal dominante es el verde (145.16) y conversión
  a escala de grises promediando los canales. Todas las gráficas quedaron
  incrustadas en el notebook.

## Cómo ejecutarlos

```bash
pip install -r requirements.txt
jupyter notebook
```

Ejecuta las celdas en orden, de arriba hacia abajo. La imagen `beagle.jpg`
viene del repositorio plantilla; el notebook la descarga automáticamente si
no está en la carpeta, para que siempre corra completo.
