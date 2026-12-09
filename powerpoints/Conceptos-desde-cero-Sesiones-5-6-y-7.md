## Conceptos desde cero · Sesiones 5, 6 y 7

Dec 9, 2026 · Juan José Sáez

Cada concepto aparece igual: qué es en una frase, el cálculo hecho a mano con unas pocas conexiones y lo que se suele confundir. No hace falta saber estadística ni Python: basta con sumar, multiplicar y dividir.

## Vocabulario base

Estas palabras aparecen en todas las sesiones. Si alguna no está clara, el resto se cae.

## Fila, columna y etiqueta

Una fila es un caso: una conexión, un inicio de sesión, un fichero. Una columna (también «característica» o feature) es una medida de ese caso: duración, bytes enviados, puerto. La etiqueta es la respuesta que queremos que el modelo aprenda a dar: ataque o normal.

|   duración (s) |   bytes enviados |   puerto | etiqueta   |
|----------------|------------------|----------|------------|
|              2 |              500 |      443 | normal     |
|              0 |                0 |       22 | ataque     |

Aquí hay dos filas, tres columnas y una etiqueta. En los cuadernos, X son las columnas e y la etiqueta.

## Entrenamiento, validación y prueba

Los datos se parten en tres trozos con tres trabajos distintos:

| Trozo                 | Para qué sirve                                            | Se parece a              |
|-----------------------|-----------------------------------------------------------|--------------------------|
| Entrenamiento (train) | El modelo aprende de él                                   | Los apuntes              |
| Validación            | Tú eliges con él: qué modelo, qué profundidad, qué umbral | Los exámenes de práctica |
| Prueba (test)         | Mides una sola vez al final cuánto vale lo elegido        | El examen de verdad      |

La regla que más se rompe: la prueba no se usa para elegir nada. Si eliges mirando la prueba, ya no te dice cuánto vale el modelo con datos nuevos.

## Sobreajuste

El modelo se ajusta tanto a los datos de entrenamiento que aprende también su ruido y sus casualidades. Se ve así: acierto muy alto en entrenamiento y bastante más bajo en prueba. En la sesión 5, un árbol sin límite acierta el 100 % en entrenamiento y el 78 % en prueba.

Lo que se confunde: un acierto bajo en prueba no siempre es sobreajuste. Si la prueba trae ataques que no estaban en el entrenamiento (pasa en NSL-KDD), ningún ajuste lo arregla.

## Fuga de datos

El modelo usa al entrenar información que no tendrá cuando tenga que decidir de verdad. Ejemplos: una columna calculada a partir de la etiqueta, el escalado ajustado con los datos de prueba, o la misma IP en entrenamiento y en prueba. La fuga casi nunca da error: da números demasiado buenos.

## Baseline

El resultado de un modelo tonto que no aprende nada, por ejemplo uno que dice siempre «normal». Si tu modelo no lo supera claramente, no sirve. Con un 0,5 % de ataques, ese modelo tonto acierta el 99,5 %.

## Semilla (random\_state)

Muchos pasos usan azar: cómo se parten los datos, qué filas ve cada árbol. La semilla fija ese azar para que, si ejecutas dos veces, salga lo mismo. Sin semilla no puedes comparar dos versiones ni reproducir un resultado.

## Sesión 5 · Árboles, bosques y boosting

Todo el ejemplo usa el mismo grupo: 10 conexiones, 6 ataques (A) y 4 normales (N).

## Impureza: qué problema resuelve

Un árbol hace preguntas de sí o no («¿bytes enviados ≤ 28?») para separar ataques de normales. Para elegir la mejor pregunta necesita un número que diga lo mezclado que queda cada grupo. Ese número se llama impureza. Gini y entropía son dos formas de medirla.

## Gini

En una frase: la probabilidad de equivocarte si coges una conexión del grupo al azar y le pones una etiqueta también al azar, respetando las proporciones del grupo.

A mano. En el grupo hay un 60 % de ataques y un 40 % de normales. Te equivocas en dos casos:

- La conexión es un ataque (0,6) y dices «normal» (0,4): 0,6 × 0,4 = 0,24.
- La conexión es normal (0,4) y dices «ataque» (0,6): 0,4 × 0,6 = 0,24.

Gini = 0,24 + 0,24 = 0,48. La fórmula del cuaderno, 1 - (0,6² + 0,4²), da lo mismo.

| Grupo     | Gini   | Se lee                                 |
|-----------|--------|----------------------------------------|
| 10 A, 0 N | 0      | Puro: nunca te equivocas               |
| 6 A, 4 N  | 0,48   | Bastante mezclado                      |
| 5 A, 5 N  | 0,50   | Lo más mezclado posible con dos clases |

## Entropía

En una frase: cuántas preguntas de sí o no necesitas, de media, para saber la etiqueta de una conexión del grupo. Se mide en bits.

- Grupo puro: 0 preguntas. Ya sabes la respuesta. Entropía 0.
- Mitad y mitad: 1 pregunta. Entropía 1.
- 6 A y 4 N: un poco menos de una pregunta, porque casi siempre aciertas apostando por «ataque». Entropía 0,97.

La cuenta es -(0,6 × log₂ 0,6 + 0,4 × log₂ 0,4) = 0,6 × 0,737 + 0,4 × 1,322 = 0,97. No hace falta hacerla a mano: lo importante es la escala, de 0 (puro) a 1 (mitad y mitad).

Lo que se confunde: Gini y entropía no son dos modelos distintos. Son dos reglas para medir lo mismo, y casi siempre eligen las mismas preguntas. scikit-learn usa Gini por defecto porque es más rápido de calcular.

## Ganancia

En una frase: cuánto baja la impureza al hacer una pregunta. El árbol elige la pregunta con más ganancia.

A mano, una buena pregunta. Separa las 10 conexiones en dos grupos de 5:

| Grupo     | Contenido   | Gini                     |
|-----------|-------------|--------------------------|
| Izquierda | 5 A, 0 N    | 0                        |
| Derecha   | 1 A, 4 N    | 1 - (0,2² + 0,8²) = 0,32 |

Cada grupo tiene la mitad de las conexiones, así que la impureza después es la media: 0,5 × 0 + 0,5 × 0,32 = 0,16. Ganancia = 0,48 - 0,16 = 0,32.

Una mala pregunta. Deja dos grupos de 3 A y 2 N. Cada uno tiene Gini 0,48, igual que al principio. Ganancia = 0: la pregunta no ha separado nada.

## Profundidad y hojas

La profundidad es cuántas preguntas seguidas puede hacer el árbol. Las hojas son los grupos finales, donde ya no se pregunta más y se decide. Un árbol de profundidad 3 tiene como mucho 2 × 2 × 2 = 8 hojas. Sin límite, el árbol sigue preguntando hasta que cada hoja es pura, aunque sea con una sola conexión: ahí aparece el sobreajuste.

## Random forest: muestras con reemplazo

Cada árbol del bosque se entrena con una muestra distinta de las filas, sacada con reemplazo: se coge una fila al azar, se apunta, se devuelve y se vuelve a sacar.

A mano. Con 10 filas numeradas, una muestra podría ser 3, 7, 7, 1, 9, 3, 10, 2, 7, 5. Unas filas salen repetidas y otras no salen (aquí la 4, la 6 y la 8). Siempre se queda fuera alrededor de un tercio de las filas, así que cada árbol ve unos datos algo distintos y se equivoca en sitios distintos. Al votar, esos errores se compensan.

Además, en cada pregunta el árbol solo puede elegir entre unas pocas columnas al azar. Así los árboles no acaban todos iguales.

## Boosting y learning rate

En una frase: se entrenan árboles uno detrás de otro, y cada uno intenta corregir lo que los anteriores todavía fallan.

A mano (simplificado). Una conexión es un ataque, así que la respuesta correcta es 1. El primer árbol predice 0,2. Faltan 0,8.

|   Ronda | El árbol nuevo propone sumar   | Con learning_rate = 0,1 se suma   | Predicción   |
|---------|--------------------------------|-----------------------------------|--------------|
|       1 | 0,8                            | 0,08                              | 0,28         |
|       2 | 0,72                           | 0,072                             | 0,352        |

|   Ronda |   El árbol nuevo propone sumar |   Con learning_rate = 0,1 se suma |   Predicción |
|---------|--------------------------------|-----------------------------------|--------------|
|       3 |                          0,648 |                             0,065 |        0,417 |

El learning rate es qué parte de cada corrección te crees. Con 1 aceptarías la corrección entera de golpe, y como cada árbol también se equivoca, el modelo se pasa de largo. Con 0,1 avanza despacio y necesita más rondas, pero llega mejor. (En clasificación real la suma se hace en una escala de puntuación y luego se convierte en probabilidad, pero la idea es la misma.)

## Parada temprana

En cada ronda se mira el acierto en validación. Si deja de mejorar durante varias rondas seguidas (10 por defecto en HistGradientBoostingClassifier ), se para. Por eso con learning\_rate 0,1 el modelo se detuvo en 238 rondas y no en 1.000.

## Importancia por permutación

En una frase: desordenas los valores de una sola columna y miras cuánto empeora el modelo. Si empeora mucho, el modelo dependía de esa columna.

Ejemplo ilustrativo. El modelo acierta el 79 % en validación. Barajas la columna de bytes enviados y baja al 70 %: su importancia es 0,09. Barajas la del puerto y se queda en el 79 %: importancia 0, el modelo no la usaba.

Lo que se confunde: si dos columnas dicen casi lo mismo (paquetes y bytes), al barajar una el modelo tira de la otra y las dos parecen poco importantes.

## Sesión 6 · Clustering y anomalías

Aquí no hay etiqueta para aprender. Todo se apoya en dos ideas: lo que se parece está cerca y lo raro está lejos de lo demás. Por eso hay que saber medir distancias.

## Distancia

En una frase: cuánto se diferencian dos conexiones, sumando las diferencias de todas sus columnas.

A mano. Conexión A: 2 segundos y 500 bytes. Conexión B: 3 segundos y 300 bytes. La distancia habitual (euclídea) es la del teorema de Pitágoras:

<!-- formula-not-decoded -->

La duración aporta 1 y los bytes 40.000. La distancia la deciden casi solo los bytes, simplemente porque se miden con números más grandes.

## Escalado

En una frase: poner todas las columnas en la misma escala para que ninguna mande solo por sus unidades.

Lo más habitual es restar la media y dividir por la desviación típica (ver más abajo).

Ejemplo ilustrativo: si la duración tiene media 2,5 y desviación 0,5, y los bytes media 400 y desviación 100, A pasa a (-1, 1) y B a (1, -1). Ahora las dos columnas pesan lo mismo en la distancia.

Lo que se confunde: los árboles no necesitan escalado; k-means, DBSCAN, PCA, OneClass SVM y la regresión logística sí. Y los bytes, que van de 0 a millones, suelen pasarse antes por un logaritmo ( log1p ) para que unas pocas conexiones enormes no lo dominen todo.

## Centroide e inercia (k-means)

El centroide de un grupo es su punto medio: la media de cada columna. Con tres puntos (1, 1), (2, 1) y (3, 4), el centroide es (2, 2).

La inercia suma lo lejos que queda cada punto de su centroide, al cuadrado. Para esos tres puntos: 2 + 1 + 5 = 8. k-means busca los centros que hacen la inercia lo más pequeña posible.

Lo que se confunde: la inercia siempre baja al subir k (con un grupo por punto sería 0). Por eso no se elige el k con menos inercia, sino el codo: el punto donde añadir otro grupo deja de mejorar mucho.

## Silueta

En una frase: para cada punto compara lo cerca que está de su grupo con lo cerca que está del grupo vecino.

A mano. Un punto está de media a 2 de los de su grupo (a = 2) y a 8 de los del grupo vecino (b = 8). Silueta = (b - a) / el mayor de los dos = (8 - 2) / 8 = 0,75: está bien colocado.

| Silueta    | Se lee                          |
|------------|---------------------------------|
| Cerca de 1 | Bien dentro de su grupo         |
| Cerca de 0 | En la frontera entre dos grupos |
| Negativa   | Estaría mejor en el otro grupo  |

La silueta del modelo es la media de todos los puntos.

## Densidad (DBSCAN)

DBSCAN no pide cuántos grupos hay. Pide dos números: eps, el radio que cuenta como «cerca», y min\_samples, cuántos vecinos dentro de ese radio hacen falta para formar grupo. Los puntos que no tienen suficientes vecinos ni están junto a un grupo se marcan como ruido (etiqueta -1). En seguridad, ese ruido es la lista de candidatos a revisar.

## PCA y error de reconstrucción

En una frase: PCA busca unos pocos ejes nuevos que resumen muchas columnas que se mueven juntas.

Ejemplo. Paquetes enviados y bytes enviados casi siempre suben y bajan a la vez. En vez de dos columnas, basta un eje, «volumen», que guarda casi toda la información. Cada eje nuevo es un componente; la varianza explicada dice qué parte de la información guarda.

Para detectar anomalías: se aprende ese resumen con tráfico normal, se comprime cada conexión y se vuelve a descomprimir. El error de reconstrucción es lo que se pierde por el camino. Una conexión con muchos paquetes y casi ningún byte no encaja en el eje «volumen», se reconstruye mal y sale como rara.

Lo que se confunde: los componentes no son grupos. Son ejes, como las columnas, solo que combinados.

## Percentil

El percentil 99 es el valor por debajo del cual queda el 99 % de los datos. Si ordenas 1.000 puntuaciones de tráfico normal, el p99 es más o menos la que ocupa el puesto 990. Usarlo como umbral significa aceptar que un 1 % del tráfico normal dará alerta.

## Media, mediana, desviación típica, z y MAD

Diez minutos de consultas DNS de un equipo: 38, 40, 40, 41, 42, 39, 40, 43, 41 y 400. El último minuto es una exfiltración.

| Medida            | Qué es                                                  | Resultado   |
|-------------------|---------------------------------------------------------|-------------|
| Media             | Sumar todo y dividir entre 10                           | 76,4        |
| Mediana           | El valor del medio una vez ordenados                    | 40,5        |
| Desviación típica | Lo que se aleja un valor de la media, «de forma típica» | 107,9       |
| MAD               | La mediana de las distancias a la mediana               | 1,0         |

Un solo valor ha subido la media de unos 40 a 76 y la desviación hasta 108. La mediana y la MAD casi ni se enteran.

El z dice a cuántas «desviaciones típicas» está un valor de lo normal:

| Minuto             | z clásico, (x - media) / desviación   | z robusto, 0,6745 × (x - mediana) / MAD   |
|--------------------|---------------------------------------|-------------------------------------------|
| 400 (exfiltración) | 3,0: justo en el límite de alerta     | 242: alerta clarísima                     |
| 43 (normal)        | -0,3: parece normal                   | 1,7: normal                               |

El ataque se esconde a sí mismo en el z clásico, porque infla la media y la desviación con las que se le mide. El z robusto no se deja: por eso es el que se usa para alertas.

Lo que se confunde: el 0,6745 no es mágico. Solo hace que el z robusto se pueda leer en la misma escala que el clásico cuando no hay valores raros.

## contamination

Es el porcentaje de casos que decides marcar como anómalos. En Isolation Forest solo mueve el umbral: no cambia cómo puntúa el modelo, sino cuántas alertas salen. Elegirlo es una decisión de cuántas alertas puede revisar el equipo.

## Sesión 7 · Evaluar un detector

La matriz de confusión con números pequeños

Un día con 1.000 conexiones, de las que 10 son ataques. El modelo marca 20 como ataque y 8 de ellas lo son.

|           | El modelo dice ataque                 | El modelo dice normal            |
|-----------|---------------------------------------|----------------------------------|
| Es ataque | 8 (verdaderos positivos)              | 2 (falsos negativos: se escapan) |
| Es normal | 12 (falsos positivos: alertas falsas) | 978 (verdaderos negativos)       |

De esa tabla salen todas las métricas. Cada una responde a una pregunta distinta:

| Métrica              | Pregunta                  | Cuenta            |   Resultado |
|----------------------|---------------------------|-------------------|-------------|
| Exactitud (accuracy) | De todo, ¿cuánto acierto? | (8 + 978) / 1.000 |       0,986 |

| Métrica               | Pregunta                             | Cuenta                      | Resultado   |
|-----------------------|--------------------------------------|-----------------------------|-------------|
| Precisión             | De mis alertas, ¿cuántas son reales? | 8 / 20                      | 0,40        |
| Recall (sensibilidad) | De los ataques, ¿cuántos pillo?      | 8 / 10                      | 0,80        |
| F1                    | Un resumen de precisión y recall     | 2 × 0,4 × 0,8 / (0,4 + 0,8) | 0,53        |

La exactitud dice 98,6 % y, sin embargo, 12 de cada 20 alertas son falsas. Por eso con ataques raros se mira precisión y recall.

Lo que se confunde: precisión y exactitud suenan igual y no tienen nada que ver. Precisión: de lo que marco. Exactitud: de todo.

## Por qué F1 no es una media normal

F1 es la media armónica, que castiga cuando uno de los dos es muy bajo. Con precisión 1,0 y recall 0,1, la media normal daría 0,55, como si el modelo fuera aceptable. F1 da 0,18, que refleja que se escapan 9 de cada 10 ataques.

## Umbral

El modelo no dice «ataque» o «normal»: da una puntuación entre 0 y 1. El umbral es a partir de qué puntuación lo convertimos en alerta.

A mano. Seis conexiones con su puntuación, ordenadas: A 0,9 · N 0,8 · A 0,7 · N 0,4 · N 0,3 · A 0,2.

| Umbral   |   Alertas | Ataques pillados   |   Alertas falsas | Recall   | Precisión   |
|----------|-----------|--------------------|------------------|----------|-------------|
| 0,5      |         3 | 2 de 3             |                1 | 0,67     | 0,67        |
| 0,1      |         6 | 3 de 3             |                3 | 1,00     | 0,50        |

Bajar el umbral pilla más ataques a cambio de más alertas falsas. No hay umbral «correcto»: depende de cuántas alertas puede revisar el equipo y de lo que cuesta un ataque que se escapa.

## Coste

Se pone precio a cada error y se elige el umbral más barato. Con 50 por ataque que se escapa y 1 por alerta falsa, el ejemplo de 1.000 conexiones cuesta 50 × 2 + 1 × 12 = 112. Otro umbral que no deje escapar nada pero dé 200 alertas falsas costaría 50 × 0 + 1 × 200 = 200:

sale peor aunque pille todo.

## AUC

En una frase: la probabilidad de que, si coges un ataque y una conexión normal al azar, el modelo le dé más puntuación al ataque.

A mano con las seis conexiones de antes. Ataques: 0,9, 0,7 y 0,2. Normales: 0,8, 0,4 y 0,3. Hay 3 × 3 = 9 parejas ataque-normal. Cuenta en cuántas gana el ataque:

- El 0,9 gana a las tres normales: 3.
- El 0,7 gana al 0,4 y al 0,3: 2.
- El 0,2 no gana a ninguna: 0.

AUC = 5 / 9 = 0,56. Un modelo que puntuara al azar sacaría 0,5 y uno perfecto, 1. La curva ROC es el dibujo de todos los umbrales a la vez; el AUC es el área bajo ese dibujo y vale lo mismo que esta cuenta de parejas.

Lo que se confunde: el AUC no cambia si hay muchos o pocos ataques, porque compara ataques con normales por parejas. Por eso puede ser alto aunque casi todas las alertas sean falsas.

## AP (average precision)

En una frase: recorres la lista de más a menos puntuación y, cada vez que encuentras un ataque, apuntas la precisión hasta ese punto. La AP es la media de esas precisiones.

## A mano. Lista: A, N, A, N, N, A.

- Primer ataque, en el puesto 1: 1 de 1 son ataques → 1,00.
- Segundo ataque, en el puesto 3: 2 de 3 → 0,67.
- Tercer ataque, en el puesto 6: 3 de 6 → 0,50.

AP = (1,00 + 0,67 + 0,50) / 3 = 0,72.

Un modelo al azar saca una AP igual a la proporción de ataques. Aquí son la mitad (0,5); en una red real, con un 0,5 % de ataques, el azar saca 0,005. Por eso la AP sí cae cuando los ataques son raros: mide lo que vive el analista, la proporción de alertas que son reales.

## Validación cruzada y estratificar

En vez de una sola partición de validación, se hacen 5. Los datos se cortan en 5 trozos (pliegues); en cada vuelta uno valida y los otros cuatro entrenan. Salen 5 resultados: su media dice cuánto vale el modelo y su variación, cuánto depende de los datos que le toquen.

Estratificar es repartir los ataques por igual entre los pliegues. Con 50 ataques en 10.000 conexiones, cada pliegue recibe 10. Sin estratificar, un pliegue podría quedarse con 2 y otro con 18.

## Intervalo de confianza y bootstrap

Un intervalo de confianza del 95 % es el rango donde razonablemente está el valor real. Cuantos menos casos, más ancho.

El bootstrap lo calcula sin fórmulas: de los 25 ataques de la prueba se saca una muestra de 25 con reemplazo (como en el random forest), se calcula el recall y se repite 1.000 veces. Se ordenan los 1.000 recalls y se quitan el 2,5 % más bajo y el 2,5 % más alto. Lo que queda, de 0,52 a 0,88, es el intervalo.

## Pipeline

Una cadena de pasos (rellenar huecos, escalar, elegir columnas, modelo) que se ajusta entera solo con los datos de entrenamiento de cada vuelta. Sin pipeline es muy fácil escalar o elegir columnas con todos los datos antes de dividir, y eso es una fuga: la validación ya ha visto parte de la respuesta.

## Chuleta

| Concepto      | En una frase                                                                                |
|---------------|---------------------------------------------------------------------------------------------|
| Etiqueta      | La respuesta que el modelo aprende a dar (ataque o normal)                                  |
| Validación    | Los datos con los que eliges; la prueba solo mide, una vez                                  |
| Sobreajuste   | Aprenderse el entrenamiento, ruido incluido; acierta mucho en train y menos en prueba       |
| Fuga de datos | Usar al entrenar algo que no tendrás al decidir de verdad                                   |
| Baseline      | Lo que saca un modelo que no aprende nada                                                   |
| Gini          | Probabilidad de equivocarte etiquetando al azar dentro del grupo; 0 puro, 0,5 mitad y mitad |
| Entropía      | Preguntas de sí o no que necesitas para saber la etiqueta; 0 puro, 1 mitad y mitad          |
| Ganancia      | Cuánto baja la mezcla al hacer una pregunta                                                 |

| Concepto                    | En una frase                                                                  |
|-----------------------------|-------------------------------------------------------------------------------|
| Random forest               | Muchos árboles, cada uno con filas y columnas algo distintas, que votan       |
| Boosting                    | Árboles en cadena, cada uno corrige lo que falla el anterior                  |
| Learning rate               | Qué parte de cada corrección te crees                                         |
| Importancia por permutación | Lo que empeora el modelo al desordenar una columna                            |
| Distancia                   | Cuánto se diferencian dos casos sumando todas sus columnas                    |
| Escalado                    | Poner las columnas en la misma escala para que ninguna mande por sus unidades |
| Inercia                     | Lo lejos que quedan los puntos de sus centros; baja siempre al subir k        |
| Silueta                     | Si cada punto está más cerca de su grupo que del vecino; de -1 a 1            |
| PCA                         | Pocos ejes nuevos que resumen columnas que se mueven juntas                   |
| Error de reconstrucción     | Lo que se pierde al comprimir y descomprimir; alto si el caso no encaja       |
| Percentil 99                | El valor por debajo del cual queda el 99 %                                    |
| Mediana                     | El valor del medio; no se deja arrastrar por los extremos                     |
| z robusto                   | A cuántas «distancias típicas» está un valor, medido con mediana y MAD        |
| contamination               | Cuántos casos decides marcar como raros; mueve el umbral, no el modelo        |
| Precisión                   | De mis alertas, cuántas son reales                                            |
| Recall                      | De los ataques, cuántos pillo                                                 |
| Exactitud                   | De todo, cuánto acierto; engaña con ataques raros                             |
| Umbral                      | A partir de qué puntuación hay alerta; lo decide el SOC                       |

| Concepto               | En una frase                                                                  |
|------------------------|-------------------------------------------------------------------------------|
| AUC                    | Probabilidad de que un ataque puntúe más que una conexión normal              |
| AP                     | Media de la precisión cada vez que aparece un ataque en la lista              |
| Validación cruzada     | Repetir la validación con varios trozos y mirar media y variación             |
| Intervalo de confianza | El rango donde razonablemente está el valor real                              |
| Pipeline               | Los pasos de preparación y el modelo, ajustados juntos solo con entrenamiento |