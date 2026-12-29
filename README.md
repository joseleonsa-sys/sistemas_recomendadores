# Sistemas recomendadores de películas

Práctica de la clase 6 de Inteligencia Artificial. Implementación en Python de sistemas de recomendación utilizando el catálogo histórico de películas de MovieLens y sus metadatos de TMDB.

## Objetivos

- Construir un recomendador no personalizado mediante calificación ponderada.
- Aplicar procesamiento de lenguaje natural con TF-IDF a las sinopsis.
- Incorporar director, actores principales, géneros y palabras clave mediante CountVectorizer.
- Comparar las recomendaciones y explorar un reordenamiento por popularidad.
- Evitar matrices densas de similitud de tamaño cuadrático.

## Estructura del proyecto

```text
sistemas_recomendadores/
├── 06_sistemas_recomendadores.ipynb
├── data/                 # Datos locales, no incluidos en Git
│   ├── movies_metadata.csv
│   ├── credits.csv
│   └── keywords.csv
├── .gitignore
├── requirements.txt
└── README.md
```

## Tecnologías

- Python 3.13.15
- pandas, NumPy
- scikit-learn: TF-IDF, CountVectorizer, linear_kernel, cosine_similarity
- Jupyter Notebook / JupyterLab y VS Code
- Git y GitHub

## Instalación y ejecución (Windows)

Clona el repositorio y crea un entorno virtual independiente:

```powershell
git clone https://github.com/joseleonsa-sys/sistemas_recomendadores.git
cd sistemas_recomendadores
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip check
```

Descarga los archivos de la plataforma educativa o de [The Movies Dataset (Kaggle)](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset) y colócalos en la carpeta `data/`. Se requieren exactamente `movies_metadata.csv`, `credits.csv` y `keywords.csv`. Los archivos fueron recopilados a partir de TMDB y MovieLens; el catálogo histórico incluye lanzamientos hasta julio de 2017. Véase también [GroupLens MovieLens](https://grouplens.org/datasets/movielens/).

Abre el notebook en VS Code, selecciona el kernel de `.venv` y ejecuta todas las celdas en orden. Alternativamente, activa el entorno y ejecuta `jupyter lab`.

Los CSV no se incluyen en el repositorio por su tamaño. En particular, `credits.csv` ocupa aproximadamente 190 MB. No es necesario descargar las tablas de calificaciones individuales para reproducir esta práctica.

## Metodología

### 1. Calificación ponderada

Se pondera la calificación media por el número de votos, usando la media general como referencia:

```math
WR = \\frac{v}{v+m}R + \\frac{m}{v+m}C
```

- **v**: cantidad de votos de una película.
- **m**: umbral de votos definido por el percentil 90.
- **R**: promedio de calificación de una película.
- **C**: promedio de las calificaciones disponibles en el catálogo.

Para el ranking general se filtran las películas que alcanzan el umbral. Este modelo no utiliza preferencias individuales.

### 2. Similitud de sinopsis

TF-IDF representa cada sinopsis como un vector disperso. Las recomendaciones se ordenan por similitud coseno con la película consultada, excluyendo la propia película.

### 3. Similitud de metadatos

Se unen los archivos por ID, se evitan registros duplicados y se extraen director, hasta tres integrantes del elenco, hasta tres géneros y hasta tres palabras clave. Los nombres se normalizan y concatenan para construir una representación con CountVectorizer.

### 4. Reordenamiento por popularidad

Se recuperan hasta 30 candidatas por similitud de metadatos y se seleccionan las 10 con mejor calificación ponderada entre aquellas con calificaciones válidas. Este paso utiliza el mismo parámetro m en la fórmula, pero no exige el filtro de 160 votos del ranking general.

## Resultados de la ejecución

Ejecución del 29 de diciembre de 2026 con Python 3.13.15. Las 13 celdas de código registran ejecución completa sin salidas de error.

| Indicador | Resultado |
|---|---:|
| Catálogo original | 45,466 filas × 24 columnas |
| Catálogo limpio | 45,430 filas × 24 columnas |
| Registros descartados | 36 |
| Media general (C) | 5.6183 |
| Umbral (m) | 160 votos |
| Películas elegibles | 4,551 |
| Matriz TF-IDF dispersa | 45,430 × 75,827 |
| Catálogo combinado | 45,429 filas × 27 columnas |
| Matriz de metadatos dispersa | 45,429 × 73,877 |

### Ranking general: primeras cinco películas

| Posición | Película | Votos | Puntaje ponderado |
|---:|---|---:|---:|
| 1 | The Shawshank Redemption | 8,358 | 8.4459 |
| 2 | The Godfather | 6,024 | 8.4254 |
| 3 | Dilwale Dulhania Le Jayenge | 661 | 8.4215 |
| 4 | The Dark Knight | 12,269 | 8.2655 |
| 5 | Fight Club | 9,678 | 8.2564 |

### Ejemplos de recomendaciones

| Consulta | TF-IDF: primera sugerencia | Similitud | Metadatos: primera sugerencia | Similitud |
|---|---|---:|---|---:|
| The Dark Knight Rises | The Dark Knight | 0.3266 | The Dark Knight | 0.8000 |
| The Godfather | The Godfather: Part II | 0.4759 | The Godfather: Part III | 0.5270 |

Para The Dark Knight Rises, el modelo por metadatos también identifica Batman Begins (0.7000) y The Prestige (0.4000). Al incorporar la puntuación ponderada, The Prestige asciende del séptimo al segundo lugar. Este ejemplo muestra cómo el reordenamiento altera la prioridad sin cambiar la similitud original.

## Mejoras frente al enfoque de partida

- Validación y limpieza de IDs y calificaciones; fusiones uno a uno para evitar multiplicación de registros.
- Búsqueda por título sin distinguir mayúsculas y minúsculas; opción de seleccionar ID si existen títulos homónimos.
- Exclusión explícita de la película consultada y de coincidencias de similitud nula.
- Matrices de características dispersas y cálculo de una única fila de similitudes por consulta. Una matriz densa de 45,430 × 45,430 valores float64 ocuparía cerca de 15.38 GiB solo para sus valores; esta implementación evita materializarla. Es una estimación teórica, no una medición del uso real de memoria.
- Reordenamiento por calificación ponderada, con visualización de la similitud original.

## Conclusiones y limitaciones

El ranking ponderado proporciona una línea base común a todos los usuarios. TF-IDF encuentra conexiones textuales y los metadatos aportan otros atributos, por lo que pueden ampliar las sugerencias más allá de una saga. La popularidad ofrece un criterio adicional, pero puede desplazar películas con mayor similitud.

Los resultados son ejemplos exploratorios de un catálogo histórico. Los valores de similitud no son probabilidades de agrado ni permiten concluir que un método sea globalmente más preciso. Para evaluar calidad predictiva sería necesario disponer de interacciones por usuario y un diseño de evaluación con datos de prueba (por ejemplo, Precision@K, Recall@K o NDCG@K). El filtrado colaborativo queda para una ampliación futura.

## Estado

Práctica ejecutada y resultados revisados. El notebook conserva las salidas para facilitar su revisión académica.
