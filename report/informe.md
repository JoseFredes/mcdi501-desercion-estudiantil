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

La deserción estudiantil plantea un desafío para las instituciones de educación superior: identificar en qué momento de la trayectoria académica puede ser útil ofrecer apoyo a sus estudiantes. Un primer paso es conocer cuántos abandonaron sus estudios y examinar si sus antecedentes o su desempeño académico presentan diferencias respecto de quienes se graduaron o continúan matriculados.

Este proyecto analiza los registros de 4.424 estudiantes de pregrado de una institución de educación superior de Portugal (Realinho et al., 2021). El conjunto de datos reúne antecedentes disponibles al ingreso, como la edad y la calificación de admisión, junto con información sobre el desempeño durante los dos primeros semestres. Esto permite distinguir las características que la institución podía observar al momento de la matrícula de aquellas que solo pudo conocer una vez iniciados los estudios.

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

Como muestra la Tabla 1, 1.421 de los 4.424 estudiantes abandonaron la carrera (32,1 %). Para comparar el abandono con la titulación se consideraron los 3.630 estudiantes con desenlace conocido, ya que los otros 794 seguían matriculados. En este grupo, los mismos 1.421 casos de abandono representan el 39,1 %. Esta es la proporción de referencia para los análisis siguientes.

## 9. Bibliografía

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict students’ dropout and academic success* [Conjunto de datos]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89
