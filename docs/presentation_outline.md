# Guion de la sustentación (EV09)

Duración objetivo: 8 a 10 minutos, 6 diapositivas.

## Diapositivas

| # | Título | Figura | Qué decir |
|---|---|---|---|
| 1 | El problema: ¿los Pokémon nuevos son más fuertes? | Ninguna (portada con la pregunta analítica) | • Nueve generaciones desde 1996 y una discusión frecuente sobre el *power creep*.<br>• Pregunta: cómo cambiaron las seis estadísticas base y cuál cambió más.<br>• Análisis descriptivo con complemento diagnóstico. |
| 2 | Los datos y su preparación | Figura 1 (histograma del total) | • PokéAPI: 1025 Pokémon, una fila por especie, generaciones 1 a 9.<br>• EV05: sin duplicados ni inconsistencias; el único nulo es `tipo_2` (Pokémon de un solo tipo).<br>• EV07 y EV09: tipos de dato, columnas derivadas y validaciones con `assert`. |
| 3 | Todas las estadísticas suben, pero por saltos | Figura 3 (líneas por generación) | • El total promedio pasa de 407,6 a 457,4 puntos.<br>• Se estanca en las generaciones 1 a 3 y sube en saltos en la 4, la 7 y la 9. |
| 4 | ¿Cuál cambió más? Depende de la medida | Figura 4 y Figura 10 | • Entre la generación 1 y la 9 gana HP (+13,2 puntos).<br>• Por pendiente y por tamaño del efecto entre bloques gana el ataque (d = 0,39).<br>• Recomiendo el tamaño del efecto: usa 690 Pokémon y compara en la misma escala. |
| 5 | No son solo los legendarios | Figura 5 y Figura 7 | • Sin legendarios ni míticos se mantiene el 87,5 % del aumento.<br>• Los Pokémon de 500-599 puntos pasan del 19,9 % al 42,5 %. |
| 6 | Recomendaciones y limitaciones | Ninguna (lista) | • Comparar con la mediana y sin legendarios; revisar primero las generaciones 8 y 9.<br>• Limitaciones: estadísticas vigentes y no históricas, una sola fuente, tamaños desiguales. |

Al final, mostrar un ejemplo de la bitácora (`prompts.md`): el prompt 5 (alternativas para medir el cambio), cómo cambió la respuesta y cómo se verificó.

## Preguntas de práctica

1. **¿Por qué HP gana entre la generación 1 y la 9, pero no con el tamaño del efecto?**
   Porque la diferencia entre extremos usa solo dos generaciones, y la generación 9 tiene un HP promedio alto (77,4), con 4 de los 18 atípicos de HP. El tamaño del efecto compara 386 Pokémon contra 304 y reparte ese peso.

2. **¿Qué hace la prueba de permutación y cómo se interpreta p < 0,001 para HP?**
   Mezcla al azar las etiquetas de generación 10 000 veces y cuenta cuántas veces la diferencia de medias es al menos tan grande como la observada (13,18). Casi nunca ocurre por azar, así que se rechaza que las medias sean iguales; no prueba la causa.

3. **¿Cómo se calcula el d de Cohen en el notebook?**
   Es la diferencia de medias entre los bloques 7-9 y 1-3 dividida por la desviación estándar combinada: la raíz de ((n1−1)·var1 + (n2−1)·var2) / (n1+n2−2). Un 0,39 significa que el ataque subió 0,39 desviaciones estándar.

4. **¿Por qué la mediana del total sube más que la media?**
   La media pasa de 407,6 a 457,4 y la mediana de 405 a 488,5. La distribución tiene una cola de Pokémon débiles (primeras etapas) que arrastra la media; que la mediana suba más indica que se desplazó la mayoría de los Pokémon, no solo unos pocos extremos.

5. **¿Por qué `generacion` es ordinal y no cuantitativa discreta, si es un número?**
   Porque indica un orden en el tiempo, pero la distancia entre generaciones no es una medida: no tiene sentido decir que la 4 es «el doble» que la 2. Por eso se grafica con líneas por orden y se agrupa, no se promedia. La única vez que se usa como número es en la pendiente, y es una simplificación para resumir la tendencia.
