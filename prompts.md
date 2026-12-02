# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.
>
> 1. Registra **mínimo 1 y máximo 3 prompts por apartado**. Elige los más relevantes: los que generaron la versión inicial y los que corrigieron o mejoraron el resultado.
> 2. Copia cada prompt **completo y literal**, tal como lo escribiste. No lo resumas ni lo reescribas después.
> 3. Indica la o las **técnicas de prompting** que aplicaste. Usa los nombres del catálogo de la sección 0.
> 4. Enlaza la **evidencia del resultado**: el commit, la celda del notebook, la figura o la sección del informe donde quedó lo que generó la IA.
> 5. Explica cómo **verificaste y ajustaste** la respuesta. La IA se equivoca: inventa columnas, funciones, cifras y referencias. Tú eres responsable de todo lo que entregas, y en la sustentación tendrás que explicar cualquier línea de código o cifra del informe.
> 6. Si quieres, adjunta la conversación completa como enlace compartido o archivo en la carpeta `docs/ai_conversations/`.
>
> **Uso responsable:** no pegues datos personales, sensibles o con restricciones de distribución en un asistente de IA. Si tu dataset los tiene, comparte con la IA solo la estructura (nombres de columnas, tipos y unas filas de ejemplo anonimizadas o inventadas).

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Brandon Maldonado Mesa |
| Ficha | 3169901 |
| Nombre del proyecto | Pokémon por generaciones |
| Pregunta analítica | ¿Cómo han cambiado las estadísticas base promedio de los Pokémon (HP, ataque, defensa, ataque especial, defensa especial y velocidad) entre generaciones, y cuál de ellas ha tenido el mayor cambio? |
| URL del repositorio | https://github.com/brandonmesamm-png/pokemon-generaciones |
| Asistentes de IA usados (nombre y versión o modelo) | Claude (Anthropic), modelo Opus 5.5 |

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

Usa estos nombres en el campo «Técnica(s) de prompting». Un mismo prompt puede combinar varias.

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## Cómo registrar cada prompt

Copia este bloque para cada prompt. En los apartados de abajo ya está preparado.

| Campo | Registro |
|---|---|
| Herramienta y versión | Nombre del asistente y modelo |
| Técnica(s) de prompting | Nombres del catálogo |
| Objetivo del prompt | Qué querías obtener |
| Evidencia del resultado | Enlace al commit, celda, archivo o sección |

```text
Pega aquí el prompt completo, tal como lo escribiste.
```

**Verificación y ajustes:** qué revisaste (ejecutaste el código, comparaste con la documentación, contrastaste cifras con el notebook), qué corregiste y qué descartaste de la respuesta.

---

## 1. Planteamiento: pregunta analítica y subpreguntas

*Usa la IA para revisar la pregunta analítica de la EV02 y dividirla en 3 a 5 subpreguntas que se puedan responder con tu dataset.*

> **Ejemplo de registro (bórralo y reemplázalo por el tuyo)**
>
> | Campo | Registro |
> |---|---|
> | Herramienta y versión | Claude (Sonnet) |
> | Técnica(s) de prompting | Rol, contexto estructurado, formato de salida, restricciones |
> | Objetivo del prompt | Dividir la pregunta analítica en subpreguntas medibles con mis columnas |
> | Evidencia del resultado | Sección 3 de `reports/analytical_report.md`, commit `a1b2c3d` |
>
> ```text
> Actúa como analista de datos senior. Mi proyecto analiza la deserción escolar en Colombia.
> Pregunta analítica: ¿Qué factores se asocian con la tasa de deserción en educación media
> por departamento entre 2018 y 2023?
> Mi dataset tiene estas columnas: departamento (texto), anio (entero), tasa_desercion (decimal),
> matricula_total (entero), zona (urbana/rural), cobertura_neta (decimal).
> Propón entre 3 y 5 subpreguntas que se puedan responder SOLO con estas columnas.
> Para cada una indica: las columnas que usa, la operación de Pandas sugerida y el tipo de gráfico.
> Responde en una tabla.
> ```
>
> **Verificación y ajustes:** descarté una subpregunta sobre ingresos de los hogares porque esa columna no existe en mi dataset. Cambié el gráfico sugerido para la evolución anual de barras a líneas, según la tabla de la EV08.

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Zero-shot, contexto estructurado (adjunté la guía de la actividad, esta plantilla, el material de ingeniería de prompts y el repositorio) |
| Objetivo del prompt | Obtener una primera versión del análisis completo de la EV09: subpreguntas, diccionario de datos, notebook, figuras e informe |
| Evidencia del resultado | Commits `9cd4670` (notebook y figuras), `8545d81` (informe) y `836c34a` (README); sección 2 de `reports/analytical_report.md` |

```text
vamos a realizar la actividad 9


estos son los materiales adicionales
```

**Verificación y ajustes:** Contrasté las cinco subpreguntas con las columnas disponibles en `pokemon_clean.csv` y con la sección 2 del informe. Las cinco se pueden responder con las variables del dataset: evolución de promedios, cambio por distintas medidas, efecto de legendarios y míticos, distribución del total y correlaciones. No incorporé variables externas que el archivo no contiene.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Rol, contexto estructurado, restricciones, formato de salida, autoverificación |
| Objetivo del prompt | Comprobar que las 5 subpreguntas se respondan solo con las columnas del dataset y que en conjunto respondan la pregunta principal |
| Evidencia del resultado | Commit `db808f1`; tabla de subpreguntas del notebook (Momento 2) y sección 2 de `reports/analytical_report.md` |

```text
Actúa como analista de datos senior. Mi proyecto analiza la pregunta: "¿Cómo han cambiado las estadísticas base promedio de los Pokémon (HP, ataque, defensa, ataque especial, defensa especial y velocidad) entre generaciones, y cuál de ellas ha tenido el mayor cambio?". Mi dataset data/processed/pokemon_clean.csv tiene estas columnas: id, nombre, generacion, tipo_1, tipo_2, legendario, mitico, hp, ataque, defensa, ataque_especial, defensa_especial, velocidad, total, especial, doble_tipo, categoria_poder.
Revisa las 5 subpreguntas del notebook analytical_report.ipynb y dime si cada una se puede responder SOLO con esas columnas y si entre todas responden la pregunta principal. Responde en una tabla con: subpregunta, columnas, ¿se puede responder?, ajuste sugerido. Si alguna sobra o falta, corrígela en el notebook y en el informe.
```

**Verificación y ajustes:** Revisé la tabla de subpreguntas registrada en el notebook y la comparé con la sección correspondiente del informe. Confirmé que se presentan cinco subpreguntas (SP1–SP5) asociadas a columnas y operaciones del dataset. También comprobé que la SP5 se limita a correlaciones entre las seis estadísticas y no plantea relaciones causales.


---

## 2. Diccionario de datos y verificación del dataset

*Usa la IA para construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo de variable estadística y unidad) y para revisar si quedaron problemas de calidad pendientes de la EV05.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Contexto estructurado, formato de salida, autoverificación |
| Objetivo del prompt | Verificar el diccionario de datos contra los tipos reales de Pandas |
| Evidencia del resultado | Commit `cbe03b4`; celda 4 de `notebooks/analytical_report.ipynb` (tabla `diccionario` con la columna `coincide`) |

```text
Compara el diccionario de datos del notebook analytical_report.ipynb con la salida real de pokemon.dtypes y pokemon.info(). Para cada variable verifica que el tipo en Pandas y el tipo de variable estadística (nominal, ordinal, discreta o continua) sean correctos, y explica en una línea por qué. Responde en una tabla con las columnas: variable, tipo en el diccionario, tipo real, ¿coincide?, justificación. Corrige en el notebook y en el informe lo que no coincida.
```

**Verificación y ajustes:** Comparé los tipos y las clasificaciones estadísticas del diccionario con `pokemon.dtypes`/`pokemon.info()` registrados en el notebook y con la tabla del informe. Identifiqué las estadísticas base como enteros (`int16`) y cuantitativas discretas; `generacion` como ordinal; y `tipo_1`/`tipo_2` como categóricas nominales. Interpreté los valores nulos de `tipo_2` como Pokémon de un solo tipo, no como un error que deba eliminarse.



---

## 3. Carga y validación de los datos

*Usa la IA para generar o revisar el código que carga el dataset procesado con rutas relativas y valida `shape`, `dtypes` e `info()` frente al diccionario de datos.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Delimitadores, restricciones, autoverificación |
| Objetivo del prompt | Revisar y completar las validaciones de la carga del dataset |
| Evidencia del resultado | Commit `cbe03b4`; celda 5 de `notebooks/analytical_report.ipynb` |

```text
Revisa el código de validación de la carga que está entre las marcas ###. Dime si alguna validación sobra, si falta alguna importante frente al diccionario de datos y si alguna podría fallar sin razón. Usa solo Pandas y assert, sin librerías nuevas. Si propones cambios, aplícalos en el notebook y vuelve a ejecutarlo completo.
###
assert list(pokemon.columns) == columnas_esperadas
assert pokemon.shape == (1025, 17)
assert pokemon['id'].is_unique
assert pokemon['generacion'].between(1, 9).all()
assert (pokemon[ESTADISTICAS].sum(axis=1) == pokemon['total']).all()
assert (pokemon['especial'] == (pokemon['legendario'] | pokemon['mitico'])).all()
assert pokemon['categoria_poder'].notna().all()
###
```

**Verificación y ajustes:** Revisé las validaciones registradas para las columnas esperadas, la forma `(1025, 17)`, la unicidad de `id`, el rango de generaciones (1 a 9), la suma de las seis estadísticas frente a `total`, la equivalencia de `especial` con `legendario` o `mitico` y la ausencia de categorías de poder nulas. También comprobé que la carga utiliza el archivo procesado y no añadí validaciones sobre columnas que no existen.



---

## 4. Análisis univariado

*Usa la IA para generar el código de medidas de tendencia central, dispersión y frecuencias, y para apoyar la interpretación de cada resultado.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Few-shot, formato de salida, restricciones |
| Objetivo del prompt | Redactar la interpretación de las frecuencias de `tipo_1` y `tipo_2` con el mismo estilo de la Figura 2 |
| Evidencia del resultado | Commit `cbe03b4`; celdas Markdown debajo de las celdas 11 y 12 del notebook |

```text
Así redacté la interpretación de la Figura 2: "La categoría más frecuente es «alto» (400-499, 32,1 %); la élite (600+) es apenas el 5,9 %." Con ese mismo estilo (una o dos oraciones, con cifras exactas del notebook y sin inventar datos), escribe una interpretación para la tabla de frecuencias de tipo_1 y otra para la tabla de frecuencias de tipo_2 con la categoría "ninguno". Agrégalas en Markdown en el notebook, debajo de cada tabla.
```

**Verificación y ajustes:** Contrasté las interpretaciones con las tablas y cifras registradas en el notebook y el informe. Revisé las medidas de media, mediana y desviación estándar de las seis estadísticas, y comprobé que el resumen reporta que ataque tiene la media más alta (77,5) y velocidad la más baja (67,2). Mantuve las interpretaciones de frecuencias dentro de los porcentajes reportados, sin añadir categorías ni cifras externas a las salidas.



---

## 5. Análisis bivariado y por segmentos

*Usa la IA para responder las subpreguntas con `groupby()`, `agg()`, `pivot_table()` y correlaciones, y para analizar valores atípicos o, si aplica, una prueba de hipótesis.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Generación de alternativas, cadena de pensamiento (paso a paso) |
| Objetivo del prompt | Elegir una medida para decidir qué estadística cambió más y calcularla |
| Evidencia del resultado | Commits `6ee3e87` (celda 32 del notebook, tabla de las 3 medidas) y `216fe8f` (sección 5.4 del informe) |

```text
En mi análisis, "la estadística que más cambió" depende de la medida: HP gana entre la generación 1 y la 9, y ataque gana en la pendiente por generación. Propón 3 formas distintas de medir cuál estadística cambió más, explica paso a paso las ventajas y desventajas de cada una y recomienda una. Luego agrega al notebook la medida que recomiendes, calculada con Pandas, e interpreta el resultado.
```

**Verificación y ajustes:** Comparé las tres formas de medir el cambio que aparecen en el informe: diferencia entre generaciones 1 y 9, pendiente por generación y tamaño del efecto entre los bloques 1–3 y 7–9. Identifiqué que la medida recomendada es d de Cohen: ataque ocupa el primer lugar (+11,48 puntos; d = 0,39), mientras HP lidera al comparar únicamente los extremos (+13,18 puntos). Conservé esta distinción porque la respuesta depende de la medida utilizada.



---

## 6. Visualización de datos

*Usa la IA para elegir el gráfico adecuado a cada tipo de variable, generar el código con Matplotlib o Seaborn (título, ejes, unidades, leyenda) y exportar las figuras a `reports/figures/`.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts, refinamiento iterativo, restricciones |
| Objetivo del prompt | Graficar la medida recomendada como Figura 10 y corregir la figura menos legible |
| Evidencia del resultado | Commit `6ee3e87`; `reports/figures/stat_effect_size_bars.png` (Figura 10, celda 33) y `reports/figures/stats_by_generation_lines.png` (Figura 3 corregida, celda 15) |

```text
Sobre la medida que agregaste en el prompt anterior, crea una gráfica con Matplotlib que la muestre para las seis estadísticas. Debe tener título numerado como Figura 10, ejes con etiqueta y unidad, y guardarse en reports/figures/ con un nombre en inglés. Después revisa las 10 figuras y dime cuál tiene un problema de legibilidad (etiquetas cortadas, colores confusos, leyenda que tapa datos) y corrígelo.
```

**Verificación y ajustes:** Revisé la descripción de la Figura 10 y comprobé que corresponde al tamaño del efecto para las seis estadísticas y que está identificada con la ruta `reports/figures/stat_effect_size_bars.png`. También revisé el registro de las diez figuras exportadas, incluida la comparación por generación. Contrasté la interpretación de la Figura 10 con la tabla: ataque d = 0,39, HP d = 0,27 y defensa especial d = 0,16.



---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

*Usa la IA para redactar hallazgos (qué se encontró, con qué evidencia y qué implica), responder la pregunta analítica, proponer recomendaciones y reconocer limitaciones. Dale tus resultados reales: no le pidas que invente cifras.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Autoverificación, contexto estructurado |
| Objetivo del prompt | Contrastar cada cifra de los hallazgos y las recomendaciones con las salidas del notebook |
| Evidencia del resultado | Commit `216fe8f`; secciones 6 y 7 de `reports/analytical_report.md` |

```text
Revisa los 5 hallazgos clave y las 4 recomendaciones de la sección 6 y 7 de reports/analytical_report.md. Para cada cifra, verifica que aparezca igual en una salida del notebook analytical_report.ipynb y dime en qué celda está. Para cada recomendación, verifica que se derive de un hallazgo concreto. Señala cualquier cifra que no coincida o afirmación que los datos no sostengan, y corrígela en el informe.
```

**Verificación y ajustes:** Contrasté los cinco hallazgos y las cuatro recomendaciones con las cifras de las secciones 5 a 8 del informe. Conservé únicamente conclusiones respaldadas por los resultados: aumento del total de 49,7 puntos, conservación del 87,5 % del aumento al excluir legendarios y míticos, y crecimiento de la categoría 500–599 del 19,9 % al 42,5 %. Revisé que las recomendaciones se vinculen con esos hallazgos y estén formuladas como orientaciones, no como causalidad demostrada.



---

## 8. Informe analítico

*Usa la IA para estructurar el informe, redactar o mejorar el resumen ejecutivo, la metodología y las limitaciones, y revisar el formato APA 7.ª. Comprueba que cada referencia existe: la IA suele inventar fuentes.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Rol, restricciones, autoverificación |
| Objetivo del prompt | Revisar el informe frente a la estructura de la guía y las normas APA 7.ª |
| Evidencia del resultado | Commit `216fe8f`; `reports/analytical_report.md` y `reports/analytical_report.pdf` |

```text
Actúa como instructor del SENA que evalúa informes analíticos. Revisa reports/analytical_report.md frente a esta lista: portada, resumen ejecutivo de máximo media página, contexto, datos, metodología, resultados con figuras numeradas e interpretadas, respuesta y hallazgos, recomendaciones, limitaciones y referencias en APA 7.ª. Comprueba además que cada referencia exista de verdad y tenga el formato APA correcto. Dime qué falta o está mal y corrígelo; después regenera el PDF.
```

**Verificación y ajustes:** Revisé la estructura del informe y confirmé que incluye resumen ejecutivo, contexto, pregunta y subpreguntas, fuente y diccionario de datos, preparación, metodología, resultados con figuras, respuesta, hallazgos, recomendaciones, limitaciones y referencias. Contrasté las cifras del resumen con las tablas de resultados. También revisé que el documento reconozca sus limitaciones: uso de estadísticas vigentes de PokéAPI, una sola fuente, exclusión de formas alternativas y tamaños desiguales por generación.



---

## 9. Versionamiento y documentación del repositorio

*Usa la IA para redactar el README (descripción, resultados, estructura e instrucciones de ejecución), revisar `requirements.txt` y `.gitignore`, o resolver dudas de Git (ramas, fusiones, etiqueta `v1.0.0`).*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), formato de salida |
| Objetivo del prompt | Fusionar las ramas, crear la etiqueta `v1.0.0` y conocer los comandos para publicar |
| Evidencia del resultado | Fusiones `feature/analytical-report` → `develop` → `main` y etiqueta `v1.0.0` |

```text
Explícame paso a paso, con los comandos de Git exactos para Windows (cmd), cómo fusionar la rama feature/analytical-report en develop, luego develop en main y crear la etiqueta v1.0.0, y cómo subir todo a GitHub. Para cada comando di qué hace en una línea. Haz la fusión y la etiqueta en el repositorio y entrégame el zip actualizado para que yo haga el push.
```

**Verificación y ajustes:** Revisé la estructura del repositorio, sus carpetas, notebooks, archivos de datos procesados, figuras e instrucciones de reproducción. Confirmé en GitHub que hice el push y que están publicadas las ramas `feature/analytical-report` → `develop` → `main`, junto con la etiqueta `v1.0.0`.



---

## 10. Sustentación

*Usa la IA para estructurar la presentación de 8 a 10 minutos, escoger las visualizaciones clave o practicar con preguntas que podría hacerte el instructor.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Rol, formato de salida, restricciones |
| Objetivo del prompt | Preparar la estructura de la presentación y practicar preguntas del instructor |
| Evidencia del resultado | Commit `627a3c1`; `docs/presentation_outline.md` |

```text
Actúa como mi instructor en la sustentación del proyecto. Primero propón la estructura de una presentación de 8 a 10 minutos en 6 diapositivas: título de cada diapositiva, qué figura del proyecto mostrar y qué decir en 2 o 3 viñetas. Después hazme 5 preguntas difíciles sobre el código y las cifras del notebook (incluida la prueba de permutación) y, para cada una, dame la respuesta correcta en máximo 3 líneas.
```

**Verificación y ajustes:** Revisé el guion de seis diapositivas y la duración prevista de 8 a 10 minutos, y los comparé con el informe y sus figuras. Comprobé que las diapositivas cubren el problema, los datos, la evolución de promedios, la comparación de medidas, el efecto de legendarios y míticos, y las recomendaciones y limitaciones. También revisé que las cinco preguntas de práctica traten el tamaño del efecto, la prueba de permutación, d de Cohen, media frente a mediana y el carácter ordinal de `generacion`.



---

## 11. Depuración y corrección de errores

*Registra aquí los prompts con los que resolviste errores de ejecución o resultados incorrectos. Incluye el mensaje de error y el código afectado dentro del prompt.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic), modelo Opus 5.5 |
| Técnica(s) de prompting | Restricciones, autoverificación |
| Objetivo del prompt | Ejecutar el notebook desde cero y corregir las advertencias |
| Evidencia del resultado | Commit `4429e4f`; celda 5 del notebook (validación de `id`) |

```text
Ejecuta el notebook analytical_report.ipynb completo desde cero (reiniciar y ejecutar todo). Si aparece algún error o advertencia (Warning, FutureWarning o DeprecationWarning), cópiame el mensaje exacto, explica la causa y corrígelo sin cambiar los resultados. Si no aparece ninguno, verifica que las funciones de Matplotlib y Pandas que usa el notebook existan en la versión de requirements.txt y dime cuál podría fallar en una versión anterior.
```

**Verificación y ajustes:** Ejecuté Reiniciar y ejecutar todo y terminó sin errores ni advertencias


---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

Marca con una X las técnicas que aplicaste en cada apartado.

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | X |  | X | X | X |  | X |  |  |  | X |  |
| 2. Diccionario de datos |  |  |  | X | X |  |  |  |  |  | X |  |
| 3. Carga y validación |  |  |  |  |  | X | X |  |  |  | X |  |
| 4. Análisis univariado |  | X |  |  | X |  | X |  |  |  |  |  |
| 5. Análisis bivariado |  |  |  |  |  |  |  | X |  |  |  | X |
| 6. Visualización |  |  |  |  |  |  | X |  | X | X |  |  |
| 7. Hallazgos |  |  |  | X |  |  |  |  |  |  | X |  |
| 8. Informe |  |  | X |  |  |  | X |  |  |  | X |  |
| 9. Repositorio |  |  |  |  | X |  |  | X |  |  |  |  |
| 10. Sustentación |  |  | X |  | X |  | X |  |  |  |  |  |
| 11. Depuración |  |  |  |  |  |  | X |  |  |  | X |  |

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 5. Análisis bivariado | La primera comparación podía llevar a una conclusión distinta según se midiera solo entre generaciones 1 y 9 o mediante la tendencia por generación. No es un error de cálculo, sino una ambigüedad en la definición de «mayor cambio». | Comparé la tabla de cambios entre extremos con la pendiente y con el tamaño del efecto entre los bloques 1–3 y 7–9. HP lidera entre extremos, mientras ataque lidera por pendiente y por d de Cohen. | Se reportaron las tres medidas y se justificó el tamaño del efecto como medida recomendada; se aclaró que la conclusión depende de cómo se defina el cambio. |
| 2. Diccionario y calidad | No se documentó un error concreto de la IA en el diccionario final. El posible riesgo era tratar los nulos de `tipo_2` como datos faltantes que debían eliminarse. | Revisé que los 499 nulos corresponden a Pokémon de un solo tipo y que el informe explica su significado. | Se conservaron esos nulos en el dataset y se usó la categoría «ninguno» solo en una copia para las tablas de frecuencias. |
| 7–8. Hallazgos e informe | No quedó registrada una cifra falsa concreta atribuible a la IA en la versión final. | Contrasté las cifras principales con las tablas y salidas citadas del notebook, y revisé que las limitaciones estuvieran expresadas en el informe. | Se conservaron las cifras respaldadas y se explicitó que el análisis es descriptivo y que la prueba de permutación solo compara las generaciones 1 y 9. |

### 12.3 Reflexión final

Responde en un párrafo cada pregunta:

1. ¿En qué apartados te ayudó más la IA y por qué?

La IA fue especialmente útil en el planteamiento de las cinco subpreguntas, la organización del análisis por generación, la comparación de las medidas de cambio y la redacción del informe. También ayudó a estructurar las figuras y el guion de sustentación. Su aporte fue acelerar la organización y proponer formas de análisis, pero los resultados se contrastaron con las salidas del notebook.

2. ¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.

La autoverificación junto con el contexto estructurado dio mejores resultados porque obligó a relacionar cada conclusión con las columnas y cifras reales del proyecto. Por ejemplo, al preguntar cuál estadística cambió más, una comparación simple entre las generaciones 1 y 9 señalaba a HP; al pedir comparar tres medidas y justificar una recomendación, se observó que ataque lidera por pendiente y por tamaño del efecto (d = 0,39). Así la conclusión quedó más completa y transparente.

3. ¿Qué decisiones del proyecto tomaste tú y no la IA?

La decisión metodológica central fue no presentar una sola cifra sin explicar cómo se definía el cambio. Se decidió reportar la diferencia entre generaciones 1 y 9, la pendiente por generación y el tamaño del efecto, y recomendar esta última medida. También se decidió conservar los valores atípicos porque son valores reales del juego, mantener los nulos de `tipo_2` porque representan Pokémon de un solo tipo y reconocer como limitación que se usó una sola fuente y las estadísticas vigentes.

4. ¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?

Aprendí que una solicitud mejora cuando incluye el objetivo, el contexto del dataset, las columnas disponibles, las restricciones y el formato esperado. También es importante pedir que la respuesta se contraste con resultados concretos y revisar el código y las cifras antes de aceptarlos. La IA puede proponer alternativas, pero la interpretación final y la responsabilidad del proyecto siguen siendo del aprendiz.

### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| No adjunté un enlace compartido ni un archivo de conversaciones completas en esta versión. |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** Brandon Maldonado Mesa  **Fecha:** 2 de diciembre de 2026

> En la lista de referencias del informe, cita el asistente de IA en formato APA 7.ª. Por ejemplo:
> OpenAI. (2025). *ChatGPT* (versión del 15 de octubre) [Modelo de lenguaje de gran tamaño]. https://chat.openai.com
