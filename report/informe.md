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

### 4.1 Fuente y unidad de análisis

Se utilizó el conjunto de datos *Predict Students’ Dropout and Academic Success*, publicado por Realinho et al. (2021) en el UCI Machine Learning Repository. Cada fila corresponde a un estudiante. El archivo contiene 37 columnas: 36 variables que describen al estudiante o su contexto y una variable de resultado, `Target`, que registra su estado académico en tres categorías: abandono (`Dropout`), matrícula vigente (`Enrolled`) y graduación (`Graduate`).

### 4.2 Tipos de variables

La edad al ingreso (`Age at enrollment`) y el número de asignaturas aprobadas en el primer semestre (`Curricular units 1st sem (approved)`) son variables cuantitativas discretas. La calificación de admisión (`Admission grade`) es una variable cuantitativa que admite decimales. En cambio, la carrera (`Course`) es categórica: aunque el archivo la representa con números, cada código identifica una carrera. Para resumirla corresponde calcular frecuencias por categoría.

### 4.3 Revisión inicial de calidad

Se revisó el archivo original, codificado en UTF-8 y separado por punto y coma. Los 4.424 registros tienen 37 campos cada uno. En esta revisión se encontraron 0 celdas vacías y 0 filas exactamente duplicadas. La variable `Target` contiene las tres categorías descritas en la documentación. Estos controles permiten utilizar los 4.424 registros para calcular la distribución inicial del estado académico que se presenta en la sección 5.

Documentación: [descripción del conjunto de datos](../data/README.md) y [archivo CSV original](../data/raw/cs-training.csv).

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

Al momento de la observación, cerca de la mitad de los estudiantes se había graduado (49,9 %) y aproximadamente uno de cada tres había abandonado sus estudios (32,1 %). El 17,9 % seguía matriculado. Como el resultado final de este último grupo aún se desconoce, el porcentaje de abandono describe la situación observada hasta ese momento.

## 9. Bibliografía

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict students’ dropout and academic success* [Conjunto de datos]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89
