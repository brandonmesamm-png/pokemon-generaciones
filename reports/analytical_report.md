---
title: "Informe analítico: evolución de las estadísticas base de los Pokémon por generación"
---

# Informe analítico: evolución de las estadísticas base de los Pokémon por generación

| | |
|---|---|
| **Proyecto** | Pokémon por generaciones |
| **Aprendiz** | Brandon Maldonado Mesa |
| **Programa y ficha** | Tecnólogo en Análisis y Desarrollo de Software, ficha 3169901 |
| **Evidencia** | GA1-220501094-01-AA1-EV09 — Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial |
| **Fecha** | 1 de diciembre de 2026 |
| **Notebook de soporte** | `notebooks/analytical_report.ipynb` |

---

## 1. Resumen ejecutivo

**Pregunta.** ¿Cómo han cambiado las estadísticas base promedio de los Pokémon (HP, ataque, defensa, ataque especial, defensa especial y velocidad) entre generaciones, y cuál de ellas ha tenido el mayor cambio?

**Respuesta.** Las seis estadísticas subieron entre la generación 1 y la 9, y el total promedio pasó de 407,6 a 457,4 puntos (+49,7, +12,2 %). La que más cambió es el **ataque**: con la medida recomendada, los Pokémon de las generaciones 7 a 9 tienen 11,5 puntos más que los de las generaciones 1 a 3 (d de Cohen = 0,39), y es también la que más sube por generación (+1,63 puntos). **HP** solo es la primera si se comparan únicamente la generación 1 y la 9 (+13,2 puntos, +20,5 %).

**Hallazgos principales.** El aumento no se debe a los legendarios y míticos: sin ellos se mantiene el 87,5 % del aumento del total. Proviene de que cada generación nueva tiene más Pokémon con total entre 500 y 599 (de 19,9 % en la generación 1 a 42,5 % en la 9). Las diferencias entre la primera y la última generación son estadísticamente significativas para HP, ataque y total.

**Recomendaciones.** Comparar Pokémon de distintas generaciones con la mediana y sin legendarios; al armar equipos competitivos, revisar primero las generaciones 8 y 9, que tienen más Pokémon entre 500 y 599 puntos; y medir el cambio con más de una medida y validarlo con una segunda fuente.

## 2. Contexto y pregunta analítica

**Problema.** Los videojuegos de Pokémon han publicado nueve generaciones desde 1996, y cada una agrega entre 72 y 156 especies nuevas. Jugadores y diseñadores discuten si los Pokémon nuevos son más poderosos que los antiguos (un fenómeno conocido como *power creep*), pero rara vez con datos. Responder esa duda con evidencia, y no con la intuición, es el punto de partida del pensamiento analítico orientado a datos (Provost & Fawcett, 2013).

**Propósito.** Medir si las estadísticas base promedio cambiaron entre generaciones y cuál cambió más, para orientar a jugadores que arman equipos competitivos y a diseñadores interesados en el equilibrio entre versiones.

**Tipo de análisis.** Siguiendo la fase de comprensión del negocio de CRISP-DM (Chapman et al., 2000), el análisis es descriptivo, con un complemento diagnóstico: se revisa si el cambio se explica por los legendarios y míticos o por el diseño de los Pokémon comunes.

**Subpreguntas.**

| # | Subpregunta |
|---|---|
| SP1 | ¿Cómo varía el promedio de cada estadística base y del total entre las generaciones 1 y 9? |
| SP2 | ¿Qué estadística tuvo el mayor cambio, medido como diferencia entre la generación 1 y la 9 y como tendencia por generación? |
| SP3 | ¿El cambio se mantiene al excluir a los legendarios y míticos? |
| SP4 | ¿Cómo cambia la distribución del total dentro de cada generación? |
| SP5 | ¿Las dos estadísticas que más cambian (HP y ataque) están más relacionadas entre sí que con las demás? |

## 3. Datos

### 3.1 Fuente y confiabilidad

El dataset se descargó de PokéAPI (PokéAPI, s. f.), una API abierta y comunitaria con datos de los juegos, mediante el script `scripts/descargar_pokeapi.py`. El archivo original (`data/raw/pokemon_pokeapi.csv`) contiene 1025 Pokémon, uno por especie, de las generaciones 1 a 9. En la EV03 se evaluó la fuente: es gratuita, su código tiene licencia BSD-3-Clause y sus datos son prácticamente inmutables. El diagnóstico de calidad (EV05) confirmó que el número de Pokémon por generación coincide con la referencia oficial en las nueve generaciones.

### 3.2 Diccionario de datos

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|
| `id` | Número de la Pokédex nacional | `int16` | Cualitativa nominal (identificador) | — |
| `nombre` | Nombre en inglés | `str` | Cualitativa nominal | — |
| `generacion` | Generación en la que apareció (1-9) | `int8` | Cualitativa ordinal | generación |
| `tipo_1`, `tipo_2` | Tipos principal y secundario (18 posibles) | `category` | Cualitativa nominal | — |
| `legendario`, `mitico` | Indicadores de legendario y mítico | `bool` | Cualitativa nominal dicotómica | — |
| `hp`, `ataque`, `defensa`, `ataque_especial`, `defensa_especial`, `velocidad` | Seis estadísticas base | `int16` | Cuantitativa discreta | puntos |
| `total` | Suma de las seis estadísticas | `int16` | Cuantitativa discreta | puntos |
| `especial` | Legendario o mítico (derivada) | `bool` | Cualitativa nominal dicotómica | — |
| `doble_tipo` | Tiene dos tipos (derivada) | `bool` | Cualitativa nominal dicotómica | — |
| `categoria_poder` | Rango del total: bajo (<300), medio (300-399), alto (400-499), muy alto (500-599), élite (600+) | `category` ordenada | Cualitativa ordinal | — |

### 3.3 Preparación y limpieza (EV05 a EV07)

- **Diagnóstico (EV05):** sin duplicados, sin valores fuera de rango y sin inconsistencias; el único nulo es `tipo_2` (499 Pokémon de un solo tipo), que se conservó porque tiene significado.
- **Preparación (EV07):** ajuste de tipos de dato, columnas derivadas (`especial`, `doble_tipo`, `categoria_poder`), formato largo con `melt` y validaciones con `assert`. Resultado: `data/processed/pokemon_clean.csv`, con 1025 filas y 17 columnas.
- **Esta actividad:** se cargó el dataset procesado, se validaron forma, tipos y reglas de consistencia frente al diccionario, y se decidió conservar los atípicos (son valores reales del juego) y medir su efecto.

## 4. Metodología

- **Herramientas:** Python 3, Pandas (McKinney, 2010, 2022) (carga, `describe`, `value_counts`, `groupby`, `agg`, `pivot_table`, `crosstab`, `corr`), NumPy (Harris et al., 2020) (pendiente lineal con `polyfit` y prueba de permutación) y Matplotlib (Hunter, 2007) (diez figuras guardadas en `reports/figures/`), en Jupyter.
- **Medidas:** media, mediana, desviación estándar, cuartiles, rango, coeficiente de variación, frecuencias absolutas y relativas, correlación de Pearson y regla del rango intercuartílico para atípicos.
- **Cambio de una estadística:** se midió de tres formas: la diferencia entre los promedios de la generación 1 y la 9, la pendiente de la recta ajustada a los nueve promedios y el tamaño del efecto (d de Cohen) entre las generaciones 1-3 y 7-9. Se recomienda la tercera porque usa 690 Pokémon con el mismo peso y expresa el cambio en desviaciones estándar, comparable entre estadísticas.
- **Prueba de hipótesis:** prueba de permutación de dos colas (10 000 permutaciones, semilla 42) para la diferencia de medias entre las generaciones 1 y 9.
- **Elección de gráficas (EV08):** histograma para el total (cuantitativa), barras para la categoría de poder (ordinal), líneas para los promedios por generación (orden), boxplot para el total por generación (cuantitativa por categoría), barras apiladas para la composición, mapa de calor y dispersión para la relación entre cuantitativas.
- **Uso de inteligencia artificial:** se usó Claude (Anthropic, 2026) como asistente para proponer las subpreguntas, el diccionario de datos, el código del notebook, las figuras y un primer borrador de este informe a partir de las salidas reales del notebook. Cada cifra se contrastó con las salidas del notebook ejecutado de principio a fin. Los prompts, las técnicas aplicadas y las verificaciones están registrados en la bitácora [`prompts.md`](../prompts.md).

## 5. Resultados

### 5.1 Análisis univariado

| Estadística | Media | Mediana | Desv. estándar | Mínimo | Máximo |
|---|---|---|---|---|---|
| HP | 70,2 | 68 | 26,6 | 1 | 255 |
| Ataque | 77,5 | 75 | 29,8 | 5 | 181 |
| Defensa | 72,5 | 70 | 29,3 | 5 | 230 |
| Ataque especial | 70,1 | 65 | 29,7 | 10 | 173 |
| Defensa especial | 70,2 | 67 | 26,6 | 20 | 230 |
| Velocidad | 67,2 | 65 | 28,7 | 5 | 200 |
| Total | 427,7 | 450 | 112,8 | 175 | 720 |

El ataque es la estadística con el promedio más alto y la velocidad la más baja. En las seis estadísticas la media supera a la mediana, lo que indica una cola de valores altos; por eso los promedios por generación se contrastan con la mediana.

![Figura 1. Distribución del total de estadísticas base](figures/total_stats_histogram.png)

**Figura 1.** El total tiene varias concentraciones: entre 300 y 325 puntos (sobre todo Pokémon en su primera etapa), entre 475 y 525 (etapas finales) y entre 600 y 625 (muchos legendarios). Por esa forma, el promedio de una generación depende de cuántos Pokémon de cada etapa incluya.

Las generaciones tienen tamaños muy distintos (de 72 Pokémon en la 6 a 156 en la 5). Los legendarios y míticos son 94 (9,2 %) y el 48,7 % de los Pokémon tiene un solo tipo.

![Figura 2. Pokémon por categoría de poder](figures/power_category_bars.png)

**Figura 2.** La categoría más frecuente es «alto» (400-499, 32,1 %); la élite (600+) es apenas el 5,9 %.

### 5.2 Análisis bivariado

**SP1. Evolución de los promedios.**

| Generación | Pokémon | HP | Ataque | Defensa | At. esp. | Def. esp. | Velocidad | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | 151 | 64,2 | 72,9 | 68,2 | 67,1 | 66,1 | 69,1 | 407,6 |
| 2 | 100 | 71,0 | 68,3 | 69,7 | 64,5 | 72,3 | 61,4 | 407,2 |
| 3 | 135 | 65,7 | 73,1 | 69,0 | 67,9 | 66,5 | 61,6 | 403,7 |
| 4 | 107 | 73,1 | 80,2 | 75,1 | 73,3 | 74,4 | 69,5 | 445,6 |
| 5 | 156 | 70,3 | 81,0 | 71,2 | 69,2 | 67,3 | 66,6 | 425,8 |
| 6 | 72 | 68,9 | 72,5 | 75,1 | 72,5 | 74,6 | 65,7 | 429,3 |
| 7 | 88 | 71,0 | 84,8 | 78,7 | 75,0 | 74,6 | 65,4 | 449,4 |
| 8 | 96 | 72,8 | 82,9 | 73,3 | 71,6 | 69,6 | 68,9 | 439,2 |
| 9 | 120 | 77,4 | 82,4 | 76,8 | 72,9 | 72,5 | 75,4 | 457,4 |

![Figura 3. Evolución de las estadísticas base promedio por generación](figures/stats_by_generation_lines.png)

**Figura 3.** Las seis estadísticas terminan más altas en la generación 9, pero no suben de forma continua. El total se mantiene cerca de 404-408 puntos en las generaciones 1 a 3, salta a 445,6 en la 4 y alcanza su máximo, 457,4, en la 9.

**SP2. Estadística con mayor cambio.**

| Estadística | Gen. 1 | Gen. 9 | Cambio | Cambio % | Pendiente por gen. |
|---|---|---|---|---|---|
| HP | 64,21 | 77,39 | +13,18 | +20,5 % | +1,08 |
| Ataque | 72,91 | 82,42 | +9,51 | +13,0 % | +1,63 |
| Defensa | 68,23 | 76,78 | +8,56 | +12,5 % | +1,07 |
| Defensa especial | 66,09 | 72,47 | +6,39 | +9,7 % | +0,56 |
| Velocidad | 69,07 | 75,45 | +6,38 | +9,2 % | +0,86 |
| Ataque especial | 67,14 | 72,87 | +5,73 | +8,5 % | +0,96 |
| Total | 407,64 | 457,39 | +49,75 | +12,2 % | +6,17 |

![Figura 4. Cambio de cada estadística según dos medidas](figures/stat_change_bars.png)

**Figura 4.** HP gana en la comparación entre extremos, y la mediana lo confirma (de 60 a 77 puntos, +17). El ataque gana en la tendencia por generación y en el rango entre generaciones (16,5 puntos). La respuesta depende de la medida: HP sube mucho en la generación 9, mientras que el ataque sube de forma más sostenida.

**SP3. Efecto de los legendarios y míticos.**

![Figura 5. Total promedio con y sin legendarios y míticos](figures/total_with_without_legendaries.png)

**Figura 5.** Los legendarios y míticos elevan el promedio de todas las generaciones, más en la 4 (13,1 % de sus Pokémon) y la 7 (18,2 %). Sin ellos, el total promedio pasa de 400,9 a 444,5 puntos: se mantienen 43,5 de los 49,7 puntos de aumento (87,5 %). En HP se mantiene el 96,2 % del cambio (+12,7 puntos).

**SP4. Distribución del total por generación.**

![Figura 6. Distribución del total por generación](figures/total_by_generation_boxplot.png)

**Figura 6.** La mediana del total sube de 405 puntos en la generación 1 a 488,5 en la 9, más que la media, de modo que el cambio no depende de unos pocos casos extremos. La dispersión es parecida en todas las generaciones (desviación estándar entre 99,9 y 119,2 puntos).

![Figura 7. Composición de cada generación por categoría de poder](figures/power_category_by_generation.png)

**Figura 7.** La categoría «muy alto» (500-599) pasa del 19,9 % de los Pokémon en la generación 1 al 42,5 % en la 9, y la categoría «medio» (300-399) cae del 33,1 % al 15,8 %.

**SP5. Relación entre HP, ataque y las demás estadísticas.**

![Figura 8. Correlación entre las estadísticas base](figures/stats_correlation_heatmap.png)

**Figura 8.** Todas las correlaciones son positivas pero moderadas o débiles. Las más altas (0,47-0,50) son defensa con defensa especial, ataque especial con defensa especial, HP con ataque y ataque con defensa. La más baja es defensa con velocidad (0,01): los Pokémon defensivos suelen ser lentos.

![Figura 9. Relación entre ataque y HP](figures/attack_vs_hp_scatter.png)

**Figura 9.** HP y ataque tienen una relación positiva moderada (r = 0,48), con mucha dispersión. Los legendarios y míticos se ubican en la zona de ataque y HP altos. Esa correlación es la más alta de HP con cualquier otra estadística, lo que es coherente con que HP y ataque sean las dos que más cambian entre generaciones, aunque no prueba que una cause la otra.

### 5.3 Atípicos y prueba de hipótesis

HP es la estadística con más atípicos según la regla del rango intercuartílico (18, todos por valores altos, como Blissey con 255 y Chansey con 250). La generación 9 tiene 4 de ellos, pero al excluirlos el cambio de HP entre las generaciones 1 y 9 apenas baja, de 13,18 a 12,84 puntos.

| Variable | Diferencia gen. 9 − gen. 1 | Valor p (permutación) |
|---|---|---|
| HP | +13,18 | < 0,001 |
| Ataque | +9,51 | 0,007 |
| Total | +49,75 | < 0,001 |

Con un nivel de significancia de 0,05 se rechaza la hipótesis de que las medias de la generación 1 y la 9 son iguales en las tres variables.

### 5.4 Medida recomendada del cambio

Como las dos primeras medidas dan respuestas distintas (HP entre extremos, ataque en la pendiente), se calculó una tercera: el tamaño del efecto entre el bloque de generaciones 1-3 (386 Pokémon) y el de 7-9 (304 Pokémon).

| Estadística | Media gen. 1-3 | Media gen. 7-9 | Diferencia | d de Cohen |
|---|---|---|---|---|
| Ataque | 71,78 | 83,26 | +11,48 | 0,39 |
| HP | 66,47 | 74,10 | +7,63 | 0,27 |
| Defensa | 68,88 | 76,24 | +7,36 | 0,25 |
| Ataque especial | 66,71 | 73,09 | +6,38 | 0,22 |
| Velocidad | 64,48 | 70,48 | +6,00 | 0,21 |
| Defensa especial | 67,84 | 72,18 | +4,34 | 0,16 |

![Figura 10. Tamaño del efecto del cambio entre las generaciones 1-3 y 7-9](figures/stat_effect_size_bars.png)

**Figura 10.** Con la medida recomendada, el ataque es la estadística que más cambió (d = 0,39) y HP queda segunda (d = 0,27). Todos los efectos son pequeños: las generaciones nuevas son más fuertes en promedio, pero la diferencia es menor que la variación entre Pokémon de una misma generación. El resultado coincide con la pendiente y muestra que el liderazgo de HP entre extremos depende del valor alto de la generación 9, que además concentra 4 de los 18 atípicos de HP.

## 6. Respuesta a la pregunta analítica y hallazgos clave

**Respuesta.** Entre la generación 1 y la 9, las seis estadísticas base promedio aumentaron y el total promedio subió 49,7 puntos (de 407,6 a 457,4). La estadística con el mayor cambio es el **ataque**: es la primera con la medida recomendada (d = 0,39 entre las generaciones 1-3 y 7-9) y con la pendiente por generación (+1,63 puntos). HP es la primera solo si se comparan la generación 1 y la 9 (+13,2 puntos, +20,5 %), un resultado que depende del valor alto de la generación 9.

**Hallazgos clave.**

1. **El ataque es la estadística que más cambió.** Evidencia: d de Cohen de 0,39 entre las generaciones 1-3 y 7-9 (+11,5 puntos), la mayor pendiente por generación (+1,63 puntos) y el mayor rango entre generaciones (16,5 puntos). Implica que el ataque físico es lo que más distingue a los Pokémon recientes; el ataque especial, en cambio, sube poco (d = 0,22).
2. **HP es la que más cambia entre la primera y la última generación, pero ese resultado depende de la medida.** Evidencia: +13,2 puntos (+20,5 %) en la media y +17 en la mediana entre las generaciones 1 y 9 (p < 0,001), pero solo d = 0,27 entre bloques. Implica que comparar solo dos generaciones puede llevar a una conclusión distinta, y que la respuesta debe darse con más de una medida.
3. **El aumento viene de los Pokémon comunes, no de los legendarios.** Evidencia: sin legendarios ni míticos se mantiene el 87,5 % del aumento del total. Implica que es un cambio general de diseño y no un efecto de composición.
4. **Las generaciones recientes tienen más Pokémon fuertes y menos de poder medio.** Evidencia: la categoría 500-599 pasa del 19,9 % al 42,5 %, y la categoría 300-399 cae del 33,1 % al 15,8 %. Implica que el promedio sube porque se desplaza toda la distribución, como confirma la mediana (de 405 a 488,5).
5. **El aumento no es continuo.** Evidencia: el total se estanca en las generaciones 1 a 3 (403,7-407,6) y sube en saltos en la 4, la 7 y la 9. Implica que el cambio ocurre por etapas de diseño y no de forma gradual.

## 7. Recomendaciones

1. **Para jugadores que arman equipos:** al comparar Pokémon de distintas generaciones, usar la mediana o excluir legendarios, porque el promedio general sobrestima la diferencia en unos 6 puntos del total (hallazgo 3).
2. **Para equipos competitivos:** revisar primero las generaciones 8 y 9, que tienen la mayor proporción de Pokémon con total entre 500 y 599 (35,4 % y 42,5 %, hallazgo 4), y considerar el ataque como la estadística que más diferencia a los Pokémon recientes (hallazgo 1).
3. **Para diseñadores de juegos:** vigilar el crecimiento del ataque y de HP, que son las dos estadísticas que más suben y están correlacionadas entre sí (r = 0,48), para que los Pokémon de generaciones anteriores sigan siendo competitivos (hallazgos 1 y 2).
4. **Para el análisis:** reportar siempre el cambio con más de una medida (extremos, tendencia y tamaño del efecto) y con el tamaño de cada generación, porque la respuesta cambia según la medida (hallazgo 2).

## 8. Limitaciones y próximos pasos

**Limitaciones.**

- **Estadísticas vigentes, no históricas:** PokéAPI da las estadísticas actuales. Algunos Pokémon antiguos recibieron mejoras en generaciones posteriores, lo que podría subestimar el cambio real.
- **Una sola fuente:** no se contrastaron los valores con una segunda fuente, como estaba previsto en la EV02 y la EV03.
- **Una sola forma por Pokémon:** se excluyeron megaevoluciones, formas regionales y gigamax, que pueden cambiar la conclusión para algunas generaciones.
- **Tamaños desiguales:** las generaciones tienen entre 72 y 156 Pokémon; los promedios de las pequeñas son más sensibles a casos individuales.
- **Alcance descriptivo:** la prueba de permutación compara solo las generaciones 1 y 9; no demuestra una tendencia continua ni explica las causas del cambio.

**Próximos pasos.**

1. Contrastar una muestra de Pokémon con Bulbapedia o con un dataset de Kaggle.
2. Reconstruir las estadísticas originales de cada generación para comparar valores históricos.
3. Repetir el análisis por etapa evolutiva para separar el efecto de la composición de cada generación.
4. Incluir las formas alternativas como un análisis adicional.

## 9. Referencias

Anthropic. (2026). *Claude* (versión Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Chapman, P., Clinton, J., Kerber, R., Khabaza, T., Reinartz, T., Shearer, C., & Wirth, R. (2000). *CRISP-DM 1.0: Step-by-step data mining guide*. SPSS.

Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., … Oliphant, T. E. (2020). Array programming with NumPy. *Nature, 585*(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt & J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

McKinney, W. (2022). *Python for data analysis: Data wrangling with pandas, NumPy, and Jupyter* (3.ª ed.). O'Reilly Media.

PokéAPI. (s. f.). *PokéAPI: The RESTful Pokémon API* [Conjunto de datos]. Recuperado el 2 de noviembre de 2026, de https://pokeapi.co

Provost, F., & Fawcett, T. (2013). *Data science for business: What you need to know about data mining and data-analytic thinking*. O'Reilly Media.
