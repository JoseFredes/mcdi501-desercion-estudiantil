# Resultados validados de la Sumativa 2 (entrada para la Sumativa 3)

Generado por `sumativa-2/Sumativa2_Validacion_Remuestreo.ipynb` (semilla 42, B = 10.000, R = 20.000). Las tablas completas, sin redondear, están en `sumativa-2/resultados/*.csv`. Población: 3.630 estudiantes con desenlace conocido (1.421 abandonos y 2.209 titulados), con 12 % de faltantes MCAR en el puntaje de admisión y en la nota del primer semestre.

## 1. Parámetros validados con bootstrap (B = 10.000)

| Parámetro | Estimación | IC clásico | IC percentil | IC BCa |
|---|---|---|---|---|
| Edad media | 23,461 | [23,206; 23,716] | [23,210; 23,723] | [23,212; 23,724] |
| Admisión media | 127,175 | [126,669; 127,682] | [126,662; 127,669] | [126,655; 127,661] |
| Nota 1.er sem. media | 10,607 | [10,433; 10,781] | [10,431; 10,778] | [10,429; 10,776] |
| Proporción de abandono | 0,391 | [0,376; 0,407] | [0,376; 0,407] | [0,376; 0,407] |
| Dif. medias admisión | -3,789 | [-4,836; -2,743] | [-4,820; -2,757] | [-4,813; -2,749] |
| RR aranceles atrasados | 3,067 | [2,896; 3,247] | [2,899; 3,249] | [2,896; 3,245] |

Los tres tipos de intervalo coinciden: el mayor desplazamiento entre el IC clásico y el bootstrap es de 0,08 errores estándar. Los intervalos clásicos de la S1 se pueden usar sin cambios.

## 2. Pruebas de hipótesis validadas por permutación (B = 10.000)

| Prueba | Estadístico | p paramétrico | p permutación | p Fisher |
|---|---|---|---|---|
| Welch (admisión) | -7,10 | 1,63e-12 | 1,00e-04 | — |
| χ² aranceles | 706,96 | 9,19e-156 | 1,00e-04 | 9,27e-168 |
| MCAR admisión | 0,19 | 0,6622 | 0,6387 | 0,6382 |
| MCAR nota 1.er sem. | 0,51 | 0,4754 | 0,4609 | 0,4641 |

El p de permutación mínimo posible es 1/10.001 = 1,00e-04; no es un valor exacto sino una cota. Con las verificaciones MCAR, el p de permutación y el de Fisher coinciden entre sí y con el paramétrico (Yates), que es algo más conservador.

## 3. Correlaciones de Spearman con IC bootstrap

| Par | ρ | IC percentil | CV | Mismo signo | Veredicto |
|---|---|---|---|---|---|
| Aprobadas 1.er sem. – abandono | -0,616 | [-0,640; -0,593] | 2,0 % | 100,0 % | Robusta |
| Edad – abandono | 0,315 | [0,284; 0,345] | 5,0 % | 100,0 % | Robusta |
| Admisión – abandono | -0,130 | [-0,165; -0,094] | 13,7 % | 100,0 % | Estable, pero débil (menor que 0,2 en valor absoluto) |
| Aprobadas 1.er – 2.º sem. | 0,909 | [0,899; 0,917] | 0,5 % | 100,0 % | Robusta |
| Inflación – abandono | 0,025 | [-0,007; 0,058] | 65,6 % | 93,9 % | Inestable (el IC incluye 0) |

## 4. Observaciones y casos influyentes

- **Estudiantes de 35 años o más (n = 389):** elevan la edad media de 21,21 a 23,46 (la mediana es 20).
- **29 titulados con aranceles atrasados:** si esa celda se duplicara, el riesgo relativo bajaría de 3,07 a 2,89.
- **554 notas iguales a 0 en el primer semestre:** significan «sin nota»; sin ellas la media sube de 10,61 a 12,83.
- **152 estudiantes sin asignaturas inscritas en ambos semestres:** abandonan el 50,7 %.
- **`Application order` = 0** en 1 registro, distinto de lo que documenta UCI.

## 5. Monte Carlo (cohorte de 400 estudiantes, R = 20.000)

- Los dos modelos dan la misma tasa esperada: 39,17 % (A) y 39,12 % (B), con un error estándar de Monte Carlo de 0,018 puntos.
- El 95 % de las cohortes queda entre 34,25 % y 44,25 % (A), y entre 34,0 % y 44,0 % (B). Solo el 45 % de las cohortes cae dentro del IC de la S1.
- El 92 % de la varianza (modelo A) se debe al azar de la cohorte y no a la incertidumbre de los parámetros.
- P(tasa ≥ 45 %) = 1,5 % (A) y 1,2 % (B); P(tasa ≥ 43 %) = 7,5 % (A).
- El tramo de 0 a 3 asignaturas aprobadas aporta el 64 % de los abandonos. El parámetro más influyente es la tasa de abandono de quienes están al día.
- Cada punto porcentual de estudiantes con atraso suma unos 0,63 puntos a la tasa. Si una fracción f = 0,2 del tramo de 0 a 3 pasara al de 4 a 5, la tasa esperada bajaría a 36,2 % (límite optimista y no causal).

## 6. Síntesis de robustez

| Hallazgo | Evidencia | Veredicto |
|---|---|---|
| Proporción de abandono (39,1 %) | IC clásico, percentil y BCa coinciden; jackknife sin sesgo; el MC da 39,2 % | Robusto |
| Puntaje medio de admisión (127,2) | IC estables entre métodos; sin atípicos relevantes (58 de 3.194) | Robusto |
| Edad media (23,46) | IC estable, pero la media la arrastran los 389 estudiantes de 35+: sin ellos 21,21; mediana 20 | Robusto con matices |
| Nota media del 1.er semestre (10,61) | 554 ceros equivalen a «sin nota»: sin ellos 12,83; Spearman con el abandono pasa de -0,52 a -0,34 | Requiere cautela |
| Diferencia de admisión (−3,79) | Rechazo con Welch, sin atípicos, Yuen, Mann-Whitney y permutación; efecto pequeño (d = -0,26); el MNAR sesga +0,53 | Robusto con matices |
| Riesgo relativo de aranceles (3,07) | p de permutación mínimo y Fisher coinciden; con la celda de 29 duplicada baja a 2,89; sin 35+ sube a 3,21; asociación, no causa | Robusto con matices |
| Correlaciones (aprobadas, edad, aprobadas 1.º–2.º) | Tres de cinco son robustas (CV menor que 5 %); admisión estable pero débil | Robusto |
| Correlación inflación–abandono (0,025) | IC con 0; solo 94 % de remuestras con el mismo signo | Requiere cautela |
| Variabilidad de cohortes (Monte Carlo) | El 95 % de las cohortes de 400 queda entre 34,25 % y 44,25 %; solo 45 % cae dentro del IC de la S1 | Robusto con matices |
| Imputación de faltantes | MCAR no sesga; MNAR sesga la media en +1,39 puntos | Requiere cautela |

## 7. Recomendaciones para la Sumativa 3

1. **Predictores:** priorizar las asignaturas aprobadas del 1.er y 2.º semestre, la edad y el estado de los aranceles. El puntaje de admisión es un predictor débil (ρ = -0,13) y las variables macroeconómicas no aportan (la inflación es inestable).
2. **Colinealidad:** las asignaturas aprobadas del 1.er y 2.º semestre se correlacionan en 0,91; usar regularización o una sola de ellas.
3. **Nota igual a 0:** codificarla como «sin nota», con un indicador aparte, y no como una calificación.
4. **Imputación:** evaluarla contra los valores originales guardados bajo MAR y MNAR, no solo MCAR; con MNAR el sesgo de la media de admisión llega a +1,39 puntos.
5. **Incertidumbre de las métricas:** reportar intervalos bootstrap de las métricas de los modelos y usar validación cruzada estratificada.
6. **Potencia e interpretación:** la potencia es baja en subgrupos pequeños (con 50 por grupo es de 25 % para un efecto de d = 0,26; una carrera tiene solo 9 estudiantes). Los hallazgos son asociaciones, no efectos causales; en particular, el atraso en los aranceles puede ser consecuencia del abandono.
