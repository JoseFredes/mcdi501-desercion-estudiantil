# Informe técnico de avance: deserción estudiantil

## 1. Portada e índice

| Campo | Contenido |
|---|---|
| Curso y código | MCDI501 · Estadística Computacional |
| Programa | Magíster en Ciencia de Datos e Inteligencia Artificial · Universidad Andrés Bello |
| Título del proyecto | ¿En qué se diferencian quienes abandonan la carrera y quienes se titulan? |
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

La deserción estudiantil plantea un desafío para las instituciones de educación superior: identificar en qué momento de la trayectoria académica puede ser útil ofrecer apoyo a sus estudiantes. Un primer paso es describir el estado académico de los 4.424 estudiantes y, entre quienes ya tienen un desenlace conocido, comparar los antecedentes de ingreso y el rendimiento académico de quienes abandonaron la carrera y quienes se titularon.

Este proyecto analiza los registros de 4.424 estudiantes de pregrado de una institución de educación superior de Portugal (Realinho et al., 2021). En el Instituto Politécnico de Portalegre, estos datos se utilizaron para desarrollar una herramienta que entrega al equipo de tutorías estimaciones del riesgo de abandono y de fracaso académico (Realinho et al., 2022). El conjunto de datos reúne antecedentes disponibles al ingreso, como la edad y la calificación de admisión, junto con información sobre el desempeño durante los dos primeros semestres. Esto permite distinguir las características que la institución podía observar al momento de la matrícula de aquellas que solo pudo conocer una vez iniciados los estudios.

## 3. Definición de la problemática y objetivos

### 3.1 Pregunta de investigación

¿Qué diferencias se observan entre quienes abandonaron la carrera y quienes se titularon al comparar su puntaje de admisión, las asignaturas que aprobaron en el primer semestre y el estado de pago de sus aranceles?

### 3.2 Objetivo general

Comparar el puntaje de admisión, el número de asignaturas aprobadas en el primer semestre y el estado de pago de los aranceles entre los estudiantes que abandonaron la carrera y quienes se titularon.

### 3.3 Objetivos específicos

1. Describir el estado académico de los 4.424 estudiantes y comparar el número de asignaturas aprobadas en el primer semestre entre quienes abandonaron la carrera y quienes se titularon.
2. Estimar, para los estudiantes con desenlace conocido, el puntaje promedio de admisión, la edad promedio al ingreso y la nota promedio del primer semestre, con sus respectivos intervalos de confianza del 95 %.
3. Evaluar si el puntaje promedio de admisión difiere entre quienes abandonaron y quienes se titularon, y si existe una asociación entre el estado de pago de los aranceles y el abandono.

## 4. Datos y preparación

### 4.1 Fuente y selección de estudiantes

Se utilizó el conjunto de datos *Predict Students’ Dropout and Academic Success* (Realinho et al., 2021). El archivo original contiene 4.424 filas, una por estudiante, y 37 columnas. Para describir la base completa se conservaron los tres estados registrados en la variable `Target`: abandono, matrícula vigente y titulación.

Para comparar el abandono con la titulación se seleccionaron los 3.630 estudiantes con desenlace conocido. De ellos, 1.421 abandonaron la carrera y 2.209 se titularon. Los 794 que seguían matriculados quedaron fuera de esta comparación porque su desenlace aún estaba pendiente. A los registros seleccionados se les agregó la columna `desercion`, con valor 1 para abandono y 0 para titulación.

### 4.2 Tipos de variables

El puntaje de admisión y la nota promedio del primer semestre son variables cuantitativas y se expresan en escalas de 0 a 200 y de 0 a 20, respectivamente. El número de asignaturas aprobadas es un conteo, mientras que la edad al ingreso se registra en años enteros. El estado de pago de los aranceles es una variable categórica que permite comparar dos grupos: estudiantes con sus pagos al día y estudiantes con pagos atrasados.

### 4.3 Calidad de los datos y simulación de valores faltantes

En el archivo original se verificó que las 4.424 filas tenían 37 campos y que no había celdas vacías ni filas exactamente duplicadas.

Para simular datos faltantes completamente al azar (MCAR), se ocultaron 436 puntajes de admisión y 436 notas del primer semestre, aproximadamente el 12 % de cada variable. La selección se realizó al azar con una semilla fija (42), lo que permite reproducirla. Los valores originales se conservaron en un archivo separado.

Después de la simulación quedaron 3.194 valores observados en cada una de esas dos variables. Sus medias se calcularon con los valores disponibles. Para la edad al ingreso y la proporción de abandono se utilizaron los 3.630 estudiantes, ya que ambas variables conservaron todos sus registros.

Los datos y sus definiciones se pueden consultar en el [archivo original](../data/raw/cs-training.csv) y en el [diccionario de variables](../docs/diccionario_variables.md).

## 5. Análisis exploratorio de datos

### 5.1 Distribución de los estudiantes según su estado académico

**Tabla 1**

*Estado académico de los 4.424 estudiantes*

| Estado académico | Número de estudiantes | Porcentaje del total |
|---|---:|---:|
| Graduados (`Graduate`) | 2.209 | 49,9 % |
| Abandonaron sus estudios (`Dropout`) | 1.421 | 32,1 % |
| Continúan matriculados (`Enrolled`) | 794 | 17,9 % |
| **Total** | **4.424** | **100 %** |

*Nota.* Frecuencias y porcentajes calculados por el equipo a partir de la variable `Target` del conjunto de datos de Realinho et al. (2021). Los porcentajes se redondearon a un decimal.

De los 4.424 estudiantes de la Tabla 1, 1.421 abandonaron la carrera (32,1 %). Para comparar el abandono con la titulación, se excluyeron los 794 estudiantes que seguían matriculados, pues su desenlace aún estaba pendiente. La muestra de análisis quedó formada por 3.630 estudiantes: 2.209 se graduaron (60,9 %, código 0) y 1.421 abandonaron (39,1 %, código 1). El porcentaje de abandono pasa de 32,1 % a 39,1 % porque los mismos 1.421 casos se calculan sobre un grupo más pequeño. El panel (a) de la [Figura A1](#anexo-a) muestra esta distribución.

### 5.2 Abandono según las asignaturas aprobadas en el primer semestre

**Tabla 2**

*Porcentaje de abandono según el número de asignaturas aprobadas en el primer semestre*

| Asignaturas aprobadas | Estudiantes graduados | Estudiantes que abandonaron | Porcentaje de abandono |
|---|---:|---:|---:|
| 0 a 3 | 121 | 914 | 88,3 % |
| 4 a 5 | 515 | 303 | 37,0 % |
| 6 o más | 1.573 | 204 | 11,5 % |
| **Total** | **2.209** | **1.421** | **39,1 %** |

*Nota.* Elaboración propia a partir de los [datos procesados del proyecto](../data/processed/estudiantes_mcar.csv), basados en Realinho et al. (2021). En cada fila, el porcentaje de abandono se calculó dividiendo el número de estudiantes que abandonaron por la suma de quienes se graduaron y quienes abandonaron.

El porcentaje de abandono disminuyó a medida que aumentó el número de asignaturas aprobadas. Entre quienes aprobaron hasta tres, casi nueve de cada diez abandonaron la carrera (88,3 %). En el tramo de cuatro a cinco, el porcentaje fue cercano al del conjunto analizado (37,0 % frente a 39,1 %). Entre quienes aprobaron seis o más, bajó al 11,5 %. Esta asociación sugiere que revisar el avance académico al cierre del primer semestre podría ayudar a identificar a estudiantes que requieran apoyo.

El gráfico del [Anexo B](#anexo-b) permite apreciar la diferencia dentro del tramo de cuatro a cinco asignaturas: el abandono fue del 55 % entre quienes aprobaron cuatro y del 27 % entre quienes aprobaron cinco.

La correlación de Spearman entre el número de asignaturas aprobadas en el primer semestre y el abandono fue de −0,616. Para este cálculo, el abandono se codificó como 1 y la titulación como 0. El signo negativo coincide con el patrón de la Tabla 2: entre quienes aprobaron más asignaturas se observó una menor proporción de abandono.

### 5.3 Edad al ingreso, puntaje de admisión y rendimiento del primer semestre

**Tabla 3**

*Medidas descriptivas de tres variables numéricas en estudiantes con desenlace conocido*

| Variable | Valores observados | Media | Mediana | Desviación estándar |
|---|---:|---:|---:|---:|
| Edad al ingreso (años) | 3.630 | 23,46 | 20,00 | 7,83 |
| Puntaje de admisión (0–200) | 3.194 | 127,18 | 126,50 | 14,59 |
| Nota promedio del primer semestre (0–20) | 3.194 | 10,61 | 12,40 | 5,01 |

*Nota.* Elaboración propia a partir de los datos de Realinho et al. (2021). Para cada variable se utilizaron los valores disponibles después de la simulación de datos faltantes.

La mitad de los estudiantes tenía 20 años o menos al ingresar. La presencia de estudiantes de mayor edad elevó la media a 23,46 años, por lo que la mediana describe mejor la edad central del grupo (Maidana, 2026b). En el puntaje de admisión, la media y la mediana fueron cercanas. En la nota del primer semestre ocurrió lo contrario que con la edad: la media quedó por debajo de la mediana. Entre las 3.194 notas observadas había 554 ceros, que contribuyeron a reducir el promedio.

La [Figura C1 del Anexo C](#anexo-c) muestra la distribución de las tres variables resumidas en la Tabla 3.

### 5.4 Variables binarias y correlaciones de Spearman

**Tabla 4**

*Porcentaje de abandono según variables binarias en estudiantes con desenlace conocido*

| Variable (= 1) | % del total | % de abandono si = 1 | % de abandono si = 0 |
|---|---:|---:|---:|
| Aranceles al día | 86,6 | 30,7 | 94,0 |
| Becado | 26,7 | 13,8 | 48,4 |
| Deudor | 11,4 | 75,5 | 34,5 |
| Hombre | 34,4 | 56,1 | 30,2 |

*Nota.* Elaboración propia a partir de los datos de Realinho et al. (2021). El porcentaje de abandono se calculó sobre el total de estudiantes de cada categoría (n = 3.630).

Las mayores diferencias se observaron en los aranceles (94,0 %), en la deuda (75,5 % frente a 34,5 %) y en la beca: entre los becados abandonó el 13,8 %, frente al 48,4 % de los demás. Entre los hombres abandonó el 56,1 %, frente al 30,2 % de las mujeres.

La [Figura D1 del Anexo D](#anexo-d) muestra cómo varió el abandono según la edad al ingreso y el puntaje de admisión. Entre quienes ingresaron con 17 a 19 años, abandonó el 25,2 %. La proporción más alta se observó en el tramo de 25 a 34 años (67,1 %) y llegó al 60,9 % entre quienes ingresaron con 35 años o más. Al agrupar a los estudiantes por puntaje de admisión, el abandono fue del 48,8 % en el cuartil de menor puntaje y del 34,4 % en el de mayor puntaje, una diferencia de 14,4 puntos porcentuales.

La [Figura E1 del Anexo E](#anexo-e) muestra las correlaciones de Spearman entre 14 variables numéricas. La asociación entre el número de asignaturas aprobadas en el primer y el segundo semestre fue de 0,91. Esto indica que quienes aprobaron más asignaturas en el primer semestre tendieron también a aprobar más en el segundo. Las notas de ambos semestres mostraron un patrón similar (0,79).

Por separado, se calculó la correlación de cada variable con el abandono, codificado como 1 para quienes abandonaron y 0 para quienes se graduaron. Las asociaciones más marcadas correspondieron al número de asignaturas aprobadas en el segundo semestre (−0,67) y en el primero (−0,62). El signo negativo indica que el abandono fue menos frecuente entre quienes aprobaron más asignaturas. La asociación fue positiva para la edad al ingreso (0,32) y débil para el puntaje de admisión (−0,13).

## 6. Estimación puntual e intervalos de confianza

Para estimar la edad media al ingreso, el puntaje medio de admisión y la nota media del primer semestre, se calculó un intervalo de confianza del 95 % para cada media mediante la distribución t de Student. Se eligió este método porque la desviación estándar poblacional es desconocida y se estima a partir de los datos disponibles (Maidana, 2026a). El teorema del límite central respalda el método aun cuando las variables son asimétricas. Para la proporción de abandono se utilizó la aproximación normal de Wald, válida porque tanto *n*p̂ como *n*(1 − p̂) superan 10.

**Tabla 5**

*Estimaciones puntuales e intervalos de confianza del 95 % para estudiantes con desenlace conocido*

| Variable | Valores observados | Estimación | IC del 95 % |
|---|---:|---:|---:|
| Edad al ingreso (años) | 3.630 | 23,46 | 23,21 a 23,72 |
| Puntaje de admisión (0–200) | 3.194 | 127,18 | 126,67 a 127,68 |
| Nota del primer semestre (0–20) | 3.194 | 10,61 | 10,43 a 10,78 |
| Proporción de abandono | 3.630 | 0,3915 | 0,3756 a 0,4073 |

*Nota.* Cálculos del equipo a partir de los datos de Realinho et al. (2021). Para el puntaje de admisión y la nota del primer semestre se utilizaron los casos que conservaron un valor observado después de simular los datos faltantes. Para la proporción se usó el método de Wald.

La edad media estimada fue de 23,46 años. El intervalo entre 23,21 y 23,72 años expresa la incertidumbre sobre ese promedio. Las edades individuales presentaron una dispersión mayor, con una desviación estándar de 7,83 años (Tabla 3). Los resultados corresponden a estudiantes de una institución portuguesa con desenlace académico conocido, lo que limita su generalización a otras instituciones y a quienes aún seguían matriculados.

La proporción de abandono estimada fue de 0,3915, con un intervalo del 95 % entre 0,3756 y 0,4073: con ese nivel de confianza, entre el 37,6 % y el 40,7 % de los estudiantes con desenlace conocido abandona.Si se repitiera el muestreo muchas veces bajo los mismos supuestos y se construyera un intervalo cada vez, aproximadamente el 95 % de esos intervalos contendría la proporción poblacional de abandono (Maidana, 2026a).

**Limitaciones de las estimaciones.**

- *Edad.* El intervalo es estrecho, pero la distribución es muy asimétrica (media 23,5 y mediana 20,0), por lo que el promedio no representa bien al estudiante típico.
- *Nota del primer semestre.* Se registraron 554 notas con valor cero. Al excluirlas, la media sube a 12,83 (IC del 95 %: 12,78 a 12,88; n = 2.640). La media de 10,61 incluye todos los valores observados y la de 12,83 describe únicamente las notas mayores que cero.
- *Qué cubren los intervalos.* Cuantifican el error de muestreo, no los sesgos de selección: los datos vienen de una sola institución y excluyen a quienes seguían matriculados. Por eso la proporción de 39,1 % no es la tasa de abandono de toda la cohorte.

## 7. Pruebas de hipótesis

### 7.1 ¿Difiere el puntaje de admisión entre quienes abandonaron y quienes se titularon?

Se comparó el puntaje promedio de admisión de quienes abandonaron y quienes se titularon mediante la prueba bilateral de Welch (1947), que permite comparar las medias de dos grupos independientes con varianzas distintas. Se utilizó una prueba bilateral porque interesaba detectar una diferencia en cualquiera de las dos direcciones.

- **Hipótesis nula (H₀).** El puntaje medio de admisión es igual en ambos grupos.
- **Hipótesis alternativa (H₁).** El puntaje medio de admisión difiere entre los grupos.

Se fijó un nivel de significancia de 0,05 para limitar al 5 % la probabilidad de rechazar la hipótesis nula cuando es verdadera, bajo los supuestos de la prueba. Se eligió este valor convencional porque el estudio es exploratorio: un falso positivo no tiene un costo alto y solo orienta las fases siguientes. Cada estudiante aportó una observación y pertenecía a un solo grupo. Ambos grupos contaban con más de 1.000 puntajes observados y presentaban una asimetría moderada. La prueba de Levene aportó evidencia de varianzas distintas (p = 0,0009), lo que respalda el uso de Welch, que estima la variabilidad de cada grupo por separado.

El puntaje promedio fue de 124,88 entre quienes abandonaron (n = 1.255) y de 128,66 entre quienes se titularon (n = 1.939). La diferencia estimada fue de −3,79 puntos al restar el promedio de quienes se titularon al de quienes abandonaron (IC del 95 %: −4,84 a −2,74). La prueba de Welch permitió rechazar la hipótesis nula (t = −7,10; p < 0,001).

En promedio, quienes abandonaron ingresaron con cerca de cuatro puntos menos. La magnitud de la diferencia fue pequeña (d de Cohen = −0,26), por lo que conviene interpretar el puntaje de admisión junto con otros antecedentes del estudiante.

En el panel (a) de la [Figura F1 del Anexo F](#anexo-f) se observa que los puntajes de ambos grupos se superponen ampliamente, aunque el promedio es algo mayor entre quienes se titularon.

### 7.2 ¿Existe una relación entre el pago de aranceles y el abandono?

Se aplicó una prueba de chi-cuadrado de independencia porque ambas variables son categóricas: el estado de pago del arancel (al día o atrasado) y el desenlace académico (abandono o titulación).

- **Hipótesis nula (H₀).** El estado de pago del arancel y el desenlace académico son independientes.
- **Hipótesis alternativa (H₁).** Existe una asociación entre el estado de pago del arancel y el desenlace académico.

Se mantuvo el nivel de significancia de 0,05 definido en la sección 7.1. Cada estudiante se contabilizó una sola vez. La frecuencia esperada más baja bajo la hipótesis nula fue de aproximadamente 190 estudiantes, por encima del mínimo de 5 considerado para aplicar la prueba.

**Tabla 6**

*Desenlace académico según el estado de pago del arancel*

| Estado de pago | Abandonaron | Se titularon | Total | Porcentaje de abandono |
|---|---:|---:|---:|---:|
| Aranceles atrasados | 457 | 29 | 486 | 94,0 % |
| Aranceles al día | 964 | 2.180 | 3.144 | 30,7 % |

*Nota.* Elaboración propia a partir de los datos de Realinho et al. (2021). El porcentaje de abandono se calculó sobre el total de estudiantes de cada fila.

La prueba permitió rechazar la hipótesis nula (χ² = 707,0, con 1 grado de libertad, p < 0,001). El abandono alcanzó el 94,0 % entre quienes tenían aranceles atrasados y el 30,7 % entre quienes estaban al día. Como muestra el panel (b) de la [Figura F1 del Anexo F](#anexo-f), la proporción de abandono en el grupo con atrasos fue 3,07 veces la del grupo con pagos al día.

Esta asociación sugiere que sería útil explorar los antecedentes de pago al estudiar las necesidades de apoyo estudiantil. Para evaluar su utilidad como alerta temprana, primero habría que confirmar que el atraso ya estaba registrado antes de que el estudiante abandonara la carrera. Los datos observacionales tampoco permiten establecer que el atraso haya causado el abandono.

### 7.3 ¿Cuánto cambió el resultado al introducir datos faltantes?

Para evaluar la sensibilidad del resultado de la sección 7.1, se repitió la prueba de Welch con los puntajes de admisión originales de los 3.630 estudiantes con desenlace conocido. Luego se comparó esa estimación con la obtenida al usar los 3.194 puntajes disponibles después de ocultar aleatoriamente el 12 % de los valores.

Con los datos completos, quienes abandonaron la carrera obtuvieron en promedio 3,83 puntos menos que quienes se titularon (IC del 95 % para la diferencia: −4,81 a −2,85). Con los datos faltantes, quienes abandonaron obtuvieron en promedio 3,79 puntos menos que quienes se titularon (IC del 95 %: −4,84 a −2,74). En esta simulación, la estimación cambió apenas 0,04 puntos y el intervalo se amplió ligeramente. En ambos escenarios se mantuvo la misma conclusión: el puntaje promedio de admisión fue algo menor entre quienes abandonaron.

## 8. Conclusiones preliminares y próximos pasos

Entre los 3.630 estudiantes con desenlace conocido, el 39,1 % abandonó la carrera. Las diferencias más marcadas se observaron en el avance académico y el estado de pago. Entre quienes aprobaron hasta tres asignaturas en el primer semestre, el 88,3 % abandonó, frente al 11,5 % de quienes aprobaron seis o más. También se observó una mayor proporción de abandono entre quienes tenían aranceles atrasados (94,0 %) que entre quienes estaban al día (30,7 %).

El puntaje de admisión mostró una diferencia menor. Quienes abandonaron ingresaron, en promedio, con cerca de cuatro puntos menos que quienes se titularon, en una escala de 200 puntos. Al repetir la comparación antes y después de simular los datos faltantes, la diferencia estimada cambió solo 0,04 puntos. La conclusión se mantuvo en ambos escenarios.

Para la institución, un momento concreto para evaluar la necesidad de apoyo académico es el cierre del primer semestre, cuando ya se conoce cuántas asignaturas aprobó cada estudiante. Antes de incorporar el atraso en los aranceles como señal temprana, habría que verificar en qué fecha se registró y si esa información estaba disponible antes del abandono.

Estos resultados describen asociaciones observadas en una institución portuguesa y se limitan a estudiantes con desenlace conocido. Como próximo paso, proponemos repetir las comparaciones en distintas cohortes de ingreso, si se dispone de esa información, para evaluar si los patrones se mantienen antes de utilizarlos para orientar tutorías o apoyos financieros.

## Declaración de uso de inteligencia artificial

Durante el proyecto, el equipo utilizó Claude (Anthropic) para estudiar contenidos técnicos y organizar tareas, y Gemini (Google) para revisar la redacción y la coherencia del informe. También utilizó ChatGPT (OpenAI) para proponer ajustes en la redacción y presentación de tablas y figuras.

## 9. Bibliografía

Maidana, J. P. (2026a). *Intervalos de confianza: Cuantificando la incertidumbre estadística* [Apunte de cátedra en Jupyter Notebook]. Universidad Andrés Bello.

Maidana, J. P. (2026b). *Medidas de tendencia central: Media, mediana y moda* [Apunte de cátedra en Jupyter Notebook]. Universidad Andrés Bello.

Realinho, V., Machado, J., Baptista, L., & Martins, M. V. (2022). Predicting student dropout and academic success. *Data, 7*(11), Article 146. https://doi.org/10.3390/data7110146

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict students’ dropout and academic success* [Conjunto de datos]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89

Welch, B. L. (1947). The generalization of “Student’s” problem when several different population variances are involved. *Biometrika, 34*(1–2), 28–35. https://doi.org/10.1093/biomet/34.1-2.28

## Anexo A

**Figura A1. Distribución de la muestra de análisis y datos faltantes simulados**

![Dos paneles. El primero muestra 2.209 graduados y 1.421 estudiantes que abandonaron. El segundo muestra un 12 % de datos faltantes simulados en cada una de dos variables.](../sumativa-1/fig_panorama.png)

*Nota.* El panel (a) presenta a los estudiantes con desenlace conocido. El panel (b) muestra el porcentaje de valores que el equipo ocultó al azar en el puntaje de admisión y en la nota del primer semestre para simular datos faltantes. Elaboración del Grupo 6 a partir de Realinho et al. (2021).

## Anexo B

**Figura B1. Porcentaje de abandono según el número de asignaturas aprobadas en el primer semestre**

![Porcentaje de abandono para cada número de asignaturas aprobadas, de cero a ocho. La línea discontinua indica el porcentaje global de abandono del 39,1 %.](../formativa-1/fig_desercion_aprobadas.png)

*Nota.* Elaboración del Grupo 6 para la Formativa 1, a partir de los datos de Realinho et al. (2021). La línea discontinua indica el porcentaje global de abandono entre los estudiantes con desenlace conocido.

## Anexo C

**Figura C1. Distribución del puntaje de admisión, la edad al ingreso y la nota del primer semestre**

![Distribución del puntaje de admisión, la edad al ingreso y la nota del primer semestre](../sumativa-1/fig_distribuciones.png)

*Nota.* Elaboración del Grupo 6 a partir de los datos de Realinho et al. (2021). Se utilizaron los valores disponibles de cada variable después de la simulación de datos faltantes.

## Anexo D

**Figura D1. Porcentaje de abandono según la edad al ingreso y el puntaje de admisión**

![Porcentaje de abandono por tramo de edad y por cuartil del puntaje de admisión. La línea discontinua marca el 39,1 % de abandono en la muestra.](../sumativa-1/fig_bivariado.png)

*Nota.* Cada porcentaje se calculó sobre los estudiantes del grupo correspondiente. La línea discontinua indica el porcentaje de abandono entre los 3.630 estudiantes con desenlace conocido (39,1 %). Elaboración del Grupo 6 a partir de Realinho et al. (2021).

## Anexo E

**Figura E1. Matriz de correlaciones de Spearman entre 14 variables numéricas**

![Matriz de correlaciones de Spearman. La correlación entre las asignaturas aprobadas del primer y segundo semestre es 0,91.](../sumativa-1/fig_correlacion.png)

*Nota.* Cada celda muestra la correlación entre las variables indicadas en su fila y columna. Elaboración del Grupo 6 a partir de Realinho et al. (2021).

## Anexo F

**Figura F1. Puntaje de admisión por desenlace académico y porcentaje de abandono según el estado de pago de los aranceles**

![El panel (a) compara la distribución de los puntajes de admisión entre titulados y estudiantes que abandonaron. El panel (b) muestra un 30,7 % de abandono con aranceles al día y un 94,0 % con aranceles atrasados.](../sumativa-1/fig_hipotesis.png)

*Nota.* En el panel (a), el rombo indica el puntaje medio de cada grupo y la línea dentro de cada caja indica la mediana. En el panel (b), la línea discontinua indica el porcentaje de abandono en la muestra con desenlace conocido (39,1 %). Elaboración del Grupo 6 a partir de Realinho et al. (2021).
