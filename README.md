# ¿Quién deserta? Factores asociados a la deserción en educación superior
 
Proyecto del curso **MCDI501 Estadística Computacional para la Toma de Decisiones** · Magíster en Ciencia de Datos e Inteligencia Artificial, Universidad Andrés Bello (UNAB) · Periodo 2026
 
**Docente:** Jean Paul Maidana González
**Integrantes:** Valentina Carvajal · José Fredes · Angelo Morales · Alejandro Poirier
 
---
 
## De qué trata
 
La deserción en educación superior tiene costos para el estudiante, la institución y el Estado. Si se identifica
temprano a quienes tienen mayor riesgo, se pueden focalizar tutorías, apoyos financieros y seguimiento académico.
 
En este repositorio describimos qué características distinguen a quienes desertan de quienes se gradúan, estimamos
parámetros clave con su incertidumbre y probamos hipótesis que luego alimentan la validación por simulación y
remuestreo (S2) y el modelamiento predictivo (S3). Es un estudio observacional: hablamos de **asociación**, no de causas.
 
## Datos
 
[*Predict Students' Dropout and Academic Success*](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)
(Realinho et al., 2021, UCI id 697, licencia CC BY 4.0).
 
- 4.424 estudiantes de una institución de educación superior de Portugal.
- 36 variables (demográficas, socioeconómicas, macroeconómicas y de desempeño en los dos primeros semestres) más el objetivo `Target` (Dropout / Enrolled / Graduate).
- El archivo original está en `data/raw/cs-training.csv` (separador `;`), sin modificar. Su huella SHA-256 está en `data/raw/CHECKSUMS.txt` y la cita completa en [`data/README.md`](data/README.md).
- El significado y el tipo estadístico de cada variable están en [`docs/diccionario_variables.md`](docs/diccionario_variables.md).
Decisiones de preparación (detalle en el notebook de la Formativa 1):
 
- **Objetivo binario:** Dropout (1) vs Graduate (0). Se excluye *Enrolled* porque aún no tiene desenlace.
- **Faltantes MCAR (regla del apunte A13):** el dataset viene completo, así que se elimina al azar el 12 % de
  `Admission grade` y de `Curricular units 1st sem (grade)` con semilla 42. Los valores borrados se guardan para
  medir el error de imputación en la S3.

## Evaluaciones
 
| Evaluación | Qué se entrega | Fecha (23:59) | Peso |
|---|---|---|---|
| Sumativa 1 | Informe técnico de avance: EDA e inferencia | mié 2 dic 2026 | 20 % |
| Sumativa 2 | Validación, simulación y remuestreo | dom 6 dic 2026 | 20 % |
| Sumativa 3 | Modelamiento predictivo integrado | dom 13 dic 2026 | 60 % |
| Formativas 1 y 2 | Informe 1 + foro · modelamiento predictivo | dom 13 dic 2026 | 0 % |
 
## Estructura del repositorio
 
```
README.md                         esta descripción
LICENSE                           licencia MIT
requirements.txt                  dependencias directas con versión fija
.gitignore
data/
  README.md                       fuente, cita y licencia del dataset
  raw/cs-training.csv             datos originales de UCI (4.424 × 37, separador ';')
  raw/CHECKSUMS.txt               SHA-256 del archivo original
  processed/                      versión con faltantes MCAR (el notebook la lee; si no existe, la genera)
docs/
  diccionario_variables.md        diccionario de variables con su tipo estadístico
formativa-1/
  Formativa1_Desercion_Codigo.ipynb   EDA, IC y pruebas de hipótesis (Formativa 1)
  fig_*.png                       figuras generadas por el notebook
sumativa-1/
  Sumativa1_Desercion_Codigo.ipynb    EDA, IC y pruebas de hipótesis (Sumativa 1)
  fig_*.png                       figuras generadas por el notebook
report/
  informe.md, informe.pdf         informe técnico de la Sumativa 1
sumativa-2/
  Sumativa2_Validacion_Remuestreo.ipynb   bootstrap, permutación, Monte Carlo y robustez (Sumativa 2)
  fig_s2_*.png                    figuras generadas por el notebook
  resultados/                     tablas completas en CSV
  resultados_validados.md         resultados validados y recomendaciones para la Sumativa 3
  informe/                        informe técnico de la Sumativa 2 (informe_s2.tex y .pdf)
```
 
La carpeta de la Sumativa 3 se agregará a medida que avance el curso.
 
## Cómo reproducir
 
Necesitas **Python 3.10 o superior** y **Git**.
 
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/angelo-morales-serrano/mcdi501-desercion-estudiantil.git
   cd mcdi501-desercion-estudiantil
   ```
 
2. Crear el entorno virtual:
   ```bash
   python -m venv .venv
   ```
 
3. Activarlo:
   ```bash
   source .venv/Scripts/activate   # Windows (Git Bash)
   source .venv/bin/activate       # macOS / Linux
   ```
 
4. Instalar las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
 
5. Abrir Jupyter Lab desde la raíz del repositorio:
   ```bash
   jupyter lab
   ```
 
6. Abrir `formativa-1/Formativa1_Desercion_Codigo.ipynb` o `sumativa-1/Sumativa1_Desercion_Codigo.ipynb` o `sumativa-2/Sumativa2_Validacion_Remuestreo.ipynb` y ejecutar *Kernel → Restart Kernel and Run All Cells*.
   La primera ejecución crea los archivos de `data/processed/` y regenera las figuras `fig_*.png`.

### Sumativa 2

| Sección del notebook | Método |
|---|---|
| 0 | Carga y trazabilidad: se recalculan los resultados de la S1 |
| 1 | Bootstrap no paramétrico (IC percentil y BCa) de 6 parámetros |
| 2 | Pruebas de permutación (Welch, χ² y verificaciones MCAR) |
| 3 | Estabilidad de 5 correlaciones de Spearman con bootstrap |
| 4 | Simulación Monte Carlo de una cohorte y análisis de sensibilidad |
| 5 | Robustez: jackknife, atípicos, datos sintéticos y mecanismos de faltantes |
| 6 | Exportación de resultados validados para la S3 |

Para ejecutar el notebook sin abrir Jupyter (tarda cerca de un minuto):

```bash
jupyter nbconvert --to notebook --execute --inplace sumativa-2/Sumativa2_Validacion_Remuestreo.ipynb
```

Para compilar el informe (desde `sumativa-2/informe/`, con `pdflatex` o `tectonic`):

```bash
pdflatex informe_s2.tex
```

## Cómo trabajamos
 
- Todo cambio entra a `main` por pull request.
- Una rama por tema (`f1-notebook`, `docs-readme`, …).
- Commits en inglés con formato `type(scope): descripción`, por ejemplo `feat(f1): add Formativa 1 notebook`.
## Referencias
 
- Realinho, V., Machado, J., Baptista, L. y Martins, M. V. (2022). Predicting student dropout and academic success. *Data, 7*(11), 146. https://doi.org/10.3390/data7110146
- Realinho, V., Vieira Martins, M., Machado, J. y Baptista, L. (2021). *Predict Students' Dropout and Academic Success* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89
## Declaración de uso de herramientas de apoyo (IA)
 
- **Claude (Anthropic):** utilizado como asistente de apoyo y aprendizaje autodidacta para profundizar en los contenidos técnicos del curso y realizar el seguimiento estructurado de tareas e hitos del proyecto.
- **Gemini (Google):** utilizado como apoyo editorial para revisar y mejorar la redacción, cohesión y comunicación escrita del informe técnico y la documentación, manteniendo todas las decisiones metodológicas, el código y la verificación de resultados a cargo de los integrantes del equipo.

## Licencia
 
El código está bajo licencia MIT (ver [`LICENSE`](LICENSE)). Los datos de UCI se rigen por su propia licencia, CC BY 4.0.
 