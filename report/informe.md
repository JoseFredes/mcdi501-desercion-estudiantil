# Informe técnico de avance: deserción estudiantil

## 1. Portada e índice

| Campo | Contenido |
|---|---|
| Curso y código | MCDI501 · Estadística Computacional |
| Programa | Magíster en Ciencia de Datos e Inteligencia Artificial · Universidad Andrés Bello |
| Título del proyecto | Deserción estudiantil |
| Subtítulo | Sumativa 1 · Informe técnico de avance del proyecto |
| Integrantes | Alejandro Poirier Gómez, Angelo Morales Serrano, José Fredes Acevedo y Valentina Carvajal Jacob (Grupo 6) |
| Docente responsable | Jean Paul Maidana González |
| Fecha de entrega | 2 de diciembre de 2026 |
| Repositorio | [Ver proyecto en GitHub](https://github.com/angelo-morales-serrano/mcdi501-desercion-estudiantil) |

**Índice**

1. Portada e índice
2. Introducción y contextualización
3. Definición de la problemática y objetivos
4. Datos y preparación
5. Análisis exploratorio de datos
6. Estimación puntual e intervalos de confianza
7. Pruebas de hipótesis
8. Conclusiones preliminares y próximos pasos
9. Bibliografía

## 2. Introducción y contextualización

La deserción estudiantil plantea un desafío para las instituciones de educación superior: identificar en qué momento de la trayectoria académica puede ser útil ofrecer apoyo a sus estudiantes. Un primer paso es conocer cuántos abandonaron sus estudios y examinar si sus antecedentes o su desempeño académico presentan diferencias respecto de quienes se graduaron.

Este proyecto analiza los registros de 4.424 estudiantes de pregrado de una institución de educación superior de Portugal (Realinho et al., 2021). El conjunto de datos reúne antecedentes disponibles al ingreso, como la edad y la calificación de admisión, junto con información sobre el desempeño durante los dos primeros semestres. Esto permite distinguir las características que la institución podía observar al momento de la matrícula de aquellas que solo pudo conocer una vez iniciados los estudios.

## 3. Definición de la problemática y objetivos

### 3.1 Pregunta de investigación

¿Qué diferencias se observan entre quienes abandonaron la carrera y quienes se titularon en su puntaje de admisión, su rendimiento en el primer semestre y el estado de pago de sus aranceles?

### 3.2 Objetivo general

Comparar el puntaje de admisión y el estado de pago de los aranceles entre los estudiantes que abandonaron la carrera y quienes se titularon, y describir cómo se relaciona con el abandono el rendimiento del primer semestre.

### 3.3 Objetivos específicos

1. Describir el estado académico de los 4.424 estudiantes y, entre quienes tienen desenlace conocido (3.630), caracterizar la relación del rendimiento del primer semestre (asignaturas aprobadas y nota) con el abandono mediante correlaciones de Spearman.
2. Estimar, para los estudiantes con desenlace conocido, el puntaje promedio de admisión, la edad promedio al ingreso y la nota promedio del primer semestre, con sus respectivos intervalos de confianza del 95 %.
3. Evaluar si el puntaje promedio de admisión difiere entre quienes abandonaron y quienes se titularon, y si existe una asociación entre el estado de pago de los aranceles y el abandono.

## 4. Datos y preparación

### 4.1 Fuente y unidad de análisis

Se utilizó el conjunto de datos *Predict Students’ Dropout and Academic Success*, publicado por Realinho et al. (2021) en el UCI Machine Learning Repository. Cada fila corresponde a un estudiante. El archivo contiene 37 columnas: 36 variables que describen al estudiante o su contexto y una variable de resultado, `Target`, que registra su estado académico en tres categorías: abandono (`Dropout`), matrícula vigente (`Enrolled`) y graduación (`Graduate`).

### 4.2 Tipos de variables

La edad al ingreso (`Age at enrollment`) y el número de asignaturas aprobadas en el primer semestre (`Curricular units 1st sem (approved)`) son variables cuantitativas discretas. La calificación de admisión (`Admission grade`) es una variable cuantitativa que admite decimales. En cambio, la carrera (`Course`) es categórica: aunque el archivo la representa con números, cada código identifica una carrera. Para resumirla corresponde calcular frecuencias por categoría.

### 4.3 Revisión inicial de calidad

Se revisó el archivo original, codificado en UTF-8 y separado por punto y coma. Los 4.424 registros tienen 37 campos cada uno. En esta revisión se encontraron 0 celdas vacías y 0 filas exactamente duplicadas. La variable `Target` contiene las tres categorías descritas en la documentación. Como el análisis compara solo dos desenlaces, se excluyen los 794 estudiantes `Enrolled` y se trabaja con 3.630 registros; en ellos se generaron faltantes MCAR, según se describe en la sección 5.1.

Documentación: [descripción del conjunto de datos](../data/README.md) y [archivo CSV original](../data/raw/cs-training.csv).

## 5. Análisis exploratorio de datos

### 5.1 Distribución del estado académico y datos faltantes

Para formular una comparación entre dos desenlaces se excluyó a los 794 estudiantes que continúan matriculados (`Enrolled`), pues su resultado final aún no se conoce. El análisis posterior usa entonces **3.630 estudiantes** (4.424 − 794): 2.209 titulados y 1.421 desertores.

**Tabla 1**

*Estado académico de los estudiantes*

| Estado académico | Número de estudiantes | Porcentaje del total | Porcentaje del análisis |
|---|---:|---:|---:|
| Graduados (`Graduate`) | 2.209 | 49,9 % | 60,9 % |
| Abandonaron sus estudios (`Dropout`) | 1.421 | 32,1 % | 39,1 % |
| Continúan matriculados (`Enrolled`), excluidos | 794 | 17,9 % | — |
| **Total** | **4.424** | **100 %** | **3.630 en el análisis** |

*Nota.* Elaboración propia a partir de la variable `Target` (Realinho et al., 2021).

Como el conjunto original no trae valores faltantes, se eliminó al azar, con semilla 42, el 12 % de `Admission grade` y de `Curricular units 1st sem (grade)` (mecanismo MCAR, 436 valores por variable). Esto permite practicar el tratamiento de faltantes y medir después el error de imputación. La tasa de deserción es similar con y sin el dato (39,3 % frente a 38,1 % en admisión, p = 0,662; 38,9 % frente a 40,8 % en la nota, p = 0,475), lo que es coherente con el mecanismo MCAR. En esta fase se trabaja con casos completos para cada variable.

La revisión de calidad no encontró filas duplicadas ni incoherencias entre asignaturas inscritas, aprobadas y nota. Se registraron tres hallazgos: (i) la nota semestral 0 funciona como código de «sin nota» y no como una calificación real (554 casos en el primer semestre); (ii) `Application order` toma el valor 0 en un solo registro, distinto de la documentación, y se conserva por no entrar en los cálculos; (iii) 152 estudiantes no tienen asignaturas inscritas en ninguno de los dos semestres.

![Figura 1. Variable objetivo y datos faltantes](../sumativa-1/fig_panorama.png)

### 5.2 Estadística descriptiva

Las variables cuantitativas se resumen con media, mediana y desviación estándar, y se acompañan con la asimetría porque varias son conteos. El puntaje de admisión es aproximadamente simétrico (media 127,2; mediana 126,5). La edad al ingreso es muy asimétrica a la derecha (media 23,5; mediana 20,0; máximo 70) y las asignaturas aprobadas del primer semestre tienen una mediana de 5 con un grupo aparte de 647 estudiantes con cero aprobadas (Figura 2). Por esa asimetría, para la edad la mediana describe mejor al estudiante típico que la media.

![Figura 2. Distribución de variables numéricas](../sumativa-1/fig_distribuciones.png)

Entre las variables categóricas, la deserción cambia mucho según la categoría (Tabla 2). Destacan los aranceles atrasados (94,0 % de deserción frente a 30,7 %), la deuda (75,5 % frente a 34,5 %) y la beca (13,8 % frente a 48,4 %). El 34,4 % de los estudiantes son hombres, con 56,1 % de deserción frente a 30,2 % en mujeres.

**Tabla 2**

*Tasa de deserción según variables binarias*

| Variable (= 1) | % del total | % deserción si = 1 | % deserción si = 0 |
|---|---:|---:|---:|
| Aranceles al día | 86,6 | 30,7 | 94,0 |
| Becado | 26,7 | 13,8 | 48,4 |
| Deudor | 11,4 | 75,5 | 34,5 |
| Hombre | 34,4 | 56,1 | 30,2 |
| Desplazado | 54,9 | 33,6 | 45,9 |
| Jornada diurna | 88,8 | 37,7 | 50,7 |
| Internacional | 2,4 | 37,2 | 39,2 |

*Nota.* Elaboración propia, n = 3.630.

### 5.3 Análisis bivariado

Se calculó la correlación de **Spearman** entre 14 variables cuantitativas, porque la mayoría son conteos o están sesgadas y esta medida, basada en rangos, no exige normalidad ni es sensible a valores extremos. Respecto de la deserción, las asociaciones más fuertes son negativas y corresponden al rendimiento académico: asignaturas aprobadas del segundo semestre (−0,67) y del primero (−0,62), y notas del segundo (−0,59) y primer semestre (−0,52). La edad al ingreso se asocia positivamente (+0,32) y el puntaje de admisión lo hace débilmente (−0,13). Las variables macroeconómicas (desempleo, inflación, PIB) prácticamente no se asocian (|ρ| < 0,07). Pearson y Spearman difieren en pares donde intervienen las evaluaciones y la nota, consecuencia de los conteos y de los ceros descritos antes.

Con variables derivadas, la deserción aumenta con la edad: 25,2 % entre 17 y 19 años, 36,9 % entre 20 y 24, 67,1 % entre 25 y 34 y 60,9 % desde los 35 (Figura 3). Por cuartil del puntaje de admisión baja de 48,8 % (Q1) a 34,4 % (Q4), pero la diferencia entre Q3 y Q4 es pequeña.

![Figura 3. Matriz de correlaciones de Spearman](../sumativa-1/fig_correlacion.png)

![Figura 4. Deserción según tramo etario y cuartil del puntaje de admisión](../sumativa-1/fig_bivariado.png)

## 6. Estimación puntual e intervalos de confianza

Se estimaron las medias de tres variables cuantitativas relevantes y la proporción de deserción. Para las medias se usó la distribución *t* de Student, pues la desviación estándar poblacional es desconocida; con estos tamaños muestrales el resultado coincide prácticamente con el de la normal, y el teorema del límite central respalda el método aun con variables asimétricas. Para la proporción se usó la aproximación normal de Wald, válida porque *n*p̂ y *n*(1 − p̂) superan 10.

**Tabla 3**

*Estimaciones puntuales e intervalos de confianza al 95 %*

| Parámetro | Estimación | IC 95 % | n |
|---|---:|---|---:|
| Puntaje de admisión (media) | 127,18 | [126,67; 127,68] | 3.194 |
| Edad al ingreso (media, años) | 23,46 | [23,21; 23,72] | 3.630 |
| Nota del primer semestre (media, 0–20) | 10,61 | [10,43; 10,78] | 3.194 |
| Proporción de deserción | 0,3915 | [0,3756; 0,4073] | 3.630 |

*Nota.* Elaboración propia. Casos completos en cada variable.

**Interpretación.** Con un 95 % de confianza, el puntaje de admisión medio de la población representada está entre 126,7 y 127,7 puntos y la proporción de deserción entre 37,6 % y 40,7 %. El 95 % se refiere al procedimiento: si se repitiera el muestreo, ese porcentaje de intervalos contendría el parámetro verdadero.

**Limitaciones.** (i) El intervalo de la edad es estrecho, pero la media (23,5) está muy por encima de la mediana (20,0), por lo que describe mal al estudiante típico. (ii) La nota del primer semestre incluye 554 ceros que significan «sin nota»; sin ellos la media sube a 12,83 (IC 95 %: 12,78 a 12,88; n = 2.640). La media de 10,61 mezcla, entonces, dos poblaciones y debe leerse con cuidado. (iii) Los intervalos cuantifican el error de muestreo, no sesgos: los datos provienen de una sola institución portuguesa, así que no se extienden a otros contextos. (iv) La proporción de 39,1 % depende de excluir a los estudiantes que continúan matriculados; no es la tasa de deserción de toda la cohorte. (v) El 12 % de datos faltantes, generado artificialmente, reduce el tamaño de muestra y ensancha un poco los intervalos de admisión y nota.

## 7. Pruebas de hipótesis

En ambas pruebas se fijó α = 0,05, valor convencional que acepta un 5 % de probabilidad de rechazar una hipótesis nula verdadera. Es razonable en un estudio exploratorio, donde un falso positivo no tiene un costo alto y solo orienta las fases siguientes. Con dos pruebas, el riesgo conjunto de un falso positivo sigue siendo bajo, y los valores p obtenidos son muy inferiores a α incluso con una corrección de Bonferroni (0,025).

### 7.1 Puntaje de admisión entre desertores y titulados (t de Welch)

- **H₀:** μ_desertores = μ_titulados. **H₁:** μ_desertores ≠ μ_titulados.
- **Supuestos:** observaciones independientes entre estudiantes y entre grupos; forma aproximadamente simétrica (asimetría de 0,53 en desertores y 0,52 en titulados) y muestras grandes (1.255 y 1.939), con lo que el teorema del límite central garantiza que la media muestral sea aproximadamente normal. La prueba de Levene indica varianzas distintas (W = 11,15; p = 0,0009), por lo que se usó la corrección de Welch.
- **Resultado:** medias de 124,88 (desertores) y 128,66 (titulados); diferencia de −3,79 puntos (IC 95 %: −4,84 a −2,74); *t* = −7,10 (gl = 2.518); p = 1,6 × 10⁻¹²; *d* de Cohen = −0,26.
- **Decisión:** se rechaza H₀. Los desertores ingresaron con un puntaje menor, pero la diferencia es de unos 4 puntos sobre 200 (efecto pequeño), así que el puntaje de admisión por sí solo separa mal a ambos grupos.

### 7.2 Aranceles atrasados y deserción (χ² de independencia)

- **H₀:** el estado de pago de aranceles y la deserción son independientes. **H₁:** están asociados.
- **Supuestos:** observaciones independientes y frecuencias esperadas de al menos 5 en cada celda (la mínima es 190).
- **Resultado:** χ² = 707,0 (gl = 1); p = 9,2 × 10⁻¹⁵⁶; V de Cramér = 0,44 (asociación moderada a fuerte). Deserta el 94,0 % de quienes tienen aranceles atrasados frente al 30,7 % de quienes están al día: riesgo relativo de 3,07 y razón de odds de 35,6.
- **Decisión:** se rechaza H₀. Hay una asociación fuerte entre ambas variables.

![Figura 5. Puntaje de admisión por grupo y deserción según aranceles](../sumativa-1/fig_hipotesis.png)

**Implicancias y cautelas.** Un estudiante con aranceles atrasados es un candidato claro a recibir apoyo financiero o seguimiento. Sin embargo, el estudio es observacional y la asociación no implica causa: es probable que parte de quienes abandonan dejen de pagar *después* de decidir irse (causalidad inversa), por lo que el pago atrasado puede ser tanto una señal de riesgo como una consecuencia del abandono. Además, el riesgo relativo (3,07) y la razón de odds (35,6) miden cosas distintas y esta última exagera la magnitud cuando el evento es frecuente; para comunicar el hallazgo conviene el riesgo relativo.

## 8. Conclusiones preliminares y próximos pasos

**Conclusiones.**
1. De los 3.630 estudiantes con desenlace conocido, el 39,1 % desertó (IC 95 %: 37,6 % a 40,7 %).
2. La señal más fuerte es el rendimiento del primer año: las asignaturas aprobadas y la nota tienen las mayores correlaciones con la deserción (|ρ| de 0,52 a 0,67). Esto implica que el riesgo puede detectarse recién después de iniciados los estudios.
3. Entre los antecedentes disponibles al ingreso, destacan la edad (la deserción llega a 61–67 % desde los 25 años frente a 25 % antes de los 20) y la situación financiera. El puntaje de admisión es significativamente menor en quienes desertan, pero con un efecto pequeño (*d* = −0,26).
4. Los resultados describen asociaciones en una institución y no establecen causas.

**Próximos pasos.**
- **Sumativa 2:** validar los intervalos y las pruebas con simulación y remuestreo (*bootstrap*), y comparar el IC de Wald con alternativas para la proporción.
- **Sumativa 3:** imputar los valores faltantes y medir el error contra los valores originales guardados; construir modelos predictivos y distinguir las variables disponibles al ingreso de las observadas durante el primer año.
- Tratar con más cuidado la nota 0 («sin nota») y evaluar el control de variables de confusión, como edad y beca, en la asociación con los aranceles.

## 9. Bibliografía

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict students’ dropout and academic success* [Conjunto de datos]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89
