# Diccionario de variables
 
Variables de `data/raw/cs-training.csv`: archivo original *Predict Students' Dropout and Academic Success* (Realinho et al., 2021; UCI Machine Learning Repository, id 697). Tiene 4.424 filas × 37 columnas, separador `;`, sin faltantes ni filas duplicadas. Cada fila es un estudiante de pregrado de un instituto politécnico de Portugal (ingresos entre 2008/09 y 2018/19).
 
Sobre esa base, `formativa-1/Formativa1_Desercion_Codigo.ipynb` genera `data/processed/estudiantes_mcar.csv` (3.630 filas × 38 columnas): deja solo Dropout y Graduate, agrega la variable `desercion` y borra el 12 % de dos variables bajo un mecanismo MCAR (sección 7).
 
Convenciones:
 
- **Tipo** es el tipo con que pandas lee la columna. **Tipo estadístico** es el que manda para el análisis (apunte *Tipos de variables*): nominal, ordinal, binaria, discreta o continua.
- Hay 18 variables **categóricas codificadas con números** (las nominales, la ordinal y las binarias): no corresponde promediarlas. Los códigos completos de las nominales con muchos niveles están en la ficha de UCI.
- En las binarias, 1 = sí y 0 = no, salvo que se indique otra cosa.

## 1. Datos demográficos (7)
 
| Variable | Tipo | Tipo estadístico | Descripción |
|---|---|---|---|
| `Marital status` | int64 | Nominal | Estado civil: 1 soltero, 2 casado, 3 viudo, 4 divorciado, 5 unión de hecho, 6 separado legalmente |
| `Nacionality` | int64 | Nominal | Nacionalidad (21 códigos; 1 = portuguesa) |
| `Gender` | int64 | Binaria | Género: 1 = hombre, 0 = mujer |
| `Age at enrollment` | int64 | Discreta | Edad al ingreso, en años (17 a 70) |
| `Displaced` | int64 | Binaria | Estudia fuera de su lugar de residencia |
| `Educational special needs` | int64 | Binaria | Tiene necesidades educativas especiales |
| `International` | int64 | Binaria | Estudiante internacional |
 
## 2. Ingreso a la carrera (7)
 
| Variable | Tipo | Tipo estadístico | Descripción |
|---|---|---|---|
| `Application mode` | int64 | Nominal | Vía de postulación (18 códigos: régimen general, mayores de 23 años, cambio de carrera, titulados, etc.) |
| `Application order` | int64 | Ordinal | Lugar de la carrera en las preferencias del postulante: 0 = primera opción … 9 = última |
| `Course` | int64 | Nominal | Carrera (17 códigos; p. ej. 9500 Enfermería, 9147 Gestión, 9238 Servicio Social, 9119 Ing. Informática) |
| `Daytime/evening attendance` | int64 | Binaria | Jornada: 1 = diurna, 0 = vespertina |
| `Previous qualification` | int64 | Nominal | Formación previa al ingreso (17 códigos: enseñanza media, bachillerato, licenciatura, técnico, etc.) |
| `Previous qualification (grade)` | float64 | Continua | Nota de la formación previa, escala 0-200 (observado: 95 a 190) |
| `Admission grade` | float64 | Continua | Puntaje de admisión, escala 0-200 (observado: 95 a 190). **12 % MCAR** en el archivo procesado |
 
## 3. Situación socioeconómica (7)
 
| Variable | Tipo | Tipo estadístico | Descripción |
|---|---|---|---|
| `Mother's qualification` | int64 | Nominal | Escolaridad de la madre (29 códigos) |
| `Father's qualification` | int64 | Nominal | Escolaridad del padre (34 códigos) |
| `Mother's occupation` | int64 | Nominal | Ocupación de la madre (32 códigos) |
| `Father's occupation` | int64 | Nominal | Ocupación del padre (46 códigos) |
| `Debtor` | int64 | Binaria | Tiene deudas con la institución |
| `Tuition fees up to date` | int64 | Binaria | Tiene el arancel al día |
| `Scholarship holder` | int64 | Binaria | Tiene beca |
 
## 4. Rendimiento académico del 1.er semestre (6)
 
"Unidades curriculares" equivale a asignaturas.
 
| Variable | Tipo | Tipo estadístico | Descripción |
|---|---|---|---|
| `Curricular units 1st sem (credited)` | int64 | Discreta | Asignaturas convalidadas |
| `Curricular units 1st sem (enrolled)` | int64 | Discreta | Asignaturas inscritas |
| `Curricular units 1st sem (evaluations)` | int64 | Discreta | Evaluaciones rendidas |
| `Curricular units 1st sem (approved)` | int64 | Discreta | Asignaturas aprobadas |
| `Curricular units 1st sem (grade)` | float64 | Continua | Nota promedio del semestre, escala 0-20. Vale 0 cuando no aprobó ninguna asignatura. **12 % MCAR** en el archivo procesado |
| `Curricular units 1st sem (without evaluations)` | int64 | Discreta | Asignaturas inscritas sin evaluación |
 
## 5. Rendimiento académico del 2.º semestre (6)
 
| Variable | Tipo | Tipo estadístico | Descripción |
|---|---|---|---|
| `Curricular units 2nd sem (credited)` | int64 | Discreta | Asignaturas convalidadas |
| `Curricular units 2nd sem (enrolled)` | int64 | Discreta | Asignaturas inscritas |
| `Curricular units 2nd sem (evaluations)` | int64 | Discreta | Evaluaciones rendidas |
| `Curricular units 2nd sem (approved)` | int64 | Discreta | Asignaturas aprobadas |
| `Curricular units 2nd sem (grade)` | float64 | Continua | Nota promedio del semestre, escala 0-20. Vale 0 cuando no aprobó ninguna asignatura (sin faltantes) |
| `Curricular units 2nd sem (without evaluations)` | int64 | Discreta | Asignaturas inscritas sin evaluación |
 
nota: cada variable del 2.º semestre está muy correlacionada con su par del 1.er semestre (Spearman: inscritas 0,96, aprobadas 0,91, nota 0,79), así que miden en buena parte lo mismo.
 
## 6. Contexto macroeconómico (3)
 
Corresponden al año de ingreso del estudiante, por eso solo toman 9 o 10 valores distintos.
 
| Variable | Tipo | Tipo estadístico | Descripción |
|---|---|---|---|
| `Unemployment rate` | float64 | Continua | Tasa de desempleo de Portugal, en % (7,6 a 16,2) |
| `Inflation rate` | float64 | Continua | Tasa de inflación, en % (−0,8 a 3,7) |
| `GDP` | float64 | Continua | Variación del PIB, en % (−4,06 a 3,51) |
 
## 7. Variable objetivo y variables derivadas (2)
 
| Variable | Tipo | Tipo estadístico | Descripción |
|---|---|---|---|
| `Target` | str | Nominal | Situación al final de la duración normal de la carrera: `Graduate` (2.209), `Dropout` (1.421) o `Enrolled` (794, sigue matriculado) |
| `desercion` | int64 | Binaria (objetivo) | **Variable objetivo del proyecto**: 1 = Dropout, 0 = Graduate. Se crea en el notebook; las 794 filas `Enrolled` se excluyen porque aún no tienen desenlace. Queda 39,2 % de deserción (n = 3.630) |
 
Faltantes generados (regla del apunte A13, el dataset venía limpio):
 
| Archivo | Contenido |
|---|---|
| `data/processed/estudiantes_mcar.csv` | Datos binarizados con 436 faltantes (12,0 %) en `Admission grade` y otros 436 en `Curricular units 1st sem (grade)`, borrados al azar con `numpy.random.default_rng(42)`. Se genera una sola vez |
| `data/processed/valores_originales_mcar.csv` | Los 872 valores borrados (`fila`, `columna`, `valor_original`) para medir el error de la imputación en la Sumativa 3 |
 
Se comprobó que el faltante no se asocia con la deserción (χ², p = 0,66 y p = 0,48).
 
## 8. Resumen por tipo estadístico
 
| Tipo estadístico | N.º | Variables |
|---|---|---|
| Nominal | 9 | estado civil, nacionalidad, vía de postulación, carrera, formación previa y las 4 de los padres |
| Ordinal | 1 | `Application order` |
| Binaria | 8 | jornada, desplazado, NEE, internacional, género, deudor, arancel al día, beca |
| Discreta | 11 | edad y las 10 de conteo de asignaturas |
| Continua | 7 | nota previa, admisión, nota 1.er y 2.º semestre, desempleo, inflación, PIB |
| **Total predictores** | **36** | + `Target` (original) y `desercion` (objetivo binario) |
 