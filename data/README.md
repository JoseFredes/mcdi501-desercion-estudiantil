# Datos proyecto "Desercion estudiantil"

- **Dataset:** Predict Student's Dropout and Academic Success (UCI ML Repository, ID 697)
- **URL:** https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success
- **Autores:** Realinho, V., Vieira Martins, M., Machado, J. y Baptista, L. (2021). DOI: 10.24432/C5MC89
- **Licencia:** CC BY 4.0
- **Fecha de descarga:** 29-11-2026

## Estructura

| Carpeta | Contenido |
|---|---|
| `raw/` | Dataset original, sin modificar. |
| `processed` | Datos derivados generados por los notebooks. |

## Archivo original (`raw/cs-training.csv`)
- 4.424 registros de estudiantes de pregrado de una institución de educación superior de Portugal.
- 37 columnas: 36 variables (demográficas, socioeconómicas y académicas de 1er y 2do semestre) y la variable objetivo `Target` (`Dropout`, `Enrolled`, `Graduate`)
- Separador `;`, codificación UTF-8. No tiene valores faltantes.
- Integridad verificable con `sha256sum -c raw/CHECKSUMS.txt`

# Cómo cargar los datos
```python
import pandas as pd
df = pd.read_csv("data/raw/cs-training.csv", sep=";")
```
