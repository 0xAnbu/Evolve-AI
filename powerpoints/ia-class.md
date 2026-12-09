# **Sesión 1: Qué es la IA, Machine Learning y Deep Learning, y cómo se aplican a la ciberseguridad** 

Vamos a estudiar el cuaderno como si fuera una clase desde cero. No voy a asumir conocimientos previos de inteligencia artificial, estadística, programación orientada a datos ni aprendizaje automático. 

El objetivo no es simplemente entender qué hace cada instrucción de Python. Es comprender **qué problema estamos intentando resolver, por qué utilizamos cada técnica, qué información necesitamos, cómo aprende un detector, cómo evaluamos si funciona y qué problemas aparecen cuando lo llevamos a un SOC real** . 

Hay una idea que quiero que tengas presente durante todo el laboratorio: 

Un modelo de Machine Learning no es un programa que sabe qué es un ataque. Es un sistema que aprende relaciones estadísticas a partir de ejemplos y utiliza esas relaciones para clasificar situaciones nuevas. 

Esto tiene consecuencias importantes: puede aprender patrones equivocados, confundir actividad legítima con maliciosa, dejar de reconocer ataques que antes detectaba y producir miles de alertas inútiles. 

Precisamente eso es lo que intenta enseñarte este laboratorio. 

# **1. Visión general: ¿qué estamos construyendo?** 

Antes de entrar en las celdas, vamos a entender qué persigue la sesión. 

Imagina que trabajas en un SOC (Security Operations Center), es decir, un centro de operaciones de seguridad encargado de monitorizar una infraestructura, detectar amenazas e investigar incidentes. 

Tu organización tiene: 

- Miles de ordenadores. 

- Servidores internos y públicos. 

- Bases de datos. 

- Aplicaciones web. 

- Usuarios que se conectan a diario. 

- Conexiones hacia Internet. 

- Servicios expuestos. 

- Equipos que se comunican entre sí. 

Constantemente se generan eventos y conexiones de red. 

Entre toda esa actividad pueden aparecer: 

- Usuarios legítimos accediendo a aplicaciones. 

- Servidores intercambiando información. 

- Escaneos de puertos. 

- Intentos de fuerza bruta. 

- Denegaciones de servicio. 

- Comunicaciones con servidores de comando y control. 

- Exfiltración de información. 

- Actividad de malware. 

El problema es que el sistema no recibe una etiqueta diciendo: 

«Esta conexión es legítima». 

«Esta conexión pertenece a un atacante». 

Lo que recibe son datos. 

Por ejemplo: 

|**Origen**|**Destino**|**Puerto**|**Duración**|**Bytes enviados**|**Resultado**|
|---|---|---|---|---|---|
|192.168.1.20|10.0.0.10|443|0.5 s|1200|?|
|192.168.1.25|10.0.0.15|22|0.1 s|80|?|
|192.168.1.30|10.0.0.10|443|0.2 s|900|?|
|192.168.1.40|10.0.0.50|3389|0.0 s|0|?|



Queremos construir un sistema que, examinando características como estas, pueda determinar si una conexión es sospechosa. 

Este es el problema que vamos a resolver. 

## **1.1. ¿Qué es la Inteligencia Artificial (IA)?** 

La Inteligencia Artificial es el campo que estudia cómo construir sistemas capaces de realizar tareas que asociamos con capacidades inteligentes. 

Por ejemplo: 

- Reconocer imágenes. 

- Comprender lenguaje. 

- Resolver problemas. 

- Planificar acciones. 

- Tomar decisiones. 

- Identificar patrones. 

- Clasificar información. 

No toda la inteligencia artificial necesita aprender de datos. 

Podemos construir sistemas inteligentes mediante reglas que hemos programado manualmente. 

### **Ejemplo de IA mediante reglas** 

Imaginemos que queremos detectar intentos de fuerza bruta contra SSH. 

Podemos desarrollar un programa que aplique estas condiciones: 

None if failed_logins > 10: alert("Posible fuerza bruta") 

¿Qué está haciendo? 

El programa recibe el número de intentos fallidos de autenticación. 

Si supera 10, genera una alerta. 

No ha aprendido nada. Una persona ha definido previamente el comportamiento que debe seguir. 

Otro ejemplo: 

None if source_ip in malicious_ips: alert("Conexión desde IP maliciosa") 

Estamos aplicando una regla basada en una lista de indicadores de compromiso (IOC). 

Estos sistemas pueden ser muy útiles, pero tienen limitaciones: 

- Solo detectan aquello que hemos definido. 

- Necesitan mantenimiento. 

- No identifican automáticamente patrones que no hayamos contemplado. 

- Un atacante puede intentar evadir las condiciones establecidas. 

### **Metáfora** 

Imagina que quieres identificar vehículos sospechosos en una carretera. 

Una regla manual sería: 

«Si un coche circula a más de 180 km/h, márcalo como sospechoso». 

Es una condición que has definido tú. 

El problema es que un vehículo puede transportar mercancía ilegal circulando a 90 km/h. 

La regla no lo detectaría. 

La IA es el campo general que engloba distintas maneras de construir sistemas capaces de realizar esta clase de tareas. 

## **1.2. ¿Qué es Machine Learning (ML)?** 

Machine Learning es una rama de la Inteligencia Artificial. 

Su principal característica es que el sistema aprende patrones a partir de datos, en lugar de depender exclusivamente de reglas escritas manualmente. 

En lugar de decirle: 

«Considera maliciosa cualquier conexión que supere 1000 conexiones». 

Le proporcionamos ejemplos de conexiones legítimas y maliciosas, junto con sus características y sus etiquetas. 

El algoritmo analiza esos ejemplos e intenta encontrar relaciones que permitan distinguir ambas categorías. 

### **Ejemplo práctico** 

Imagina que tenemos estos datos: 

#### **Conexiones por segundo Errores SYN Etiqueta** 

|2|0.02|Normal|
|---|---|---|
|3|0.01|Normal|
|5|0.05|Normal|
|120|0.95|Ataque|
|150|0.98|Ataque|
|200|0.99|Ataque|



Un algoritmo podría observar que las conexiones maliciosas tienden a presentar: 

- Un número elevado de conexiones. 

- Una proporción elevada de errores SYN. 

A partir de esos ejemplos podría aprender una regla similar a: 

«Cuando el número de conexiones supera cierto umbral, existe una alta probabilidad de que se trate de un ataque». 

La diferencia fundamental es que **no hemos especificado manualmente el umbral: lo ha aprendido el algoritmo a partir de los datos** . 

No significa que haya comprendido qué es un ataque SYN flood. 

Significa que ha encontrado una relación estadística que permite distinguir los ejemplos de entrenamiento. 

### **Metáfora** 

Volvamos a los vehículos. 

En lugar de escribir reglas, enseñamos al sistema miles de fotografías de coches legítimos y vehículos utilizados para cometer delitos. 

Le indicamos cuáles pertenecen a cada categoría. 

El algoritmo busca características que permitan distinguirlos. 

Posteriormente le mostramos fotografías que no había visto y le pedimos que las clasifique. 

Si consigue hacerlo correctamente, ha aprendido patrones que se pueden aplicar a ejemplos nuevos. 

Eso es, de forma simplificada, Machine Learning. 

## **1.3. ¿Qué es Deep Learning (DL)?** 

Deep Learning es una subcategoría de Machine Learning. 

Utiliza redes neuronales artificiales compuestas por múltiples capas para aprender representaciones y relaciones complejas en los datos. 

Una red neuronal artificial está formada por unidades matemáticas conectadas entre sí. 

Cada capa recibe información, realiza operaciones y transmite un resultado a la siguiente. 

En términos simplificados: 

1. La primera capa recibe los datos. 

2. Las capas intermedias transforman y combinan información. 

3. Las últimas capas producen una predicción. 

A diferencia de un modelo sencillo, una red profunda puede aprender representaciones progresivamente más complejas. 

### **Ejemplo de ciberseguridad** 

Imagina que quieres detectar malware mediante el análisis de imágenes de archivos ejecutables. 

Puedes transformar los bytes de un ejecutable en una representación visual. 

Una red neuronal convolucional puede aprender patrones visuales asociados a determinadas familias de malware. 

Otros ejemplos de aplicaciones de Deep Learning son: 

- Clasificación de malware. 

- Detección de anomalías en secuencias de eventos. 

- Análisis de tráfico de red. 

- Identificación de patrones en comunicaciones. 

- Análisis de comportamiento de usuarios. 

- Detección de comportamientos sospechosos en sistemas. 

### **Metáfora** 

Imagina que estás aprendiendo a reconocer animales. 

Con un sistema de reglas puedes programar: 

«Si tiene cuatro patas y ladra, probablemente es un perro». 

Con Machine Learning muestras miles de ejemplos de perros y otros animales para que encuentre patrones. 

Con Deep Learning utilizas una arquitectura de múltiples capas que puede aprender representaciones visuales cada vez más complejas: bordes, formas, texturas y combinaciones de características. 

No significa que Deep Learning sea siempre mejor. Requiere más recursos y datos, y puede ser más difícil de interpretar. 

## **1.4. Diferencias entre IA, ML y DL** 

La relación es jerárquica: 

None INTELIGENCIA ARTIFICIAL (IA) `│ ├──` Sistemas basados en reglas `│ ├──` Reglas de detección `│ ├──` Sistemas expertos `│ └──` Motores de decisión `│ └──` MACHINE LEARNING (ML) `│ ├──` Árboles de decisión `├──` Regresión logística `├──` Random Forest `├──` Support Vector Machines `├──` K-Nearest Neighbors `│ └──` DEEP LEARNING (DL) `├──` Redes neuronales profundas `├──` CNN `├──` RNN `└──` Transformers 

No es una clasificación exhaustiva de todos los algoritmos, pero representa correctamente la relación entre estos conceptos. 

**Concept Qué es Ejemplo en ciberseguridad o** 

|IA|Campo general de<br>sistemas inteligentes.|Motor de reglas que identifica actividad<br>sospechosa.|
|---|---|---|
|ML|Sistemas que aprenden<br>patrones de datos.|Árbol que aprende a identificar<br>conexiones maliciosas.|
|DL|ML basado en redes|Red neuronal que identifica malware|
||neuronales profundas.|i<br>mediante patrones de bytes.|



**Importante:** el laboratorio utiliza árboles de decisión y regresión logística. Ambos son algoritmos de Machine Learning, pero ninguno es Deep Learning. 

La sesión introduce DL conceptualmente, aunque todavía no construye una red neuronal. 

# **2. Conceptos fundamentales que necesitas antes de empezar** 

Hay varios conceptos que el cuaderno da por supuestos. Vamos a establecerlos porque aparecen constantemente en las siguientes partes. 

## **2.1. Dataset** 

Un dataset es un conjunto de datos organizado. 

Normalmente se representa mediante una tabla: 

|**Duración**|**Bytes origen**|**Bytes destino**|**Errores SYN**|**Ataque**|
|---|---|---|---|---|
|0|100|200|0.0|No|
|10|500|1000|0.1|No|
|0|0|0|1.0|Sí|
|2|200|100|0.9|Sí|



Cada fila representa un ejemplo. 

Cada columna representa una propiedad o característica de ese ejemplo. 

En Machine Learning, estas características suelen llamarse _features_ . 

### **Metáfora** 

Imagina una ficha policial: 

- Altura. 

- Edad. 

- Color de ojos. 

- Color de pelo. 

- Nacionalidad. 

Cada persona sería una fila. 

Cada propiedad sería una columna. 

Un dataset es simplemente una colección organizada de fichas. 

En nuestro laboratorio, las fichas representan conexiones de red. 

## **2.2. Features o características** 

Una feature es una variable que describe un ejemplo y que puede utilizar el modelo para realizar una predicción. 

En nuestro caso: 

- Duración de la conexión. 

- Bytes enviados. 

- Bytes recibidos. 

- Número de conexiones. 

- Porcentaje de errores. 

- Protocolo utilizado. 

Estas características constituyen la información de entrada del modelo. 

Se suelen representar mediante la letra: 

#### 𝑋 

Si tenemos 1000 conexiones y 5 características: 

\[ X = \begin{bmatrix} x_{11} & x_{12} & x_{13} & x_{14} & x_{15}\\ x_{21} & x_{22} & x_{23} & x_{24} & x_{25}\\ \vdots & \vdots & \vdots & \vdots & \vdots\\ x_{1000,1} & x_{1000,2} & x_{1000,3} & x_{1000,4} & x_{1000,5} \end{bmatrix} \] 

Tenemos: 

- 1000 filas: 1000 conexiones. 

- 5 columnas: 5 características. 

No necesitas memorizar la notación matricial ahora mismo. Simplemente recuerda que  representa los datos que recibe el modelo. 𝑋 

## **2.3. Label o etiqueta** 

La etiqueta representa la respuesta correcta que asociamos a cada ejemplo. 

En nuestro laboratorio: 

- normal: conexión legítima. 

- neptune: ataque de denegación de servicio. 

- satan: reconocimiento. 

- guess_passwd: intento de adivinar contraseñas. 

- Etc. 

La etiqueta se representa habitualmente mediante: 

𝑦 

Por tanto: 

- 𝑋: características de las conexiones. 

- ● 𝑦: clasificación correcta de las conexiones. 

Ejemplo: 

|**duration**|**src_bytes**|**serror_rate**|**y**|
|---|---|---|---|
|10|500|0.05|Normal|
|0|0|0.95|Ataque|
|5|300|0.01|Normal|



El modelo recibe las características y aprende su relación con las etiquetas. 

## **2.4. Aprendizaje supervisado** 

El laboratorio utiliza principalmente aprendizaje supervisado ( _supervised learning_ ). 

Significa que durante el entrenamiento disponemos de ejemplos cuya respuesta correcta conocemos. 

Imagina que quieres enseñar a un niño a distinguir perros y gatos. 

Le enseñas fotografías y le indicas: 

- Esta fotografía es un perro. 

- Esta fotografía es un gato. 

- Esta fotografía es un perro. 

- Esta fotografía es un gato. 

El niño empieza a identificar características que diferencian ambas categorías. 

En Machine Learning hacemos algo conceptualmente parecido, aunque mediante algoritmos matemáticos. 

En nuestro caso: 

- Mostramos conexiones. 

- Le proporcionamos sus características. 

- Le proporcionamos sus etiquetas. 

- El algoritmo aprende una función que relaciona ambas. 

Formalmente: 



<!-- Start of picture text -->
𝑓(𝑋) →𝑦<br><!-- End of picture text -->

Durante el entrenamiento buscamos que el modelo encuentre una función  capaz 𝑓 de predecir correctamente las etiquetas. 

Después, cuando recibe conexiones nuevas, intentamos que produzca una predicción adecuada. 

### **¿Qué ocurriría si no tuviéramos etiquetas?** 

Imagina que capturas tráfico de red, pero no sabes cuáles son ataques. 

Dispones de millones de conexiones, pero nadie ha determinado cuáles son legítimas y cuáles maliciosas. 

En ese caso puedes plantearte técnicas de aprendizaje no supervisado ( _unsupervised learning_ ). 

Por ejemplo: 

- Agrupar comportamientos similares mediante clustering. 

- Identificar conexiones que se alejan del comportamiento habitual. 

- ● Encontrar anomalías. 

La diferencia es que no proporcionas al algoritmo una respuesta correcta para cada ejemplo durante el entrenamiento. 

Esto será importante en ciberseguridad porque conseguir datos correctamente etiquetados puede ser difícil y costoso. 

## **2.5. Clasificación y regresión** 

Son dos tipos de problemas habituales en Machine Learning. 

**Clasificación:** queremos asignar una categoría. 

Ejemplos: 

- Normal o ataque. 

- Malware o software legítimo. 

- Phishing o correo legítimo. 

- Usuario legítimo o cuenta comprometida. 

**Regresión:** queremos predecir un valor numérico. 

Ejemplos: 

- Número esperado de conexiones durante la siguiente hora. 

- Volumen de tráfico que recibirá un servidor. 

- Tiempo estimado hasta la finalización de un incidente. 

Este laboratorio trabaja principalmente con clasificación. 

## **2.6. Entrenamiento, predicción y evaluación** 

Hay tres momentos importantes. 

**Entrenamiento (** **_training_ ):** 

El algoritmo recibe ejemplos conocidos y ajusta sus parámetros para aprender patrones. 

**Predicción (** **_inference_ ):** 

El modelo recibe datos nuevos y utiliza lo aprendido para producir una clasificación. 

**Evaluación (** **_evaluation_ ):** 

Comprobamos cómo de bien clasifica los ejemplos. 

Una distinción fundamental: 

Que un modelo aprenda a clasificar correctamente los ejemplos que ya conoce no significa que vaya a clasificar correctamente los que nunca ha visto. 

Esta distinción será el eje de la Parte D. 

# **3. El dataset NSL-KDD: qué estamos analizando realmente** 

Antes de entrar en el código, necesitamos comprender los datos. 

El laboratorio utiliza NSL-KDD, un conjunto de datos creado para investigar y comparar sistemas de detección de intrusiones en redes. 

Es importante comprender que no estamos trabajando directamente con paquetes PCAP. 

Estamos trabajando con **registros que describen conexiones de red mediante características previamente calculadas** . 

El dataset deriva de KDD Cup 1999 y utiliza tráfico procedente de las evaluaciones DARPA de finales de los años noventa. Se diseñó como un benchmark para estudiar la detección de intrusiones y corregir algunos problemas del conjunto original. <u>IEEE Technology Navigator</u> 

## **3.1. ¿Qué representa cada registro?** 

Imagina que un equipo establece una conexión TCP contra un servidor. 

Una herramienta de monitorización podría observar: 

None Source IP:       192.168.1.10 Destination IP: 10.0.0.20 Destination port: 443 Protocol:        TCP Duration:        5 seconds Source bytes:    2000 Destination bytes: 8000 

A partir de esa conexión se pueden calcular características. 

#### Por ejemplo: 

- Cuánto ha durado. 

- Cuántos bytes se han enviado. 

- Cuántos bytes se han recibido. 

- Qué protocolo se ha utilizado. 

- Qué servicio se ha solicitado. 

- Si se han producido errores. 

- Cuántas conexiones similares se han observado recientemente. 

NSL-KDD proporciona precisamente registros de este estilo, junto con una etiqueta que identifica si la conexión pertenece a tráfico normal o a un ataque. 

## **3.2. Las 41 características** 

El dataset original contiene 41 características por registro. 

Se pueden agrupar conceptualmente en tres bloques: 

#### **1. Características básicas de la conexión** 

Describen propiedades directamente relacionadas con la conexión. 

Ejemplos: 

- duration 

- protocol_type 

- service 

- src_bytes 

- ● dst_bytes 

- flag 

#### **2. Características relacionadas con el contenido** 

Representan información relacionada con la actividad observada, como: 

- num_failed_logins 

- logged_in 

- num_compromised 

- root_shell 

- num_file_creations 

Estas variables permiten identificar comportamientos relacionados con autenticación, sesiones y determinadas actividades sospechosas. 

#### **3. Características estadísticas del tráfico** 

Describen el comportamiento de varias conexiones dentro de ventanas temporales o grupos de conexiones. 

Ejemplos: 

- count 

- srv_count 

- serror_rate 

- same_srv_rate 

- dst_host_count 

- dst_host_srv_count 

Estas características permiten observar patrones de actividad que no se pueden identificar examinando una única conexión de forma aislada. 

Esta separación es importante: un detector no siempre necesita examinar qué contiene una conexión. También puede detectar comportamientos sospechosos examinando cómo se relaciona esa conexión con otras. 

## **3.3. Los ficheros de entrenamiento y prueba** 

NSL-KDD proporciona dos ficheros que utilizaremos: 

**Fichero Propósito** 

KDDTrain+ Entrenar los modelos. .txt 

KDDTest+. Evaluar los modelos con registros diferentes. txt 

El primero contiene los ejemplos que el algoritmo utilizará para aprender. 

El segundo contiene ejemplos que no se utilizan durante el entrenamiento. 

La separación es fundamental para comprobar si el modelo ha aprendido patrones generales o simplemente ha memorizado características del conjunto de entrenamiento. 

Más adelante veremos que NSL-KDD tiene una particularidad: su conjunto de prueba incluye tipos de ataque que no aparecen en el entrenamiento. 

Esto hace que la evaluación sea más exigente, pero también introduce diferencias entre las distribuciones de ambos conjuntos. 

# **4. Parte A: Preparación del entorno, creación de utils.py y carga de datos** 

Esta parte tiene un objetivo aparentemente sencillo: preparar el entorno de trabajo para que podamos ejecutar el laboratorio. 

Sin embargo, hay varios conceptos importantes de Python y del tratamiento de datos que conviene comprender. 

## **4.1. ¿Qué es un entorno de trabajo?** 

Para desarrollar un modelo de Machine Learning necesitamos un entorno en el que podamos: 

- Ejecutar código Python. 

- Instalar bibliotecas. 

- Descargar datasets. 

- Almacenar ficheros. 

- Manipular información. 

- Entrenar algoritmos. 

El cuaderno permite utilizar tres entornos: 

#### **Google Colab** 

Es un servicio que permite ejecutar notebooks de Python en máquinas alojadas en Google. 

No necesitas instalar Python localmente. 

#### **Jupyter en VS Code** 

Visual Studio Code permite trabajar con notebooks y ejecutar código mediante un kernel de Jupyter. 

#### **GitHub Codespaces** 

Permite disponer de un entorno de desarrollo alojado en la nube y trabajar desde el navegador. 

### **¿Qué es un notebook?** 

Un notebook es un documento que combina: 

- Texto explicativo. 

- Código. 

- Resultados de ejecución. 

- Gráficos. 

- Tablas. 

La extensión habitual es .ipynb. 

A diferencia de un fichero Python convencional (.py), permite ejecutar fragmentos de código independientemente. 

Cada fragmento se denomina celda. 

Por ejemplo: 

None x = 10 print(x) 

Puedes ejecutar esa celda y obtener: 

None 10 

Posteriormente puedes ejecutar otra celda que utilice la variable x. 

Esto es importante porque las variables y los objetos creados durante la ejecución permanecen en la memoria del kernel. 

### **¿Qué es un kernel?** 

El kernel es el proceso que ejecuta el código del notebook. 

Cuando ejecutas: 

None x = 10 

La variable x queda almacenada en la memoria del kernel. 

Otra celda puede utilizarla: 

None print(x + 5) 

Resultado: 

None 15 

Si reinicias el kernel, desaparecen las variables que estaban almacenadas en memoria. 

Por eso el cuaderno indica que debes ejecutar las celdas en orden y, antes de entregar, reiniciar el kernel y ejecutar todo. 

Es una forma de comprobar que el laboratorio funciona desde cero y que no depende accidentalmente de variables que hayas creado en ejecuciones anteriores. 

**Metáfora:** el kernel es como una mesa de trabajo. Mientras trabajas, vas dejando herramientas, documentos y objetos sobre ella. Reiniciar el kernel equivale a vaciar la mesa. Después tienes que reconstruir todo siguiendo las instrucciones. 

## **4.2. Preparación del entorno: primera celda de código** 

Vamos a examinarla por bloques. 

### **Bloque 1: importación de bibliotecas** 

None 

import sys, os, subprocess, importlib.util, urllib.request 

Se importan diferentes módulos de Python. 

Un módulo es un conjunto de funcionalidades que podemos reutilizar sin tener que programarlas desde cero. 

Cada uno tiene una función: 

**Módulo Utilidad** sys Información sobre Python y acceso al intérprete que ejecuta el código. os Operaciones con el sistema operativo y el sistema de archivos. subprocess Ejecutar procesos externos, como instalar paquetes mediante pip. 

importlib. Comprobar si determinados módulos están disponibles. util 

urllib.req Realizar peticiones y descargar archivos desde Internet. uest 

Por ejemplo: 

None import os os.makedirs("data", exist_ok=True) 

Permite crear una carpeta. 

Y: 

None import urllib.request urllib.request.urlretrieve(url, destino) 

Permite descargar un fichero desde una URL y guardarlo en una ubicación. 

No necesitamos desarrollar estas funcionalidades nosotros mismos porque Python ya proporciona herramientas para hacerlo. 

**Bloque 2: detectar el entorno** 

None EN_COLAB = "google.colab" in sys.modules 

¿Qué hace? 

Comprueba si el módulo google.colab está cargado en el entorno actual. 

sys.modules contiene los módulos que están cargados en la sesión de Python. 

La expresión: 

None "google.colab" in sys.modules 

devuelve: 

- True si está presente. 

- False si no está presente. 

El resultado se guarda en una variable llamada EN_COLAB. 

Después: 

None print("Entorno:", "Google Colab" if EN_COLAB else "Jupyter en VS Code / Codespaces") 

Utiliza un operador condicional para mostrar un texto diferente según el resultado. 

Es equivalente a escribir: 

None if EN_COLAB: print("Google Colab") else: print("Jupyter en VS Code / Codespaces") 

#### **¿Por qué interesa?** 

Porque los diferentes entornos pueden tener diferencias en el almacenamiento, la instalación de dependencias y la persistencia de los archivos. 

Por ejemplo, en Colab puedes perder los ficheros almacenados en el entorno temporal cuando desconectas la sesión. 

**Bloque 3: comprobar la versión de Python** 

None print("Python:", sys.version.split()[0]) 

sys.version contiene información sobre la versión de Python. 

Por ejemplo: 

None 3.12.4 (main, ...) 

Cuando utilizamos: 

None .split() 

separamos el texto en función de los espacios. 

Y: 

None [0] 

selecciona el primer elemento. 

Resultado: 

None Python: 3.12.4 

#### **¿Por qué importa la versión?** 

Porque diferentes versiones de Python y de sus bibliotecas pueden tener diferencias de comportamiento. 

En un proyecto de Machine Learning es importante conocer el entorno en el que se ha entrenado un modelo para poder reproducirlo posteriormente. 

## **4.3. Instalación de bibliotecas** 

El siguiente bloque es: 

None paquetes = { "numpy": "numpy", "pandas": "pandas", "sklearn": "scikit-learn", "matplotlib": "matplotlib", "seaborn": "seaborn", "imblearn": "imbalanced-learn", "joblib": "joblib" } 

Aquí se define un diccionario. 

Un diccionario almacena pares de clave y valor. 

Por ejemplo: 

None persona = { "nombre": "Juan", "edad": 30 } 

En nuestro caso, el diccionario relaciona: 

- El nombre del módulo que queremos importar. 

- El nombre del paquete que tenemos que instalar mediante pip. 

Esto es necesario porque a veces el nombre utilizado para instalar una biblioteca no coincide exactamente con el utilizado para importarla. 

Ejemplo: 

None pip install scikit-learn 

Pero en Python: 

None import sklearn 

Por eso el código diferencia ambos nombres. 

### **¿Qué son estas bibliotecas?** 

Es importante que conozcas para qué sirve cada una. 

|**Biblioteca**|**Función**|**Aplicación en ciberseguridad**|
|---|---|---|
|NumPy|Operaciones numéricas y<br>matrices.|Manipulación de vectores y<br>matrices de características.|
|Pandas|Manipulación de datos<br>tabulares.|Analizar logs, conexiones y<br>datasets.|



|Scikit-learn|Algoritmos de Machine<br>Learning.|Entrenar clasificadores y evaluar<br>modelos.|
|---|---|---|
|Matplotlib|Representación gráfica.|Visualizar estadísticas y<br>resultados.|
|Seaborn|Visualización estadística.|Crear gráficos estadísticos.|
|Imbalanced-le<br>arn|Técnicas para conjuntos<br>desbalanceados.|Tratar datasets con muy pocos<br>ataques respecto al tráfico<br>legítimo.|
|Joblib|Serialización y<br>almacenamiento de objetos<br>Python.|Guardar y cargar modelos<br>entrenados.|



Veamos las tres más importantes para esta sesión. 

#### **NumPy** 

Permite trabajar eficientemente con matrices y operaciones matemáticas. 

Ejemplo: 

None import numpy as np datos = np.array([10, 20, 30]) print(datos.mean()) 

#### Resultado: 

None 20.0 

#### **Pandas** 

Permite trabajar con información tabular. 

Ejemplo: 

None import pandas as pd datos = pd.DataFrame({ "puerto": [22, 80, 443], "conexiones": [5, 20, 100] }) print(datos) 

Resultado: 

**puerto conexiones** 0 22 5 1 80 20 2 443 100 

Pandas es especialmente importante en este laboratorio porque NSL-KDD se puede representar como una tabla. 

#### **Scikit-learn** 

Es la biblioteca que utilizaremos para entrenar los modelos. 

Por ejemplo: 

None from sklearn.tree import DecisionTreeClassifier 

Nos proporciona un clasificador basado en árboles de decisión. 

En lugar de implementar matemáticamente todo el algoritmo desde cero, utilizamos una implementación ya disponible. 

### **¿Cómo comprueba si están instaladas?** 

None faltan = [ pip for mod, pip in paquetes.items() if importlib.util.find_spec(mod) is None 

] 

Aquí se utiliza una comprensión de listas ( _list comprehension_ ). 

Su objetivo es recorrer el diccionario y comprobar si cada módulo está disponible. 

Por ejemplo: 

None import importlib.util print(importlib.util.find_spec("numpy")) 

Si NumPy está instalado, devuelve información sobre dónde se encuentra el módulo. 

Si no está disponible, devuelve: 

None None 

Por tanto, el código guarda en faltan los paquetes que todavía no están instalados. 

#### Después: 

None if faltan: print("Instalando:", ", ".join(faltan)) subprocess.check_call([ sys.executable, "-m", "pip", "install", "-q", *faltan ]) 

Vamos por partes: 

- if faltan: comprueba que exista al menos un paquete pendiente. 

- sys.executable: identifica el intérprete de Python utilizado por el kernel. 

- ● -m pip: ejecuta pip desde ese intérprete. 

- install: solicita la instalación. 

- -q: reduce la cantidad de mensajes mostrados. 

● *faltan: incorpora todos los paquetes pendientes como argumentos. 

¿Por qué utilizar sys.executable -m pip en lugar de ejecutar simplemente pip install? 

Porque podemos tener diferentes instalaciones de Python en el sistema. 

Queremos instalar las bibliotecas en el mismo intérprete que ejecutará el notebook. Así evitamos situaciones como: 

«He instalado scikit-learn, pero Python sigue diciendo que no encuentra el módulo». 

### **Una observación importante** 

El código instala algunas bibliotecas que no se utilizan directamente en esta sesión. 

Por ejemplo, seaborn, imbalanced-learn y joblib. 

Probablemente se preparan para futuras sesiones del curso. 

En un entorno profesional conviene controlar también las versiones de las dependencias y utilizar ficheros como requirements.txt para reproducir el entorno. 

## **4.4. Descarga del dataset** 

Ahora llegamos al bloque: 

None BASE_URL = "https://raw.githubusercontent.com/defcom17/NSL_KDD/master/ " 

Define la URL desde la que se descargan los datos. 

El dataset está alojado en un repositorio de GitHub. 

Después: 

None os.makedirs("data", exist_ok=True) 

Crea la carpeta data. 

El parámetro: 

None exist_ok=True 

significa que no produce un error si la carpeta ya existe. 

A continuación: 

None for nombre in ["KDDTrain+.txt", "KDDTest+.txt"]: 

Recorre los dos ficheros necesarios: 

- KDDTrain+.txt 

- KDDTest+.txt 

Después: 

None destino = os.path.join("data", nombre) 

Construye su ruta de almacenamiento. 

Por ejemplo: 

None data/KDDTrain+.txt 

La siguiente condición es especialmente importante: 

None if not os.path.exists(destino): urllib.request.urlretrieve( BASE_URL + nombre.replace("+", "%2B"), destino ) 

Significa: 

«Si el fichero no existe en nuestra carpeta local, descárgalo». 

Si ya existe, no vuelve a descargarlo. 

### **¿Qué significa %2B?** 

Es una codificación utilizada en las URL. 

El carácter + tiene un significado especial en determinados contextos de codificación de URL. 

Para asegurarnos de que se interpreta como un carácter literal del nombre del archivo, se codifica como %2B. 

Por tanto: 

None KDDTrain+.txt 

se solicita mediante: 

None KDDTrain%2B.txt 

### **¿Por qué guardar los datos localmente?** 

Porque descargar los mismos ficheros repetidamente no tiene sentido. 

Una vez descargados, podemos cargarlos directamente desde el disco. 

Finalmente: 

None 

print(f"{nombre}: {os.path.getsize(destino) / 1e6:.1f} MB") 

Muestra el tamaño del archivo en megabytes. 

os.path.getsize() devuelve su tamaño en bytes. 

Dividir entre un millón permite mostrar aproximadamente los megabytes. 

### **¿Qué limitaciones tiene este mecanismo?** 

Es suficiente para un laboratorio, pero presenta algunas carencias desde una perspectiva profesional: 

- No verifica la integridad mediante un hash. 

- No comprueba que el fichero descargado sea realmente el esperado. 

- No fija una versión o commit específico del repositorio. 

- No contempla expresamente descargas interrumpidas o archivos corruptos. 

En un pipeline de producción, la integridad y procedencia de los datos son aspectos importantes. 

# **5. Parte A: creación de utils.py y carga del dataset** 

Ahora vamos a construir un pequeño módulo reutilizable. 

## **5.1. ¿Qué es un archivo .py?** 

Un archivo .py contiene código Python. 

Por ejemplo: 

None programa.py 

Puede contener funciones, variables, clases y otras instrucciones. 

La ventaja de separar el código en diferentes módulos es que podemos reutilizar funcionalidades sin tener que copiarlas continuamente. 

Imagina que tienes diez notebooks que necesitan cargar el mismo dataset. 

En lugar de escribir diez veces el código de carga, puedes crear un módulo común: 

None proyecto/ `│ ├──` utils.py `├──` sesion1.ipynb `├──` sesion2.ipynb `└──` data/ `├──` KDDTrain+.txt `└──` KDDTest+.txt 

Cada notebook puede importar las funciones de utils.py. 

Esto es lo que hace el siguiente código. 

## **5.2. La instrucción %%writefile** 

None %%writefile utils.py 

Es una instrucción especial de Jupyter denominada _cell magic_ . 

Indica que el contenido de la celda debe guardarse en un archivo llamado utils.py. 

No es una instrucción Python convencional y no se ejecuta de esta forma en un archivo .py normal. 

## **5.3. Importaciones y URL** 

None import os, urllib.request import pandas as pd NSL_URL = "https://raw.githubusercontent.com/defcom17/NSL_KDD/master/ " 

Se importan las herramientas que necesitará el módulo. 

En particular: 

- os: comprobar y crear rutas. 

- urllib.request: descargar datos. 

- pandas: cargar el dataset como una tabla. 

La URL se almacena en una constante llamada NSL_URL. 

Es simplemente una variable cuyo contenido no pretendemos modificar durante el funcionamiento normal del programa. 

## **5.4. Definición de columnas** 

None NSL_COLS = [ "duration", "protocol_type", "service", "flag", "src_bytes", "dst_bytes", ... "label", "difficulty" ] 

Aquí tenemos una de las partes más importantes para comprender cómo se cargan los datos. 

El fichero original es un archivo de texto donde las columnas están separadas por comas. 

Sin embargo, no estamos utilizando necesariamente una primera fila que contenga los nombres de las columnas. 

Por eso tenemos que proporcionárselos nosotros. 

Ejemplo simplificado: 

Supongamos que el archivo contiene: 

None 0,tcp,http,SF,181,5450,0,0,0,0,0,1,... 

Sabemos que el primer valor representa duration, el segundo protocol_type, etc. 

La lista NSL_COLS establece esa correspondencia. 

**Mucho cuidado:** el orden importa. 

Si intercambiamos accidentalmente los nombres de dos columnas, estaríamos interpretando los datos de manera incorrecta. 

Por ejemplo, podríamos terminar considerando que 181 representa el número de errores SYN cuando realmente representa los bytes enviados por el origen. 

El modelo aprendería a partir de información mal interpretada. 

## **5.5. ¿Qué significan las columnas más importantes?** 

Estas son algunas de las características que conviene conocer antes de continuar. 

|**Característica**|**Significado**|**Ejemplo**|
|---|---|---|
|duration|Duración de la conexión en<br>segundos.|Una conexión que dura 5<br>segundos.|
|protocol_typ<br>e|Protocolo utilizado.|TCP, UDP o ICMP.|
|service|Servicio de red solicitado.|HTTP, FTP, SSH, etc.|
|flag|Estado o resultado de la<br>conexión según la clasificación<br>del dataset.|SF,S0,REJ.|
|src_bytes|Bytes enviados desde el origen<br>hacia el destino.|Cliente→servidor.|
|dst_bytes|Bytes enviados desde el<br>destino hacia el origen.|Servidor→cliente.|
|land|Indica una conexión con<br>determinadas características<br>anómalas de origen y destino<br>coincidentes.|Dirección y puerto de origen<br>iguales a los de destino.|
|wrong_fragme<br>nt|Número de fragmentos<br>incorrectos.|Fragmentación IP anómala.|
|num_failed_l<br>ogins|Número de intentos fallidos de<br>autenticación.|Varios intentos de<br>contraseña incorrecta.|
|logged_in|Indica si se consiguió iniciar<br>sesión.|1 = sesión establecida.|
|root_shell|Indica si se obtuvo una shell<br>con privilegios de root.|1 = sí.|
|num_root|Número de operaciones<br>relacionadas con root según el<br>registro.|Actividad como<br>superusuario.|



|count|Número de conexiones hacia el<br>mismo host de destino<br>observadas en la ventana<br>temporal definida por el<br>dataset.|Muchas conexiones al<br>mismo servidor.|
|---|---|---|
|srv_count|Número de conexiones al<br>mismo servicio en dicha<br>ventana.|Muchas conexiones HTTP.|
|serror_rate|Proporción de conexiones con<br>errores SYN.|Numerosos intentos TCP<br>que no completan<br>correctamente el<br>establecimiento de<br>conexión.|
|rerror_rate|Proporción de conexiones con<br>determinados errores de<br>rechazo.|Conexiones rechazadas.|
|same_srv_rat<br>e|Proporción de conexiones<br>recientes hacia el mismo<br>servicio.|Muchas conexiones al<br>servicio HTTP.|
|diff_srv_rat<br>e|Proporción de conexiones<br>hacia servicios diferentes.|Variación de los servicios<br>solicitados.|
|dst_host_cou<br>nt|Número de conexiones<br>recientes hacia el mismo host<br>de destino.|Actividad concentrada en un<br>servidor.|
|dst_host_srv<br>_count|Número de conexiones hacia el<br>mismo servicio del host de<br>destino.|Actividad concentrada en un<br>servicio concreto.|



Hay una distinción importante. 

Cuando observamos: 

None serror_rate = 0.95 

No estamos observando directamente un paquete TCP SYN. 

Estamos utilizando una característica estadística previamente calculada que representa una proporción de conexiones con errores SYN. 

Por tanto, no tenemos que interpretar esa variable como si fuera el resultado de capturar un paquete individual. 

## **5.6. ¿Qué son label y difficulty?** 

Son dos columnas auxiliares que no debemos confundir con las 41 características originales. 

### **label** 

Es la etiqueta original del dataset. 

Puede contener: 

None normal neptune satan ipsweep guess_passwd 

Representa la clasificación conocida del registro. 

### **difficulty** 

Es un valor auxiliar del dataset relacionado con la dificultad de clasificación del ejemplo. 

No representa directamente la gravedad del ataque, el riesgo para una organización o la dificultad operativa de gestionar una alerta. 

No lo confundas con una puntuación de severidad de un SOC. 

## **5.7. La función load_nsl_kdd()** 

Ahora tenemos: 

None def load_nsl_kdd(split="train", base="data"): 

Vamos a descomponerlo. 

Estamos definiendo una función llamada load_nsl_kdd. 

Una función permite agrupar instrucciones bajo un nombre y ejecutarlas cuando las necesitamos. 

Tiene dos parámetros: 

- split: qué conjunto queremos cargar. 

- base: dónde se encuentran los archivos. 

Si no indicamos nada: 

None load_nsl_kdd() 

utiliza: 

None split="train" base="data" 

Es decir, intenta cargar el conjunto de entrenamiento desde la carpeta data. 

Después: 

None name = ("KDDTrain+.txt" if split == "train" else "KDDTest+.txt") 

Selecciona el fichero. 

Si split es train, selecciona el entrenamiento. 

En cualquier otro caso, selecciona el de prueba. 

Una pequeña mejora para un entorno profesional sería comprobar que split únicamente puede tomar los valores train o test. Tal como está escrita, cualquier valor diferente de train seleccionará silenciosamente el test. 

A continuación: 

None path = os.path.join(base, name) 

Construye la ruta del archivo. 

Después: 

None if not os.path.exists(path): 

Comprueba si el archivo existe. 

Si no existe: 

None os.makedirs(base, exist_ok=True) 

Crea el directorio. 

Y: 

None url = NSL_URL + name.replace("+", "%2B") urllib.request.urlretrieve(url, path) 

Lo descarga. 

Finalmente encontramos: 

None df = pd.read_csv(path, header=None, names=NSL_COLS) 

Esta instrucción carga el fichero como un DataFrame de Pandas. 

### **¿Qué es un DataFrame?** 

Un DataFrame es una estructura de datos tabular. 

Es decir, una tabla con filas y columnas. 

Por ejemplo: 

None import pandas as pd 

df = pd.DataFrame({ "ip": ["192.168.1.10", "192.168.1.20"], "port": [22, 443], "attack": [0, 1] }) 

Tendremos: 

**ip port attack** 0 192.168.1.10 22 0 

- 1 192.168.1.20 443 1 

En nuestro laboratorio, df contendrá las 125.973 conexiones del conjunto de entrenamiento. 

Los parámetros de read_csv significan: 

- path: ubicación del archivo. 

- header=None: el archivo no tiene una fila inicial con nombres de columnas. 

- names=NSL_COLS: nosotros proporcionamos los nombres. 

## **5.8. Creación de la columna is_attack** 

Esta es probablemente la operación más importante de toda la función: 

None df["is_attack"] = (df["label"] != "normal").astype(int) 

Vamos a entenderla porque la utilizaremos durante todo el laboratorio. 

Recordemos que label contiene diferentes categorías: 

None normal neptune satan ipsweep guess_passwd ... 

Sin embargo, para empezar queremos resolver un problema sencillo: 

#### **¿Esta conexión es normal o es un ataque?** 

No queremos diferenciar todavía entre los distintos tipos de ataque. 

Queremos una clasificación binaria. 

Por eso creamos una columna nueva: 

None is_attack 

La expresión: 

None df["label"] != "normal" 

compara cada etiqueta con el texto normal. 

Devuelve: 

- False cuando la conexión es normal. 

- True cuando la etiqueta representa un ataque. 

Ejemplo: 

**label Resultado de la comparación** normal False neptune True satan True ipsweep True 

Posteriormente: 

None .astype(int) 

transforma los valores booleanos en números: 

● False → 0. 

● True → 1. 

Resultado: 

**label is_attack** normal 0 neptune 1 satan 1 ipsweep 1 guess_passwd 1 

¿Por qué hacemos esto? 

Porque muchos algoritmos de clasificación trabajan con etiquetas numéricas y porque queremos simplificar inicialmente el problema. 

Estamos pasando de una clasificación con múltiples categorías a una clasificación binaria. 

Esto se denomina **clasificación binaria (** **_binary classification_ )** . 

Un detalle importante: al crear is_attack no estamos añadiendo información nueva sobre el ataque. Estamos transformando la etiqueta original para facilitar el problema que queremos resolver. 

## **5.9. Carga del dataset desde el notebook** 

La siguiente celda es: 

None 

from utils import load_nsl_kdd df = load_nsl_kdd("train") print(df.shape) df.head() 

Primero: 

None 

from utils import load_nsl_kdd 

Importa la función desde el archivo utils.py. 

Después: 

None df = load_nsl_kdd("train") 

Ejecuta la función y almacena el resultado en una variable denominada df. 

Y finalmente: 

None print(df.shape) 

Muestra las dimensiones del DataFrame. 

El resultado esperado es: 

None (125973, 44) 

¿Qué significa? 

- 125.973 filas: conexiones analizadas. 

- 44 columnas: características y metadatos. 

¿Por qué tenemos 44 columnas si NSL-KDD tiene 41 características? 

Porque: 

41 + 1 + 1 + 1 = 44 

Es decir: 

- 41 features originales. 

- 1 columna label. 

- 1 columna difficulty. 

- 1 columna is_attack, que acabamos de crear. 

Después: 

None df.head() 

Muestra las cinco primeras filas. 

Es una primera comprobación visual para asegurarnos de que los datos se han cargado correctamente. 

**Conclusión de la Parte A:** ya tenemos los datos cargados en memoria, organizados en una tabla y con una etiqueta binaria que permite distinguir conexiones normales y ataques. 

# **6. Parte B: análisis exploratorio de datos (EDA)** 

Esta parte introduce una práctica fundamental en cualquier proyecto de Machine Learning: 

#### **Antes de entrenar un modelo, hay que comprender los datos.** 

Esta fase se conoce como _Exploratory Data Analysis_ (EDA), o análisis exploratorio de datos. 

¿Por qué necesitamos hacerlo? 

Imagina que te entregan millones de registros de un firewall y te dicen: 

«Entrena un modelo que detecte intrusiones». 

¿Empezarías inmediatamente a ejecutar algoritmos? 

Sería un error. 

Primero necesitas conocer: 

- Qué contiene cada columna. 

- Qué valores aparecen. 

- Qué proporción de registros son ataques. 

- Qué clases de ataques existen. 

- Si hay valores nulos. 

- Si existen valores extremos. 

- Qué variables podrían ser útiles. 

- Qué características permiten distinguir tráfico legítimo y malicioso. 

Un modelo puede entrenarse perfectamente con datos incorrectos, sesgados o poco representativos. 

Y el resultado puede ser un detector aparentemente funcional que en realidad no sirve para el entorno que quieres proteger. 

## **6.1. Primera instrucción: proporción de ataques** 

None 

print(df["is_attack"].value_counts(normalize=True)) 

Vamos a dividir esta instrucción. 

**df["is_attack"]** 

Selecciona la columna is_attack del DataFrame. 

El resultado es una Serie de Pandas. 

Una Serie es básicamente una columna de datos. 

**.value_counts()** 

Cuenta cuántas veces aparece cada valor. 

Por ejemplo: 

None datos = [0, 0, 0, 1, 1] pd.Series(datos).value_counts() 

Resultado: 

None 0    3 1    2 

Tenemos tres registros normales y dos ataques. 

**normalize=True** 

En lugar de mostrar cantidades absolutas, calcula proporciones. 

Resultado: 

None 0    0.6 1    0.4 

Esto equivale a: 

- 60 % de registros normales. 

- 40 % de ataques. 

En nuestro dataset obtenemos: 

|**Clase**|**Registros**|**Proporción**|
|---|---|---|
|Normales|67.343|53,46 %|
|Ataques|58.630|46,54 %|
|Total|125.973|100 %|



### **¿Por qué interesa conocer esta proporción?** 

Porque nos permite conocer la distribución de clases. 

Y esto tiene una importancia enorme en Machine Learning. 

Imagina que tienes un dataset con: 

- 99.990 conexiones normales. 

- 10 conexiones maliciosas. 

Un modelo que clasifica absolutamente todas las conexiones como normales conseguiría: 

\[ Accuracy = 99.99\% \] 

Sin embargo, no detectaría absolutamente ningún ataque. 

Por tanto, la distribución de clases afecta directamente a la interpretación de los resultados. 

Más adelante volveremos a este problema en la Parte E. 

## **6.2. ¿Qué es la tasa base (** **_base rate_ )?** 

La tasa base es la frecuencia con la que aparece un determinado acontecimiento antes de que apliquemos nuestro sistema de detección. 

En nuestro caso: 



<!-- Start of picture text -->
𝑇𝑎𝑠𝑎 𝑏𝑎𝑠𝑒= 𝐶𝑜𝑛𝑒𝑥𝑖𝑜𝑛𝑒𝑠 𝑚𝑎𝑙𝑖𝑐𝑖𝑜𝑠𝑎𝑠<br>𝑇𝑜𝑡𝑎𝑙 𝑑𝑒 𝑐𝑜𝑛𝑒𝑥𝑖𝑜𝑛𝑒𝑠<br><!-- End of picture text -->

Si en una red se producen 10 ataques entre 100.000 conexiones: 



<!-- Start of picture text -->
10<br>= 0. 0001<br>100000<br><!-- End of picture text -->

Expresado como porcentaje: 

\[ 0.01\% \] 

Esa sería la tasa base de ataques en ese conjunto de eventos. 

#### **¿El 46,54 % de NSL-KDD representa la tasa base de una red real?** 

No. 

NSL-KDD es un conjunto de referencia preparado para investigación y comparación de algoritmos. 

No es una muestra aleatoria y representativa del tráfico cotidiano de una organización. 

En una red de producción normalmente existe muchísimo más tráfico legítimo que malicioso. 

### **Ejemplo metafórico** 

Imagina que quieres entrenar a un vigilante para identificar incendios. 

Le proporcionas 100 fotografías: 

- 50 fotografías de incendios. 

- 50 fotografías de situaciones normales. 

El vigilante aprende a reconocer incendios bastante bien. 

Ahora lo contratas para vigilar una ciudad en la que, de cada 100.000 edificios observados, solo uno está sufriendo un incendio. 

Su situación ha cambiado completamente. 

En el entrenamiento, los incendios eran frecuentes. 

En la realidad, son extraordinariamente infrecuentes. 

Por eso la proporción de ataques de un dataset de entrenamiento no debe confundirse con la proporción de ataques que encontraremos en una red real. 

## **6.3. Segunda instrucción: distribución de etiquetas originales** 

None print(df["label"].value_counts().head(10)) 

Esta instrucción es parecida a la anterior, pero ahora utilizamos la etiqueta original. 

Recordemos la diferencia: 

is_attack: 

None normal ataque 

label: 

None normal neptune satan ipsweep guess_passwd ... 

Cuando ejecutamos: 

None df["label"].value_counts() 

contamos las apariciones de cada categoría. 

Después: 

None .head(10) 

mostramos únicamente las diez categorías más frecuentes. 

### **¿Por qué queremos conocerlas?** 

Porque dos detectores pueden tener un rendimiento aparentemente similar, pero comportarse de forma muy diferente según el tipo de ataque. 

Por ejemplo: 

Un detector puede identificar extraordinariamente bien ataques de denegación de servicio, pero tener dificultades para reconocer intentos de escalada de privilegios. 

Si únicamente observáramos: 

None Normal Ataque 

perderíamos esa información. 

### **Las cuatro grandes familias de ataques de NSL-KDD** 

NSL-KDD organiza los ataques en cuatro grandes categorías. 

##### **1. DoS: Denial of Service** 

Denegación de servicio. 

Objetivo: impedir que un servicio esté disponible para sus usuarios legítimos. 

Imagina que tienes un servidor web capaz de atender 1.000 conexiones simultáneas. 

Un atacante genera una cantidad enorme de conexiones y consume los recursos del servidor. 

Como consecuencia: 

- El servidor se satura. 

- Las conexiones legítimas no consiguen establecerse. 

- ● El servicio deja de responder correctamente. 

Ejemplos de etiquetas: 

#### **Ataque Descripción general** 

|neptu<br>ne|Denegación de servicio asociada a inundaciones de conexiones TCP<br>SYN.|
|---|---|
|smurf|Ataque basado en tráfico ICMP amplificado.|
|teard<br>rop|Ataque que explota el procesamiento de fragmentos IP.|
|back|Ataque contra servicios web que provoca denegación de servicio.|
|land|Ataque basado en conexiones con direcciones y puertos de origen y<br>destino coincidentes.|
|pod|Ping of Death.|



Es la familia dominante en este dataset. 

Aparecen 45.927 registros. 

##### **2. Probe: reconocimiento o sondeo** 

Objetivo: recopilar información sobre sistemas, servicios y puertos. 

Antes de atacar una infraestructura, normalmente interesa conocer qué servicios están disponibles. 

Ejemplos: 

- Identificar equipos activos. 

- Escanear puertos. 

- Descubrir servicios. 

- Identificar posibles objetivos. 

Es el comportamiento que podrías observar, por ejemplo, durante determinadas fases de reconocimiento de una infraestructura. 

Ejemplos de etiquetas: 

#### **Ataque Descripción** 

nmap Actividad de reconocimiento mediante exploración de red. 

ipswee Exploración de direcciones IP. p 

portsw Exploración de puertos. eep 

satan Actividad de sondeo y reconocimiento. 

Total: 11.656 registros. 

##### **3. R2L: Remote to Local** 

Representa ataques mediante los cuales un atacante remoto intenta obtener acceso local a un sistema. 

Imagina que tienes un servidor FTP. 

Un atacante que se encuentra fuera de la organización intenta utilizar una vulnerabilidad o credenciales para conseguir acceso. 

El objetivo es pasar de no tener acceso local al sistema a disponer de alguna capacidad de ejecución o acceso. 

Ejemplos: 

|**Ataque**|**Descripción**|
|---|---|
|guess_pa<br>sswd|Intentos de adivinar contraseñas.|
|ftp_writ<br>e|Abuso de funcionalidades FTP para obtener capacidades de<br>escritura.|
|imap|Actividad de ataque relacionada con IMAP.|
|phf|Explotación histórica de una aplicación web CGI.|
|warezcli<br>ent|Actividad relacionada con el acceso o descarga no autorizada de<br>software.|
|warezmas<br>ter|Actividad relacionada con servidores de distribución de software.|
|multihop|Ataque con utilización de múltiples saltos.|
|spy|Actividad de espionaje.|



Total: 995 registros. 

##### **4. U2R: User to Root** 

User to Root. 

Representa situaciones en las que un atacante que dispone de acceso como usuario normal busca elevar sus privilegios hasta conseguir permisos de administrador o root. 

Ejemplo: 

Imagina que un atacante consigue acceder a una máquina Linux como un usuario sin privilegios: 

None whoami 

Resultado: 

None www-data 

Su objetivo es conseguir: 

None whoami 

Resultado: 

None root 

Esto representa una escalada de privilegios. 

Ejemplos: 

|**Ataque**|**Descripción**|
|---|---|
|buffer_over|Explotación de desbordamientos de memoria.|
|flow||
|loadmodule|Carga no autorizada de módulos.|
|perl|Actividad de explotación relacionada con Perl.|
|rootkit|Actividad relacionada con rootkits.|



Total: 52 registros. 

### **Resumen de familias** 

|**Familia**|**Número de registros**|**Proporción sobre ataques**|
|---|---|---|
|DoS|45.927|78,33 %|
|Probe|11.656|19,88 %|
|R2L|995|1,70 %|
|U2R|52|0,09 %|
|Total|58.630|100 %|



La etiqueta individual que domina es: 

None neptune 

Con 41.214 registros. 

Representa aproximadamente: 

- 32,72 % de todo el dataset. 

- 70,29 % de los registros de ataque. 

### **¿Por qué es importante esta distribución?** 

Porque un modelo podría aprender a identificar extraordinariamente bien neptune y, aun así, tener problemas con los ataques menos representados. 

Imagina un examen con 100 preguntas: 

- 80 son sobre TCP SYN. 

- 15 son sobre reconocimiento. 

- 4 son sobre acceso remoto. 

- 1 es sobre escalada de privilegios. 

Si alguien obtiene una nota extraordinaria, eso no demuestra que domine igualmente todos los temas. 

La distribución importa. 

Además, la representatividad de los ataques importa tanto como la cantidad de ejemplos. 

Un modelo entrenado con miles de conexiones de un ataque histórico no necesariamente reconocerá un ataque moderno con un comportamiento diferente. 

## **6.4. Tercera instrucción: distribución de protocolos** 

None 

print(df["protocol_type"].value_counts()) 

Esta vez contamos los valores de protocol_type. 

En NSL-KDD encontramos principalmente: 

- TCP. 

- UDP. 

- ICMP. 

¿Qué significa cada uno? 

#### **TCP (Transmission Control Protocol)** 

Protocolo orientado a establecer una comunicación fiable. 

Por ejemplo: 

- HTTPS. 

- SSH. 

- FTP. 

#### **UDP (User Datagram Protocol)** 

Protocolo que permite transmitir datagramas sin establecer una conexión TCP. 

Por ejemplo: 

- DNS. 

- Determinadas comunicaciones multimedia. 

- Algunos protocolos de descubrimiento. 

#### **ICMP (Internet Control Message Protocol)** 

Protocolo utilizado para comunicaciones y mensajes relacionados con el funcionamiento y diagnóstico de la red. 

Por ejemplo: 

None ping 8.8.8.8 

Utiliza mensajes ICMP Echo Request y Echo Reply en condiciones normales. 

### **¿Por qué interesa conocer el protocolo?** 

Porque diferentes ataques y comportamientos pueden estar asociados a diferentes protocolos. 

Por ejemplo: 

- Un SYN flood está relacionado con TCP. 

- Un flood basado en UDP puede generar un volumen anómalo de tráfico UDP. 

- Determinados ataques de reconocimiento pueden utilizar ICMP. 

Además, un modelo puede encontrar diferencias estadísticas entre distintos tipos de tráfico. 

No significa que TCP sea sospechoso ni que UDP sea legítimo. 

Simplemente son características que pueden aportar información. 

## **6.5. Cuarta instrucción: estadísticas descriptivas** 

None cols = [ "duration", "src_bytes", "dst_bytes", "count", "serror_rate" ] df[cols].describe().T 

Aquí introducimos un concepto importante de estadística: 

**La estadística descriptiva permite resumir las características de un conjunto de datos.** 

En lugar de examinar las 125.973 conexiones individualmente, calculamos determinados indicadores que nos ayudan a comprender cómo se distribuyen los valores. 

Primero seleccionamos cinco columnas: 

None df[cols] 

Después: 

None .describe() 

Calcula diferentes estadísticas. 

### **¿Qué representa cada estadístico?** 

#### **Estadístico Significado** 

count Número de valores no nulos. 

mean Media aritmética. 

std Desviación estándar. min Valor mínimo. 25% Primer cuartil. 50% Mediana o segundo cuartil. 75% Tercer cuartil. max Valor máximo. 

Vamos a entenderlos. 

### **Media (** **_mean_ )** 

Es el promedio. 

Si tenemos: 

None 2, 4, 6 

La media es: 



<!-- Start of picture text -->
2+4+6<br>= 4<br>3<br><!-- End of picture text -->

### **Mediana (** **_median_ )** 

Es el valor central cuando ordenamos los datos. 

Ejemplo: 

None 2, 4, 6, 8, 10 

La mediana es: 



<!-- Start of picture text -->
6<br><!-- End of picture text -->

Si hay un número par de elementos, se calcula la media de los dos valores centrales. 

La mediana es especialmente interesante cuando existen valores extremos. 

Ejemplo: 

None 2, 3, 3, 4, 1000 

La media es: 

202. 4 

Pero la mediana es: 



<!-- Start of picture text -->
3<br><!-- End of picture text -->

La media queda muy afectada por el valor extremo. 

La mediana representa mejor el valor central de esta pequeña muestra. 

### **Desviación estándar (** **_standard deviation_ )** 

Mide cuánto se dispersan los datos alrededor de la media. 

Imagina dos conjuntos: 

None A = [9, 10, 11] B = [1, 10, 19] 

Ambos tienen una media de 10. 

Pero en B los valores están mucho más separados. 

Por tanto, B tiene una desviación estándar mayor. 

### **Cuartiles** 

Los cuartiles dividen los datos ordenados en cuatro partes. 

- Primer cuartil: el 25 % de los datos queda por debajo. 

- Segundo cuartil: el 50 % queda por debajo. Es la mediana. 

- Tercer cuartil: el 75 % queda por debajo. 

Esto permite entender cómo están distribuidos los datos sin necesidad de visualizar cada registro. 

### **¿Qué hace .T?** 

None .T 

Transpone la tabla. 

Es decir, intercambia filas y columnas para que las características queden en filas y los estadísticos en columnas. 

Es una cuestión de presentación que facilita la lectura. 

## **6.6. ¿Por qué algunas características tienen escalas muy diferentes?** 

Esta es una de las preguntas del laboratorio. 

El problema aparece cuando observamos las magnitudes de las diferentes características. 

Los rangos aproximados que aparecen en el dataset son: 

|**Característica**|**Valor mínimo**|**Valor máximo**|
|---|---|---|
|duration|0|42.908|
|src_bytes|0|1.379.964.000|
|dst_bytes|0|1.309.937.000|
|count|0|511|
|serror_rate|0|1|



¿Por qué es importante? 

Porque las características utilizan escalas muy diferentes. 

Por ejemplo: 

None duration = 5 src_bytes = 100000 serror_rate = 0.8 

Son tres magnitudes que representan cosas completamente diferentes. 

No podemos interpretar directamente que src_bytes sea más importante porque contiene un número mayor. 

El tamaño numérico no implica mayor importancia predictiva. 

### **Metáfora: metros y kilómetros** 

Imagina que quieres comparar: 

- La longitud de una habitación expresada en metros. 

- La distancia entre ciudades expresada en kilómetros. 

Los números utilizan escalas diferentes. 

Una habitación puede medir: 

None 

5 metros 

Y la distancia entre dos ciudades: 

None 

100 kilómetros 

No tendría sentido concluir que la segunda magnitud es 20 veces más importante simplemente porque el número es mayor. 

En Machine Learning ocurre algo parecido. 

### **¿Qué es Feature Scaling?** 

Feature Scaling significa transformar las características para que tengan escalas más comparables. 

Hay varias técnicas. 

##### **StandardScaler** 

Transforma una característica restándole la media y dividiéndola por su desviación estándar: 



<!-- Start of picture text -->
𝑧= 𝑥−µ<br>σ<br><!-- End of picture text -->

Donde: 

- 𝑥: valor original. 

- µ: media de la característica. 

- σ: desviación estándar. 

El resultado es una característica cuya media y desviación estándar quedan normalizadas aproximadamente a 0 y 1, respectivamente. 

##### **MinMaxScaler** 

Transforma los valores para situarlos normalmente entre 0 y 1: 



<!-- Start of picture text -->
𝑥−𝑥𝑚𝑖𝑛<br>𝑥' =<br>𝑥𝑚𝑎𝑥−𝑥𝑚𝑖𝑛<br><!-- End of picture text -->

Por ejemplo: 

Si los valores originales están entre 0 y 100: 

- 0 se transforma en 0. 

- 50 se transforma en 0,5. 

- 100 se transforma en 1. 

##### **RobustScaler** 

Utiliza estadísticas robustas frente a valores extremos, normalmente la mediana y el rango intercuartílico. 

Es especialmente útil cuando existen valores extremos que distorsionan la media y la desviación estándar. 

### **¿Todos los algoritmos necesitan escalado?** 

No. 

Esta es una distinción importante. 

|**Algoritmo**|**¿Suele necesitar escalado?**|
|---|---|
|K-Nearest Neighbors|Sí, normalmente.|
|SVM|Sí, normalmente.|
|Regresión logística|Habitualmente recomendable.|
|Redes neuronales|Generalmente recomendable.|
|Árboles de decisión|Normalmente no.|
|Random Forest|Normalmente no.|



¿Por qué? 

Porque un árbol de decisión toma decisiones comparando valores con umbrales. 

Por ejemplo: 

None serror_rate > 0.5 

No necesita calcular distancias entre características de distintas escalas. 

En cambio, K-Nearest Neighbors compara distancias entre puntos. 

Si una característica tiene valores de cientos de miles y otra está entre 0 y 1, la primera podría dominar artificialmente el cálculo de distancias. 

Por eso el escalado es importante. 

**Conclusión:** conocer la escala de las variables permite decidir qué preprocesamiento necesita el modelo. No hay que aplicar escalado indiscriminadamente a todos los algoritmos. 

## **6.7. Visualización: histogramas** 

El siguiente bloque es: 

None import matplotlib.pyplot as plt fig, ax = plt.subplots(1, 2, figsize=(11, 4)) 

Estamos utilizando Matplotlib para construir gráficos. 

plt.subplots(1, 2) crea una figura con dos gráficos colocados horizontalmente. 

Después: 

None df.groupby("is_attack")["serror_rate"].plot( kind="hist", bins=20, alpha=0.6, ax=ax[0], legend=True ) 

Aquí aparecen varios conceptos. 

### **groupby()** 

Agrupa los registros según una característica. 

En este caso: 

None df.groupby("is_attack") 

Crea dos grupos: 

- Grupo 0: tráfico normal. 

- Grupo 1: ataques. 

Después: 

None ["serror_rate"] 

Selecciona la característica que queremos estudiar. 

Y: 

None .plot(kind="hist") 

Solicita un histograma. 

### **¿Qué es un histograma?** 

Es una representación gráfica que permite observar la distribución de una variable numérica. 

Por ejemplo, imaginemos estos valores: 

None 0.1 0.2 0.2 0.3 0.4 0.8 0.9 0.9 0.9 

Un histograma agrupa los valores en intervalos y representa cuántas observaciones hay en cada intervalo. 

Ejemplo simplificado: 

None Frecuencia 0.0 - 0.2 `███` 0.2 - 0.4 `███` 0.4 - 0.6 `█` 0.6 - 0.8 0.8 - 1.0 `████` 

### **¿Qué significa bins=20?** 

Divide el rango de valores en 20 intervalos. 

### **¿Qué significa alpha=0.6?** 

Controla la transparencia del gráfico. 

Como queremos visualizar dos distribuciones simultáneamente, la transparencia facilita observar zonas donde los histogramas se superponen. 

### **¿Qué significa ax=ax[0]?** 

Indica en cuál de los dos gráficos vamos a representar la información. 

El primero es: 

None ax[0] 

El segundo: 

None ax[1] 

Por eso, la siguiente instrucción: 

None df.groupby("is_attack")["same_srv_rate"].plot( kind="hist", bins=20, 

alpha=0.6, ax=ax[1], legend=True ) 

representa la distribución de same_srv_rate en el segundo gráfico. 

Finalmente: 

None plt.tight_layout() plt.show() 

Ajusta los espacios y muestra la figura. 

## **6.8. ¿Qué buscamos con estos histogramas?** 

Queremos identificar si una característica presenta distribuciones diferentes en conexiones normales y conexiones maliciosas. 

Por ejemplo: 

Imagina que observamos: 

|**Tipo de conexión**|**serror_rate**|
|---|---|
|Normal|0.02|
|Normal|0.05|
|Normal|0.01|
|Ataque|0.95|
|Ataque|0.98|
|Ataque|0.92|



Parece que esta característica permite distinguir ambos grupos. 

Esto es lo que se conoce como una característica con poder discriminante. 

Una característica tiene poder discriminante cuando aporta información que ayuda a separar diferentes clases. 

### **¿Por qué es especialmente interesante serror_rate?** 

Porque ciertos ataques, como neptune, están asociados a inundaciones de conexiones TCP SYN. 

La proporción de errores SYN puede proporcionar una señal estadística útil para identificar esos comportamientos. 

Por tanto, es razonable que el algoritmo encuentre esta variable interesante. 

Pero cuidado con una conclusión: 

**Que serror_rate sea útil para reconocer ciertos ataques no significa que sea suficiente para reconocer cualquier ataque.** 

No todos los ataques producen patrones de errores SYN elevados. 

Por ejemplo: 

- Un escaneo de puertos no tiene por qué generar el mismo patrón. 

- Un intento de robo de credenciales puede no presentar una tasa elevada de errores SYN. 

- Una escalada de privilegios puede ocurrir después de que la conexión ya se haya establecido. 

Además, el histograma agrupa todos los ataques bajo una misma etiqueta. 

Como neptune representa una parte muy importante del conjunto de ataques, puede influir considerablemente en la distribución agregada. 

### **Una observación metodológica** 

Los histogramas del cuaderno representan frecuencias absolutas y pueden utilizar intervalos calculados por separado para cada grupo. 

Para comparar las distribuciones con mayor rigor convendría establecer los mismos límites de los intervalos y normalizar las frecuencias. 

Por ejemplo: 

None bins = np.linspace(0, 1, 21) for grupo, nombre in [(0, "Normal"), (1, "Ataque")]: 

valores = df.loc[ df["is_attack"] == grupo, "serror_rate" ] plt.hist( valores, bins=bins, density=True, alpha=0.5, label=nombre ) plt.legend() plt.xlabel("serror_rate") plt.ylabel("Densidad") plt.show() 

Así comparamos ambas distribuciones utilizando los mismos intervalos y una escala normalizada. 

Es importante entender también que un histograma representa una asociación estadística, no demuestra causalidad. 

**Conclusión de la Parte B:** hemos aprendido a examinar los datos antes de entrenar. Ya sabemos cómo se distribuyen los ataques, qué familias aparecen, qué características tienen escalas distintas y qué variables podrían resultar útiles para construir un detector. 

# **7. Parte C: regla manual de un analista frente a un modelo de Machine Learning** 

Esta es la primera parte en la que realmente construimos un detector. 

El objetivo es comparar dos estrategias: 

1. Un analista establece manualmente una regla de detección. 

2. Un algoritmo aprende automáticamente una regla utilizando ejemplos etiquetados. 

La pregunta fundamental es: 

**¿Qué ventajas aporta que un algoritmo aprenda una regla en lugar de que la definamos nosotros?** 

## **7.1. Primera aproximación: una regla manual** 

El código es: 

None from sklearn.metrics import accuracy_score, confusion_matrix pred_regla = (df["serror_rate"] > 0.5).astype(int) 

Vamos a entender qué estamos haciendo. 

Recordemos que serror_rate representa la proporción de conexiones con errores SYN. 

Sabemos que determinadas actividades de denegación de servicio pueden producir una proporción elevada de conexiones con este tipo de errores. 

Por tanto, un analista podría formular una hipótesis: 

«Si una conexión presenta una tasa de errores SYN superior al 50 %, voy a considerarla sospechosa». 

Y lo implementamos: 

None df["serror_rate"] > 0.5 

Esta expresión compara cada registro con el valor 0.5. 

Ejemplo: 

**serror_rate Resultado** 0.05 False 0.10 False 0.49 False 

- 0.50 False 0.70 True 0.95 True 

¿Por qué? 

Porque el operador > significa estrictamente mayor que. 

Después: 

None .astype(int) 

Convierte los resultados: 

- False → 0. 

- True → 1. 

Por tanto: 

None pred_regla 

contiene nuestras predicciones. 

Es importante distinguir dos cosas: 

- df["is_attack"]: lo que realmente sabemos que es cada conexión. 

- pred_regla: lo que nuestro detector considera que es cada conexión. 

Son conceptos diferentes. 

Una es la respuesta correcta conocida y la otra es la predicción del detector. 

### **¿Por qué lo llamamos regla manual?** 

Porque nosotros hemos decidido: 

- Qué característica analizar. 

- Qué valor utilizar como umbral. 

- Qué significa superar ese umbral. 

- Qué acción realizar cuando se cumple la condición. 

El algoritmo no ha aprendido nada. 

Hemos programado una condición explícita. 

### **Metáfora** 

Imagina que eres un analista de un SOC y estableces la siguiente regla en un SIEM: 

None SI errores_SYN > 50 % ENTONCES generar alerta 

Es una regla de detección tradicional. 

Ahora queremos saber cuántas veces acierta. 

Para ello utilizaremos métricas. 

## **7.2. ¿Qué es Accuracy?** 

El siguiente código es: 

None print( "accuracy regla:", accuracy_score(df["is_attack"], pred_regla) ) 

Accuracy significa exactitud. 

Mide la proporción de predicciones correctas respecto al total de predicciones. Su fórmula es: 

𝐴𝑐𝑐𝑢𝑟𝑎𝑐𝑦=<sup>𝑃𝑟𝑒𝑑𝑖𝑐𝑐𝑖𝑜𝑛𝑒𝑠 𝑐𝑜𝑟𝑟𝑒𝑐𝑡𝑎𝑠</sup> 𝑇𝑜𝑡𝑎𝑙 𝑑𝑒 𝑝𝑟𝑒𝑑𝑖𝑐𝑐𝑖𝑜𝑛𝑒𝑠 

En un problema binario podemos expresarla como: 



<!-- Start of picture text -->
𝑇𝑃+𝑇𝑁<br>𝐴𝑐𝑐𝑢𝑟𝑎𝑐𝑦= 𝑇𝑃+𝑇𝑁+𝐹𝑃+𝐹𝑁<br><!-- End of picture text -->

Para entenderla necesitamos introducir cuatro conceptos fundamentales. 

## **7.3. La matriz de confusión (** **_Confusion Matrix_ )** 

Imagina que tenemos 100 conexiones: 

- 90 son normales. 

- 10 son ataques. 

Nuestro detector analiza las 100 conexiones y produce predicciones. 

Pueden ocurrir cuatro situaciones. 

### **1. True Positive (TP): verdadero positivo** 

El sistema identifica un ataque y realmente era un ataque. 

Ejemplo: 

None Realidad: Ataque Predicción: Ataque 

Acierto. 

### **2. True Negative (TN): verdadero negativo** 

El sistema identifica una conexión normal y realmente era normal. 

Ejemplo: 

None Realidad: Normal Predicción: Normal 

Acierto. 

### **3. False Positive (FP): falso positivo** 

El sistema identifica una conexión como maliciosa, pero realmente era legítima. 

Ejemplo: 

None Realidad: Normal Predicción: Ataque 

Es una falsa alarma. 

En un SOC supone trabajo innecesario para los analistas. 

### **4. False Negative (FN): falso negativo** 

El sistema identifica una conexión como normal, pero realmente era maliciosa. 

Ejemplo: 

None Realidad: Ataque Predicción: Normal 

Es un ataque que el detector no ha identificado. 

En ciberseguridad puede ser especialmente peligroso. 

### **Representación** 

|**Realidad / Predicción**|**Predicción: Ataque**|**Predicción: Normal**|
|---|---|---|
|Ataque|TP|FN|
|Normal|FP|TN|



Esta tabla es la matriz de confusión. 

En Scikit-learn: 

None confusion_matrix( df["is_attack"], pred_regla ) 

Por defecto, para nuestras etiquetas 0 y 1, devuelve: 

None [[TN, FP], [FN, TP]] 

**Cuidado:** las filas representan las etiquetas reales y las columnas las predicciones. 

#### Imaginemos este resultado: 

None 

[[60000, 7343], [10000, 48630]] 

Lo interpretaríamos así: 

|**Resultado**<br>TN|**Cantidad**<br>60.000|
|---|---|
|FP|7.343|
|FN|10.000|
|TP|48.630|



El detector: 

- Ha reconocido 48.630 ataques. 

- Ha dejado escapar 10.000 ataques. 

- Ha generado 7.343 falsas alarmas. 

- Ha clasificado correctamente 60.000 conexiones normales. 

Con estos datos podemos calcular Accuracy: 

𝐴𝑐𝑐𝑢𝑟𝑎𝑐𝑦=<sup>60000+48630</sup> 125973 

Este ejemplo es ilustrativo, no el resultado obtenido por el notebook. 

### **¿Por qué no basta con Accuracy?** 

Porque Accuracy mezcla los diferentes tipos de aciertos y errores en una única cifra. 

Imagina que tienes: 

- 999.900 conexiones normales. 

- 100 ataques. 

Un detector que clasifique absolutamente todo como normal consigue: 

\[ Accuracy=99.99\% \] 

Sin embargo: 

#### 𝑇𝑃= 0 

No detecta absolutamente ningún ataque. 

Por eso en ciberseguridad no debemos valorar un detector exclusivamente por su Accuracy. 

Más adelante veremos otras métricas, especialmente Precision y Recall. 

## **7.4. Segunda aproximación: árbol de decisión de profundidad 1** 

Ahora llega el primer algoritmo de Machine Learning del laboratorio. 

None 

from sklearn.tree import DecisionTreeClassifier, export_text 

Importamos: 

- DecisionTreeClassifier: algoritmo de clasificación basado en árboles de decisión. 

- export_text: permite representar el árbol como texto. 

### **¿Qué es un árbol de decisión?** 

Es un modelo que clasifica datos mediante preguntas y condiciones. 

Imagina que quieres determinar si una persona puede acceder a un edificio. 

Podrías construir este árbol: 

None ¿Tiene identificación? `│ ├──` NO `→` Denegar acceso `│ └──` SÍ `│` 

¿Está autorizado? `│ ├──` NO `→` Denegar acceso `│ └──` SÍ `→` Permitir acceso 

Cada pregunta representa una decisión. 

El camino que sigue una persona determina el resultado final. 

En Machine Learning ocurre algo parecido, pero las preguntas y los valores de decisión pueden aprenderse a partir de los datos. 

### **Ejemplo de un árbol para detectar ataques** 

Imagina que el modelo aprende: 

None ¿serror_rate > 0.45? `│ ├──` SÍ `→` Ataque `│ └──` NO `→` Normal 

Esto es un árbol de decisión extremadamente sencillo. 

La diferencia respecto a nuestra regla manual es que el algoritmo ha decidido qué umbral resulta más adecuado según los ejemplos de entrenamiento. 

## **7.5. ¿Qué significa max_depth=1?** 

El siguiente código es: 

None X = df[["serror_rate", "same_srv_rate", "count"]] y = df["is_attack"] stump = DecisionTreeClassifier( max_depth=1, 

random_state=0 ).fit(X, y) 

Vamos a analizarlo. 

### **¿Qué es X?** 

None X = df[[ "serror_rate", "same_srv_rate", "count" ]] 

Seleccionamos tres características. 

¿Por qué? 

Porque queremos que el modelo pueda estudiar si estas variables permiten distinguir conexiones normales y maliciosas. 

Recordemos: 

- serror_rate: proporción de conexiones con errores SYN. 

- same_srv_rate: proporción de conexiones recientes hacia el mismo servicio. 

- count: cantidad de conexiones hacia un mismo host dentro de la ventana temporal correspondiente. 

Estas tres variables pueden proporcionar información sobre el comportamiento de una conexión. 

### **¿Qué es y?** 

None y = df["is_attack"] 

Es la etiqueta que queremos predecir. 

Por tanto: 

None X = características de las conexiones y = clasificación correcta de las conexiones 

Es exactamente la estructura de un problema de aprendizaje supervisado. 

### **¿Qué significa max_depth=1?** 

max_depth controla la profundidad máxima del árbol. 

Con profundidad 1 tenemos un único nivel de decisión. 

Visualmente: 

None [Pregunta] /        \ Sí            No /                \ Ataque             Normal 

El algoritmo solo puede realizar una división. 

Esto tiene una consecuencia importante: 

#### **Un árbol de profundidad 1 no puede combinar simultáneamente tres características en una secuencia de decisiones.** 

Aunque le proporcionemos tres columnas, tiene que elegir una división principal. 

Por ejemplo: 

None ¿serror_rate > 0.45? 

O: 

None ¿same_srv_rate < 0.65? 

O: 

None ¿count > 100? 

El algoritmo buscará la división que mejor separe las clases de acuerdo con su criterio de entrenamiento. 

### **¿Qué significa random_state=0?** 

Algunos algoritmos pueden utilizar decisiones aleatorias durante determinados aspectos de su ejecución. 

random_state fija la semilla del generador aleatorio para favorecer que obtengamos resultados reproducibles. 

No significa que el modelo sea aleatorio en su funcionamiento completo. 

### **¿Qué hace .fit(X, y)?** 

Esta es la instrucción fundamental: 

None .fit(X, y) 

Significa entrenar el modelo. 

Le proporcionamos: 

- Las características. 

- Las etiquetas conocidas. 

El algoritmo busca una división que permita separar los ejemplos de ambas clases. 

### **¿Cómo decide qué división utilizar?** 

El árbol analiza diferentes posibilidades y busca una separación que reduzca la impureza de las clases. 

En Scikit-learn, el criterio predeterminado es Gini. 

La impureza Gini se calcula como: 



<!-- Start of picture text -->
𝑛<br>2<br>𝐺𝑖𝑛𝑖= 1 − ∑𝑝𝑖<br>𝑖=1<br><!-- End of picture text -->

Donde  representa la proporción de cada clase en un nodo. 𝑝𝑖 

En nuestro problema tenemos dos clases: 

- Normal. 

- Ataque. 

Imagina un grupo donde: 

- 50 % son ataques. 

- 50 % son conexiones normales. 

Su impureza Gini es: 



<!-- Start of picture text -->
1 −(0. 52 + 0. 52) = 0. 5<br><!-- End of picture text -->

Ahora imagina otro grupo: 

- 100 % son ataques. 

● 0 % son conexiones normales. 

Su impureza es: 



<!-- Start of picture text -->
1 −(12 + 02) = 0<br><!-- End of picture text -->

Un nodo con impureza cero contiene exclusivamente ejemplos de una clase. 

Por tanto, el árbol intenta encontrar divisiones que generen grupos más homogéneos. 

Simplificando: 

«Voy a probar diferentes características y diferentes umbrales para encontrar una separación que permita distinguir mejor los ataques del tráfico normal». 

### **Metáfora** 

Imagina que tienes una caja con 100 bolas: 

- 50 rojas. 

- 50 azules. 

Quieres separarlas en dos cajas utilizando una característica visible. 

Pruebas diferentes criterios: 

- Tamaño. 

- Peso. 

- Color. 

- Forma. 

Buscas una característica que te permita crear grupos donde predomine claramente uno de los colores. 

El algoritmo de decisión funciona de manera similar, pero mediante cálculos estadísticos. 

## **7.6. ¿Qué hace export_text()?** 

None print( export_text( stump, feature_names=list(X.columns) ) ) 

Permite representar el árbol aprendido en formato de texto. 

Podrías obtener una salida conceptual similar a: 

None |--- serror_rate <= 0.45 |    |--- class: 0 |--- serror_rate > 0.45 |--- class: 1 

Esto sería una división sencilla que utiliza serror_rate. 

El resultado exacto depende del entrenamiento. 

Lo importante es que podemos inspeccionar qué ha aprendido el modelo. 

Esto se relaciona con la explicabilidad ( _explainability_ ). 

Un árbol pequeño suele ser relativamente fácil de interpretar porque podemos observar las condiciones que utiliza para tomar decisiones. 

## **7.7. Evaluar el árbol** 

None print("accuracy stump:", stump.score(X, y)) 

score() calcula la exactitud del modelo para los datos proporcionados. 

En un clasificador de Scikit-learn, la puntuación predeterminada es Accuracy. 

Por tanto: 

None stump.score(X, y) 

evalúa el modelo sobre los mismos datos que acaba de utilizar para entrenarse. 

Esto es importante. 

Estamos midiendo su rendimiento sobre los datos conocidos. 

No estamos comprobando todavía su capacidad para identificar conexiones desconocidas. 

Esta diferencia será fundamental en la Parte D. 

## **7.8. ¿Qué sucede cuando aumentamos la profundidad?** 

El siguiente bloque: 

None for depth in [2, 4, 8]: m = DecisionTreeClassifier( max_depth=depth, random_state=0 ) m.fit(X, y) print( depth, round(m.score(X, y), 4) ) 

Entrena tres modelos diferentes. 

#### **Modelo Profundidad máxima** 

Modelo 1 2 Modelo 2 4 Modelo 3 8 

### **Profundidad 1** 

Una sola pregunta: 

None ¿serror_rate > 0.45? 

### **Profundidad 2** 

Puede realizar preguntas adicionales: 

None ¿serror_rate > 0.45? `│ ├──` SÍ `│ │ │ └──` ¿count > 100? `│ ├──` SÍ `→` Ataque `│ └──` NO `→` Ataque `│ └──` NO `→` Normal 

Es un ejemplo conceptual. 

Ahora el algoritmo puede realizar varias divisiones y utilizar más información. 

### **Profundidad 4** 

Puede desarrollar una estructura considerablemente más compleja. 

None [Pregunta 1] /          \ 

[Pregunta 2]   [Pregunta 3] /   \           /    \ [Pregunta] ...   [Pregunta] ... 

### **Profundidad 8** 

El árbol puede generar muchas más ramas y condiciones. 

Esto puede permitirle identificar patrones más específicos. 

Pero aparece un problema. 

## **7.9. ¿Qué es la explicabilidad?** 

La explicabilidad hace referencia a nuestra capacidad para comprender por qué un modelo ha tomado una decisión. 

Imagina que un sistema genera una alerta. 

Un árbol pequeño puede permitirte explicar: 

«La conexión ha sido clasificada como sospechosa porque presenta una tasa de errores SYN superior al umbral aprendido». 

Es una explicación relativamente sencilla. 

Ahora imagina un árbol de profundidad 20 con cientos de condiciones. 

Para explicar una clasificación quizá tengas que reconstruir una secuencia larga de decisiones. 

El modelo puede ser más complejo y difícil de interpretar. 

En ciberseguridad esto tiene consecuencias: 

- Los analistas necesitan justificar sus investigaciones. 

- Los equipos de seguridad deben comprender las detecciones. 

- Las organizaciones pueden necesitar auditorías. 

- Las falsas alarmas deben poder investigarse. 

- Es importante identificar qué señales influyen en una decisión. 

#### **Más complejidad no significa necesariamente más utilidad.** 

Un modelo tiene que alcanzar un equilibrio entre capacidad predictiva, complejidad y explicabilidad. 

## **7.10. Respuesta a la reflexión de la Parte C** 

**Pregunta: ¿Qué detecta el árbol que tu regla no ve? ¿Qué pasa con la explicabilidad al crecer el árbol?** 

Una respuesta adecuada sería: 

La regla manual utiliza exclusivamente la característica serror_rate y un umbral fijado previamente por el analista (0,5). Por tanto, no tiene en cuenta otras características ni aprende cuál es el mejor punto de separación a partir de los datos. 

El árbol de decisión, en cambio, analiza las tres características proporcionadas (serror_rate, same_srv_rate y count) y aprende automáticamente qué variable y qué umbral permiten separar mejor las conexiones normales de los ataques. Al tener una profundidad de 1, únicamente puede realizar una división, por lo que todavía no combina varias condiciones. 

Cuando aumentamos la profundidad, el árbol puede construir decisiones más complejas y detectar combinaciones de características que un modelo sencillo no identifica. Sin embargo, también aumenta su complejidad y puede comenzar a memorizar particularidades del conjunto de entrenamiento. 

Por tanto, existe un compromiso entre capacidad de clasificación y explicabilidad: los árboles pequeños son fáciles de interpretar, mientras que los árboles profundos pueden ser más difíciles de auditar, mantener y justificar. 

Además, una mayor exactitud sobre los datos de entrenamiento no garantiza un mejor comportamiento con conexiones que el modelo nunca ha visto. 

# **8. Parte D: entrenar con un fichero y probar con otro** 

Esta es una de las partes más importantes del laboratorio. 

Hasta ahora hemos trabajado con modelos que se evaluaban sobre los mismos datos que utilizaban para aprender. 

Eso no nos permite saber realmente si el modelo es capaz de reconocer ataques nuevos. 

En esta parte vamos a introducir dos conceptos fundamentales: 

1. Generalización. 

2. Sobreajuste ( _overfitting_ ). 

También veremos cómo se diseña correctamente un experimento de Machine Learning. 

## **8.1. Cargar los dos conjuntos** 

None import pandas as pd tr = load_nsl_kdd("train") te = load_nsl_kdd("test") 

Creamos dos DataFrames: 

- tr: contiene los datos de entrenamiento. 

- te: contiene los datos de prueba. 

¿Por qué separarlos? 

Porque queremos simular una situación real. 

Imagina que hemos desarrollado un detector utilizando registros de red recopilados durante seis meses. 

Posteriormente queremos desplegarlo y analizar conexiones nuevas. 

No tendría sentido comprobar su eficacia únicamente utilizando las conexiones con las que lo hemos entrenado. 

Necesitamos ejemplos diferentes. 

La separación nos permite evaluar si ha aprendido patrones que se pueden aplicar a registros desconocidos. 

## **8.2. Selección de características** 

None feats = [ "duration", "src_bytes", "dst_bytes", 

"count", "srv_count", "serror_rate", "rerror_rate", "same_srv_rate", "diff_srv_rate", "dst_host_count", "dst_host_srv_count", "dst_host_same_srv_rate", "logged_in" ] 

Seleccionamos 13 características. 

¿Por qué no utilizamos las 41? 

Porque estamos trabajando con un subconjunto de características para simplificar el experimento. 

Cada una aporta información diferente. 

Veamos algunas relaciones: 

**Característica Qué información aporta** duration Duración de la conexión. src_bytes Cantidad de datos enviados desde el origen. dst_bytes Cantidad de datos enviados desde el destino. count Actividad reciente hacia el host. srv_count Actividad reciente hacia un servicio. serror_rate Proporción de errores SYN. rerror_rate Proporción de conexiones con determinados errores de rechazo. same_srv_rate Concentración de conexiones hacia el mismo servicio. diff_srv_rate Diversidad de servicios solicitados. 

dst_host_count Número de conexiones recientes hacia un destino. dst_host_srv_co Actividad hacia un servicio del destino. unt dst_host_same_s Proporción de conexiones al mismo servicio en el host. rv_rate logged_in Indicador de inicio de sesión. 

### **¿Por qué no utilizamos todas las características?** 

Existen diversas razones para seleccionar un subconjunto: 

- Reducir complejidad. 

- Evitar características redundantes. 

- Facilitar la interpretación. 

- Reducir el tiempo de entrenamiento. 

- Evaluar qué información resulta útil. 

- Experimentar con diferentes combinaciones de variables. 

Además, este conjunto contiene características categóricas, como protocol_type y service. 

Los algoritmos de árboles de Scikit-learn no aceptan directamente esas columnas como texto en esta configuración. 

Para utilizarlas tendríamos que transformarlas mediante técnicas de codificación, como One-Hot Encoding. 

No obstante, las 13 seleccionadas son numéricas y pueden utilizarse directamente. 

## **8.3. Entrenamiento de modelos con diferentes profundidades** 

El siguiente bloque es: 

None rows = [] for depth in [1, 2, 3, 5, 8, 12, 20, None]: m = DecisionTreeClassifier( 

max_depth=depth, random_state=0 ) m.fit( tr[feats], tr["is_attack"] ) rows.append({ "max_depth": str(depth), "acc_train": m.score( tr[feats], tr["is_attack"] ), "acc_test": m.score( te[feats], te["is_attack"] ) }) 

Vamos paso a paso. 

### **¿Qué es rows?** 

None rows = [] 

Creamos una lista vacía. 

La utilizaremos para guardar los resultados de cada experimento. 

### **¿Qué hace el bucle?** 

None for depth in [1, 2, 3, 5, 8, 12, 20, None]: 

Entrena modelos con diferentes profundidades. 

Cada iteración crea un árbol nuevo. 

Por ejemplo: 

Primera iteración: 

None depth = 1 

Segunda: 

None depth = 2 

Y así sucesivamente. 

### **¿Qué significa None?** 

Esta es una particularidad importante. 

Cuando utilizamos: 

None max_depth=None 

no establecemos un límite explícito de profundidad. 

El árbol puede seguir creciendo mientras existan condiciones que permitan realizar divisiones conforme al resto de sus parámetros. 

Esto puede generar árboles muy complejos. 

### **¿Qué hace fit() ahora?** 

None m.fit( tr[feats], tr["is_attack"] ) 

A diferencia de la Parte C, ahora entrenamos exclusivamente con el conjunto de entrenamiento. 

Es decir: 

𝑋𝑡𝑟𝑎𝑖𝑛 

y: 

𝑦𝑡𝑟𝑎𝑖𝑛 

El test no participa en el aprendizaje. 

Esto es esencial. 

### **¿Qué hace acc_train?** 

None m.score( tr[feats], tr["is_attack"] ) 

Evalúa el modelo sobre los datos que ha utilizado para entrenarse. 

Mide cómo de bien clasifica los ejemplos conocidos. 

### **¿Qué hace acc_test?** 

None m.score( te[feats], te["is_attack"] ) 

Evalúa el mismo modelo sobre los datos de prueba. 

El modelo nunca ha utilizado estas etiquetas para entrenarse. 

Por tanto, esta medida resulta mucho más interesante para estudiar su capacidad de generalización. 

### **¿Qué almacenamos en rows?** 

Por cada profundidad guardamos: 

- Profundidad del árbol. 

- Accuracy sobre entrenamiento. 

- Accuracy sobre prueba. 

Por ejemplo, podríamos obtener una tabla conceptual como esta: 

|**Profundidad**|**Accuracy train**|**Accuracy test**|
|---|---|---|
|1|0,75|0,73|
|2|0,80|0,77|
|3|0,84|0,79|
|5|0,90|0,80|
|8|0,96|0,79|
|12|0,99|0,78|
|20|1,00|0,77|
|Sin límite|1,00|0,76|



Estos números son ilustrativos, no los resultados exactos del fichero. 

Lo importante es observar la tendencia. 

## **8.4. ¿Qué es el sobreajuste (** **_overfitting_ )?** 

Imagina que tienes que preparar un examen. 

En lugar de estudiar los conceptos, memorizas literalmente las respuestas de 100 preguntas que te han proporcionado. 

El día del examen: 

- Si las preguntas son exactamente las mismas, posiblemente obtendrás una nota extraordinaria. 

- Si cambian ligeramente las preguntas, tendrás dificultades. 

- Si te preguntan algo que no has visto, probablemente no sabrás responder. 

Has aprendido las respuestas particulares, pero no has interiorizado correctamente los conceptos. 

Esto es una buena metáfora del sobreajuste. 

### **Aplicado a Machine Learning** 

Un modelo presenta sobreajuste cuando aprende demasiado las particularidades de los ejemplos de entrenamiento y no consigue generalizar adecuadamente a ejemplos nuevos. 

En nuestro caso: 

Un árbol de profundidad elevada puede terminar construyendo muchas condiciones específicas para clasificar correctamente los registros de KDDTrain+. 

Puede llegar a clasificar prácticamente todos los ejemplos de entrenamiento. 

Pero cuando recibe conexiones diferentes, su rendimiento empeora. 

### **¿Por qué ocurre?** 

Porque cuanto más complejo es el árbol, mayor es su capacidad para ajustarse a los datos de entrenamiento. 

Un árbol pequeño solo puede aprender patrones generales y relativamente sencillos. 

Un árbol grande puede aprender: 

- Condiciones muy específicas. 

- Combinaciones particulares de características. 

- Excepciones. 

- Particularidades del conjunto de entrenamiento. 

- Incluso patrones asociados a ruido. 

En lugar de aprender únicamente características generales, puede terminar aprendiendo peculiaridades que no se reproducirán en datos nuevos. 

## **8.5. ¿Qué significa generalizar?** 

Generalizar significa que el modelo mantiene una capacidad razonable de clasificación cuando recibe ejemplos que no ha utilizado durante el entrenamiento. 

Ejemplo: 

Entrenamos el detector con: 

None Conexión 1 `→` Normal Conexión 2 `→` Ataque 

Conexión 3 `→` Normal 

Posteriormente recibe: 

None Conexión 4 `→` Nunca vista 

Si identifica correctamente su naturaleza, está aplicando los patrones aprendidos a un ejemplo desconocido. 

Esto es lo que queremos conseguir. 

No queremos un modelo que memorice nuestros registros. 

Queremos un modelo que aprenda comportamientos que también aparezcan en registros futuros. 

### **Metáfora** 

Un buen médico no memoriza todas las historias clínicas de sus pacientes. 

Aprende a identificar síntomas, relaciones y enfermedades para diagnosticar pacientes nuevos. 

De forma similar, un modelo debe aprender características generales que permitan reconocer ataques nuevos, no memorizar únicamente los ejemplos de entrenamiento. 

## **8.6. ¿Por qué el test tiene peor rendimiento?** 

El cuaderno indica que: 

- La exactitud de entrenamiento aumenta hacia 1,0. 

- La exactitud de prueba se estabiliza aproximadamente entre 0,75 y 0,80. 

La diferencia entre ambas medidas es una señal de que el modelo está perdiendo capacidad de generalización. 

Pero hay un aspecto de NSL-KDD que debemos entender. 

El conjunto de prueba incluye tipos de ataque que no aparecen en el conjunto de entrenamiento. 

Esto introduce un reto adicional. 

Imagina que entrenas un detector con: 

- Ataques de fuerza bruta. 

- Escaneos de puertos. 

- SYN floods. 

Posteriormente lo evalúas también con comportamientos maliciosos diferentes. 

El modelo tendrá que aplicar lo que ha aprendido a patrones que no ha encontrado exactamente durante el entrenamiento. 

Eso es especialmente difícil si el comportamiento del ataque nuevo no comparte características relevantes con los ataques conocidos. 

### **Sobreajuste y cambio de distribución no son exactamente lo mismo** 

Esta distinción es importante. 

#### **Sobreajuste:** 

El modelo aprende demasiado las particularidades del entrenamiento y obtiene peores resultados sobre datos nuevos. 

#### **Cambio de distribución (** **_distribution shift_ ):** 

Los datos nuevos presentan características o distribuciones diferentes a las del conjunto de entrenamiento. 

En NSL-KDD podemos encontrarnos con ambas situaciones: 

- Árboles excesivamente complejos que se ajustan demasiado al entrenamiento. 

- Ataques nuevos en el conjunto de prueba, que introducen patrones diferentes. 

Que el test contenga ataques nuevos no es, por sí mismo, la definición de overfitting. 

Es un desafío de generalización y de cambio de distribución que puede contribuir a la caída del rendimiento. 

## **8.7. ¿Cómo se evalúa correctamente un modelo?** 

Aquí introducimos tres conjuntos diferentes: 

#### **Conjunto** 

#### **Función** 

Train Entrenar el modelo. Validation Elegir parámetros y ajustar el modelo. Test Evaluar el resultado final con datos no utilizados para seleccionar el modelo. 

Vamos a entender por qué necesitamos tres. 

### **Train** 

El modelo aprende utilizando estos datos. 

Por ejemplo: 

None 100.000 conexiones 

### **Validation** 

Queremos decidir cuál de los modelos funciona mejor. 

Por ejemplo: 

- Árbol de profundidad 3. 

- Árbol de profundidad 5. 

- Árbol de profundidad 8. 

- Árbol de profundidad 12. 

Evaluamos sus resultados sobre un conjunto independiente del entrenamiento. 

Seleccionamos los parámetros según los resultados de validación. 

### **Test** 

Una vez elegido el modelo, lo evaluamos sobre el conjunto de prueba final. 

Este conjunto debe permanecer separado durante el proceso de selección. 

¿Por qué? 

Porque si utilizamos repetidamente el test para escoger parámetros, terminamos adaptando nuestras decisiones a él. 

Aunque no entrenemos directamente el algoritmo con sus etiquetas, sí estaremos utilizando su información para tomar decisiones sobre el modelo. 

Eso contamina la evaluación. 

### **Una observación crítica sobre el notebook** 

El ejercicio calcula acc_test para todas las profundidades. 

Está bien como demostración para observar las diferencias entre entrenamiento y prueba. 

Sin embargo, no debes utilizar esos resultados para elegir directamente la profundidad definitiva. 

Para eso está el conjunto de validación, como advierte el propio cuaderno. 

## **8.8. Respuesta a la interpretación de la Parte D** 

La pregunta solicita un mínimo de cinco líneas. 

Una respuesta completa sería: 

Al aumentar la profundidad del árbol, su capacidad para aprender patrones y condiciones específicas del conjunto de entrenamiento también aumenta. Por este motivo, la exactitud sobre train tiende a aproximarse al 100 %, ya que el modelo puede llegar a memorizar muchas particularidades de los registros conocidos. 

Sin embargo, la exactitud sobre test no aumenta necesariamente. El conjunto de prueba contiene conexiones diferentes y también tipos de ataque que no aparecen en el entrenamiento, por lo que el modelo debe reconocer patrones que no ha aprendido de forma directa. 

La diferencia entre ambas métricas indica que el modelo puede estar sobreajustándose: consigue clasificar muy bien los ejemplos conocidos, pero no mantiene el mismo rendimiento con ejemplos nuevos. Además, la presencia de ataques desconocidos introduce un problema de generalización y de cambio de distribución. 

Por tanto, no debemos seleccionar automáticamente el árbol más profundo ni utilizar el conjunto de test para ajustar sus parámetros. Debemos reservar una parte de los datos de entrenamiento para validación, comparar modelos y seleccionar una complejidad que mantenga un equilibrio entre rendimiento y capacidad de generalización. 

El objetivo final no es conseguir un 100 % de exactitud sobre los datos utilizados para entrenar, sino construir un detector que funcione correctamente sobre tráfico real que todavía no ha observado. 

# **9. Parte E: la trampa de la tasa base (** **_Base Rate Fallacy_ )** 

Esta es probablemente la parte más importante desde el punto de vista de trabajar en un SOC. 

Hasta ahora hemos hablado de qué porcentaje de predicciones son correctas. 

Ahora vamos a introducir un problema muy habitual en la detección de amenazas: 

**Un detector puede tener un rendimiento extraordinario y, sin embargo, generar tantas falsas alarmas que resulte prácticamente inútil.** 

Para comprenderlo necesitamos conocer cuatro conceptos: 

1. Tasa base. 

2. TPR. 

3. FPR. 

4. Precision. 

## **9.1. El código del laboratorio** 

None 

def alertas(n_eventos, tasa_base, tpr, fpr): ataques = n_eventos * tasa_base normales = n_eventos - ataques tp = ataques * tpr fp = normales * fpr return { "tp": tp, "fp": fp, 

"precision": tp / (tp + fp), "alertas": tp + fp } 

Estamos definiendo una función que simula el comportamiento de un detector. 

Recibe cuatro parámetros: 

#### **Parámetro Significado** 

n_evento Número total de eventos analizados. s 

tasa_bas Proporción real de ataques. e 

tpr Proporción de ataques que detecta el modelo. 

fpr Proporción de eventos legítimos que clasifica incorrectamente como ataques. 

Vamos a comprenderlos. 

## **9.2. TPR: True Positive Rate** 

También se conoce como: 

- Sensibilidad ( _Sensitivity_ ). 

- Recall. 

Mide qué proporción de los ataques existentes consigue identificar el detector. 

Su fórmula es: 

𝑇𝑃 𝑇𝑃𝑅= 𝑇𝑃+𝐹𝑁 

Donde: 

- TP: ataques correctamente detectados. 

- FN: ataques que el detector no ha identificado. 

Ejemplo: 

Existen 100 ataques. 

El detector reconoce 99. 

Entonces: 



<!-- Start of picture text -->
99<br>𝑇𝑃𝑅= = 0. 99<br>100<br><!-- End of picture text -->

Es decir: 

\[ TPR=99\% \] 

Un TPR elevado significa que el detector consigue identificar una proporción elevada de los ataques. 

Un TPR bajo significa que se le escapan muchos. 

### **Metáfora** 

Imagina un detector de humo. 

Se producen 100 incendios. 

El sistema avisa correctamente de 99. 

Su capacidad de detección es del 99 %. 

## **9.3. FPR: False Positive Rate** 

También se conoce como tasa de falsos positivos. 

Mide qué proporción de los eventos legítimos se clasifican incorrectamente como ataques. 

Su fórmula es: 



<!-- Start of picture text -->
𝐹𝑃<br>𝐹𝑃𝑅=<br>𝐹𝑃+𝑇𝑁<br><!-- End of picture text -->

Donde: 

- FP: conexiones legítimas clasificadas como maliciosas. 

- ● TN: conexiones legítimas correctamente identificadas. 

Ejemplo: 

Existen 10.000 conexiones legítimas. 

El detector genera falsas alarmas para 100. 

Entonces: 



<!-- Start of picture text -->
100<br>𝐹𝑃𝑅= = 0. 01<br>10000<br><!-- End of picture text -->

Es decir: 

\[ FPR=1\% \] 

Esto significa que una de cada cien conexiones legítimas genera una falsa alarma. 

Puede parecer poco, pero veremos que puede representar miles de alertas. 

Es importante diferenciar: 

- TPR: se calcula sobre ataques reales. 

- FPR: se calcula sobre eventos legítimos. 

Un detector puede tener un TPR altísimo y un FPR aparentemente pequeño, pero producir una cantidad enorme de falsas alarmas. 

## **9.4. Precision: ¿cuántas alertas son realmente ataques?** 

Esta métrica es fundamental para entender el impacto de un detector en un SOC. 

Su fórmula es: 



<!-- Start of picture text -->
𝑇𝑃<br>𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛=<br>𝑇𝑃+𝐹𝑃<br><!-- End of picture text -->

Es decir: 

#### **De todas las alertas que genera el detector, ¿qué proporción corresponde realmente a ataques?** 

Imagina que tu detector genera 100 alertas: 

- 90 corresponden a ataques reales. 

- 10 son falsas alarmas. 

Entonces: 

\[ Precision=\frac{90}{100}=90\% \] 

Un SOC preferirá normalmente gestionar un conjunto de alertas que contenga una proporción elevada de incidentes reales. 

Pero hay una diferencia fundamental entre Precision y Recall: 

**Métrica Pregunta que responde** Precision De las alertas generadas, ¿cuántas son verdaderos ataques? Recall / De todos los ataques existentes, ¿cuántos hemos detectado? TPR FPR De todos los eventos legítimos, ¿cuántos hemos marcado erróneamente? Accuracy De todos los eventos, ¿cuántos hemos clasificado correctamente? 

No son métricas intercambiables. 

## **9.5. Ejecutamos la simulación** 

None print( alertas( 1_000_000, 0.0001, 0.99, 0.01 ) ) 

Vamos a interpretar los parámetros: 

None n_eventos = 1_000_000 

Analizamos un millón de eventos. 

Podrían representar conexiones, registros de autenticación u otras unidades de análisis. 

None tasa_base = 0.0001 

La proporción de ataques es del 0,01 %. 

¿Por qué? 

\[ 0.0001 \times 100=0.01\% \] 

None tpr = 0.99 

El detector identifica el 99 % de los ataques. 

None fpr = 0.01 

El detector genera falsos positivos en el 1 % de los eventos legítimos. 

Ahora vamos a calcular qué sucede. 

### **Paso 1: cuántos ataques existen** 

None 

ataques = n_eventos * tasa_base 

Sustituimos: 

1. 000. 000 × 0. 0001 = 100 

Existen: 

**100 ataques reales.** 

### **Paso 2: cuántos eventos son normales** 

None normales = n_eventos - ataques 



<!-- Start of picture text -->
1. 000. 000 −100 = 999. 900<br><!-- End of picture text -->

Tenemos: 

#### **999.900 eventos legítimos.** 

Fíjate en la diferencia. 

Tenemos 100 ataques frente a casi un millón de eventos legítimos. 

### **Paso 3: cuántos ataques detectamos** 

None tp = ataques * tpr 

100 × 0. 99 = 99 

El detector identifica: 

**99 ataques reales.** 

Se le escapa uno. 

### **Paso 4: cuántas falsas alarmas generamos** 

None fp = normales * fpr 

999. 900 × 0. 01 = 9. 999 

Aquí está el problema. 

Hemos conseguido detectar 99 ataques, pero hemos generado: 

#### **9.999 falsas alarmas.** 

### **Paso 5: calcular Precision** 

𝑇𝑃 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛= 𝑇𝑃+𝐹𝑃 

Sustituimos: 

99 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛= 99+9999 99 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛= 10098 

Resultado: 

𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛≈0. 0098 

En porcentaje: 

\[ \boxed{Precision\approx0.98\%} \] 

Es decir: 

De todas las alertas generadas, menos del 1 % corresponde a ataques reales. 

### **¿Qué significa esto para un SOC?** 

Imagina que tienes tres analistas trabajando en un turno. 

El detector genera 10.098 alertas. 

De ellas: 

- 99 corresponden a ataques reales. 

- 9.999 son falsas alarmas. 

Los analistas tendrán que dedicar una enorme cantidad de tiempo a investigar eventos que no representan amenazas. 

Incluso aunque el modelo detecte el 99 % de los ataques, su funcionamiento puede ser operacionalmente desastroso. 

Esta es la trampa de la tasa base. 

**Cuando los ataques son muy infrecuentes, incluso una pequeña tasa de falsos positivos puede generar muchas más alertas falsas que verdaderas.** 

## **9.6. ¿Qué ocurre si mejoramos el FPR?** 

El cuaderno ejecuta: 

None for fpr in [0.1, 0.01, 0.001, 0.0001]: print( fpr, alertas( 1_000_000, 0.0001, 

0.99, fpr )["precision"] ) 

Vamos a mantener constantes: 

- Un millón de eventos. 

- 100 ataques reales. 

- TPR del 99 %. 

Únicamente modificaremos el FPR. 

Los resultados son: 

#### **FPR Precision aproximada** 

- 10 % 0,099 % 

- 1 % 0,980 % 

- 0,1 % 9,009 % 

- 0,01 49,751 % % 

Observa lo que sucede. 

Reducir el FPR del 1 % al 0,1 % supone mejorar Precision desde aproximadamente el 0,98 % hasta el 9 %. 

Es una mejora enorme. 

Pero todavía significa que aproximadamente 9 de cada 10 alertas son falsas. 

Cuando reducimos el FPR al 0,01 %, conseguimos que prácticamente la mitad de las alertas sean reales. 

Esto demuestra que, en escenarios de muy baja prevalencia, necesitamos tasas de falsos positivos extraordinariamente pequeñas. 

## **9.7. Ejercicio: ¿qué FPR necesitamos para alcanzar un 50 % de Precision?** 

La pregunta es: 

**¿Cuánto debe valer la FPR para que la Precision alcance el 50 % con esa tasa base?** 

Tenemos: 

- 1.000.000 eventos. 

- 100 ataques. 

- 99 % TPR. 

- 999.900 eventos normales. 

- 99 ataques detectados. 

Queremos que: 

𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛= 0. 5 

Utilizamos la fórmula: 

𝑇𝑃 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛= 𝑇𝑃+𝐹𝑃 

Sustituimos: 



<!-- Start of picture text -->
99<br>0. 5 =<br>99+𝐹𝑃<br><!-- End of picture text -->

Despejamos: 



<!-- Start of picture text -->
99 + 𝐹𝑃= 198<br><!-- End of picture text -->

𝐹𝑃= 99 

Esto significa que necesitamos exactamente 99 falsos positivos. 

Ya sabemos que existen 999.900 eventos legítimos. 

Por tanto: 

99 𝐹𝑃𝑅= 999900 

Resultado: 

𝐹𝑃𝑅= 0. 0000990099 

En porcentaje: 

\[ \boxed{FPR\approx0.009901\%} \] 

Es decir, aproximadamente: 

#### **Una falsa alarma por cada 10.100 eventos legítimos.** 

Con esta tasa base y este TPR, el detector necesita una especificidad extraordinariamente elevada para conseguir una precisión del 50 %. 

La especificidad ( _specificity_ ) es: 

𝑆𝑝𝑒𝑐𝑖𝑓𝑖𝑐𝑖𝑡𝑦= 1 −𝐹𝑃𝑅 

Por tanto: 

\[ Specificity\approx99.9901\% \] 

### **Respuesta para entregar** 

Para conseguir una Precision del 50 %, necesitamos que el número de falsos positivos sea igual al número de verdaderos positivos. Como existen 100 ataques y el detector presenta un TPR del 99 %, detectará 99 ataques correctamente. Por tanto, solo podemos permitir 99 falsos positivos. 

Hay 999.900 eventos legítimos, por lo que la FPR necesaria es: 

FPR = 99 / 999.900 = 0,00009901. 

Expresada como porcentaje, la FPR debe ser aproximadamente del 0,0099 %, equivalente a una especificidad del 99,9901 %. 

## **9.8. Tres líneas: implicaciones para un SOC y elección entre reglas y ML** 

Esta es una pregunta conceptual especialmente importante. 

El modelo puede ser matemáticamente bueno y operacionalmente malo. 

#### Por ejemplo: 

Un algoritmo puede detectar el 99 % de los ataques, pero si produce 10.000 falsas alarmas por cada 100 ataques, el SOC tendrá dificultades para gestionar sus alertas. 

Por tanto, necesitamos diseñar los detectores teniendo en cuenta: 

- La tasa base de ataques. 

- La capacidad de los analistas. 

- El coste de los falsos positivos. 

- El coste de los falsos negativos. 

- La criticidad de los activos. 

- La posibilidad de combinar distintas señales. 

Las reglas manuales pueden ser útiles para detectar comportamientos bien definidos y proporcionar explicaciones sencillas. 

Machine Learning puede combinar múltiples características y reconocer patrones que no hemos definido manualmente. 

No obstante, ML no garantiza mejores resultados y necesita datos representativos, validación y monitorización. 

### **Respuesta para entregar** 

Un SOC debe valorar la calidad operativa de las alertas y no únicamente la exactitud del modelo, ya que una FPR aparentemente pequeña puede generar miles de falsas alarmas cuando la tasa base de ataques es baja. 

Las reglas son especialmente útiles para detectar comportamientos concretos, conocidos y fácilmente explicables, mientras que ML permite combinar diferentes señales y descubrir relaciones más complejas. 

La elección debe basarse en el coste de los falsos positivos y negativos, la tasa base, la capacidad de investigación del SOC y el rendimiento medido sobre datos representativos; en muchos escenarios, una solución híbrida será más adecuada. 

# **10. Parte F: diseño de un caso de uso de IA en ciberseguridad** 

Esta parte cambia el enfoque. 

Hasta ahora hemos trabajado sobre un problema ya definido: detectar ataques de red utilizando NSL-KDD. 

Ahora tenemos que plantear nosotros un problema de ciberseguridad y justificar cómo podríamos aplicar Machine Learning. 

Es una parte muy importante porque, en un entorno profesional, normalmente no recibes un dataset y te dicen: 

«Entrena un modelo». 

Primero tienes que identificar un problema real. 

Después necesitas determinar si Machine Learning es una buena solución. 

## **10.1. ¿Qué es un caso de uso?** 

Un caso de uso ( _use case_ ) describe una necesidad o problema concreto y cómo pensamos resolverlo. 

Por ejemplo: 

**Problema:** detectar correos de phishing antes de que lleguen a los usuarios. 

**Solución propuesta:** construir un clasificador que analice las características de los correos y estime la probabilidad de que sean maliciosos. 

Pero necesitamos concretar muchas cosas. 

El ejercicio propone siete campos. 

Vamos a entender cada uno. 

## **10.2. Ámbito elegido** 

Primero tenemos que decidir qué problema queremos abordar. 

Algunos ámbitos posibles: 

#### **Ámbito Problema que podríamos resolver** 

Network Security Detectar escaneos, ataques DoS y tráfico anómalo. Endpoint Security Identificar comportamientos de malware. Email Security Detectar phishing y correos maliciosos. 

Identity Security Detectar cuentas comprometidas. Cloud Security Identificar comportamientos anómalos en servicios cloud. Web Security Detectar ataques contra aplicaciones web. UEBA Identificar comportamientos anómalos de usuarios y entidades. Threat Intelligence Clasificar indicadores y relacionarlos con amenazas. 

UEBA significa _User and Entity Behavior Analytics_ . 

Se centra en analizar el comportamiento habitual de usuarios y entidades para identificar desviaciones sospechosas. 

Por ejemplo: 

Un usuario normalmente accede desde Madrid entre las 08:00 y las 18:00. 

De repente: 

- Se autentica desde otro país. 

- Accede a las 03:00. 

- Descarga una cantidad extraordinaria de información. 

- Intenta acceder a recursos que nunca había utilizado. 

Un sistema UEBA podría detectar esa combinación de comportamientos. 

## **10.3. Datos: ¿qué fuente utilizaríamos?** 

Esta pregunta es fundamental. 

Un modelo aprende de los datos que recibe. 

Por tanto, antes de desarrollar el modelo tenemos que determinar de dónde obtendremos esos datos. 

Si queremos detectar phishing, podemos utilizar: 

- Cabeceras de correo. 

- Dirección del remitente. 

- Dominio del remitente. 

- Dominios incluidos en los enlaces. 

- Reputación de las URL. 

- Características de los adjuntos. 

- Resultados de análisis antivirus. 

- Información SPF, DKIM y DMARC. 

Si queremos detectar ataques de red: 

- NetFlow. 

- IPFIX. 

- Zeek. 

- Suricata. 

- Firewall. 

- Registros de conexiones. 

- Capturas PCAP procesadas. 

Si queremos detectar actividad anómala en Windows: 

- Windows Security Event Log. 

- Sysmon. 

- EDR. 

- PowerShell logging. 

- Eventos de autenticación. 

- Creación de procesos. 

- Cambios en el registro. 

### **Concepto importante: calidad de los datos** 

No basta con conseguir muchos datos. 

Necesitamos que sean relevantes para el problema. 

Por ejemplo, un detector de phishing que únicamente analiza si el asunto del correo contiene palabras como: 

None Urgent Password Account Verify 

puede generar falsos positivos y ser fácilmente engañado. 

Es mucho más interesante combinar diferentes fuentes y características. 

## **10.4. Etiqueta: ¿qué consideramos positivo y de dónde sale?** 

Esta pregunta está relacionada con el aprendizaje supervisado. 

Recordemos que necesitamos ejemplos etiquetados. 

Si queremos detectar phishing: 

- Positivo: correo confirmado como malicioso. 

- Negativo: correo confirmado como legítimo. 

Pero ¿quién determina esa clasificación? 

Podemos utilizar: 

- Investigaciones realizadas por analistas. 

- Incidentes confirmados. 

- Resultados de sandbox. 

- Fuentes de inteligencia de amenazas verificadas. 

- Ejercicios controlados de phishing. 

- Confirmaciones de seguridad por parte de los usuarios y equipos responsables. 

Hay un problema importante. 

Una alerta de un antivirus no siempre representa una verdad absoluta. 

Un sistema puede equivocarse. 

Si utilizamos las alertas de otro detector como etiquetas sin validarlas, podríamos estar entrenando nuestro modelo para reproducir sus propios errores. 

Esto se relaciona con la calidad de las etiquetas ( _label quality_ ). 

Un modelo supervisado necesita una referencia razonablemente fiable de qué es correcto y qué no. 

## **10.5. Error caro: falso negativo o falso positivo** 

Tenemos que decidir qué error resulta más perjudicial. 

Recordemos: 

**Falso positivo:** 

Considerar malicioso un comportamiento legítimo. 

#### **Falso negativo:** 

No identificar una actividad maliciosa. 

El coste depende del caso de uso. 

Ejemplos: 

|**Caso de uso**|**Error**<br>**especialmente**<br>**preocupante**|**Motivo**|
|---|---|---|
|Detección de<br>ransomware|Falso negativo|Puede permitir el cifrado de<br>sistemas.|
|Detección de fraude<br>financiero|Depende del importe<br>y contexto|Puede permitir pérdidas<br>económicas o bloquear<br>operaciones legítimas.|
|Detección de phishing|Normalmente falso<br>negativo|Puede facilitar el compromiso<br>de usuarios.|
|Detección de fuerza<br>bruta|Depende del servicio|Puede permitir compromisos o<br>bloquear usuarios legítimos.|
|Detección de anomalías<br>en infraestructura crítica|Falso negativo|Puede dejar pasar una<br>actividad con consecuencias<br>importantes.|



Sin embargo, no debemos asumir que los falsos positivos son irrelevantes. 

Un detector que genera miles de falsas alarmas puede provocar: 

- Fatiga de alertas. 

- Pérdida de tiempo. 

- Priorización incorrecta. 

- Agotamiento de analistas. 

- Que una alerta real pase inadvertida entre cientos de alertas irrelevantes. 

Por tanto, hay que considerar ambos errores. 

## **10.6. Dataset público para empezar** 

Un dataset público permite realizar pruebas sin necesitar acceso a datos privados de una organización. 

Algunos ejemplos de datasets de seguridad son: 

|**Dataset**|**Ámbito**|
|---|---|
|NSL-KDD|Detección de intrusiones de red.|
|CIC-IDS2017|Tráfico de red y diferentes ataques.|
|UNSW-NB15|Detección de intrusiones de red.|
|CSE-CIC-IDS201<br>8|Tráfico de red y ataques.|



Hay que tener presente que disponer de un dataset público no significa que represente el tráfico de nuestra organización. 

Por ejemplo, NSL-KDD es útil para aprender y comparar algoritmos, pero sus patrones reflejan tráfico y ataques históricos. No sería adecuado desplegar directamente un detector entrenado exclusivamente con este dataset y asumir que reconocerá las amenazas actuales. 

Los datasets públicos son puntos de partida, no sustitutos de la validación con datos reales. 

## **10.7. Evasión: ¿cómo podría engañar un atacante al modelo?** 

Esta pregunta introduce un concepto especialmente importante en ciberseguridad: 

**Los modelos de seguridad tienen que enfrentarse a adversarios que pueden adaptar su comportamiento para evitar ser detectados.** 

Imagina que nuestro detector considera sospechoso: 

None 

Más de 100 conexiones por segundo. 

Un atacante podría intentar: 

- Distribuir las conexiones a lo largo del tiempo. 

- Utilizar múltiples direcciones de origen. 

- Adaptar el comportamiento para parecerse al tráfico legítimo. 

- ● Variar los servicios y puertos utilizados. 

Si nuestro detector aprende que los correos con la palabra urgente suelen ser phishing, el atacante puede dejar de utilizarla. 

El sistema no está analizando una realidad estática. 

Está analizando un entorno donde existen personas que intentan manipular su comportamiento. 

Esto se relaciona con el concepto de _adversarial machine learning_ . 

En ciberseguridad es especialmente importante porque los atacantes pueden estudiar las características que utiliza un detector e intentar modificar las actividades maliciosas para evitar sus condiciones. 

## **10.8. Técnicas MITRE ATT&CK que cubriría** 

MITRE ATT&CK es un framework que organiza las tácticas, técnicas y procedimientos utilizados por adversarios. 

No es una lista de vulnerabilidades. 

Tampoco es un catálogo de firmas de detección. 

Es una base de conocimiento que permite describir comportamientos observados durante operaciones ofensivas. 

Por ejemplo: 

|**Técnica**|**ID**|**Descripción**|
|---|---|---|
|Network Service|T104|Descubrimiento de servicios de red.|
|Discovery|6||
|Brute Force|T111<br>0|Intentos sistemáticos de obtener<br>credenciales.|
|Network Denial of|T149|Denegación de servicio mediante ataques de|
|Service|8|red.|



Las referencias oficiales permiten consultar sus descripciones y sub técnicas. <u>attack.mitre.org</u> 

Una consideración importante: 

No debemos afirmar que un modelo cubre completamente una técnica MITRE únicamente porque detecta una de sus manifestaciones. 

Por ejemplo, identificar conexiones asociadas a un escaneo de puertos puede contribuir a detectar T1046, pero no significa que detectemos todas las formas posibles de descubrimiento de servicios. 

## **10.9. Ejemplo de ficha completa para entregar** 

Voy a elegir un caso de uso relacionado con el propio laboratorio: detección de intrusiones en tráfico de red. 

|**Campo**|**Respuesta**|
|---|---|
|Ámbito elegido|Network Security: detección de intrusiones y comportamientos<br>anómalos en conexiones de red.|
|Datos: ¿qué<br>fuente usaríais?|Registros de conexiones procedentes de Zeek, NetFlow/IPFIX,<br>Suricata y firewalls. Utilizaríamos características como<br>protocolo, servicio, duración, bytes transferidos, número de<br>conexiones, errores SYN y diversidad de destinos.|
|Etiqueta: ¿qué<br>es positivo y de<br>dónde sale?|Positivo sería una conexión o conjunto de conexiones<br>confirmado como malicioso. Las etiquetas procederían de<br>incidentes investigados, ejercicios de Red Team controlados y<br>registros correlacionados con evidencias independientes. El<br>tráfico legítimo investigado y validado actuaría como clase<br>negativa.|
|Error caro: falso<br>negativo o falso<br>positivo|Principalmente el falso negativo, porque permitiría que una<br>actividad maliciosa pasase inadvertida. Sin embargo, los falsos<br>positivos también son relevantes porque pueden saturar el<br>SOC y ocultar alertas importantes.|
|Dataset público<br>para empezar|NSL-KDD, como referencia inicial para aprender y experimentar<br>con clasificación binaria. Posteriormente utilizaríamos datasets<br>más recientes como CIC-IDS2017 y, sobre todo, datos<br>representativos de nuestra propia infraestructura.|



Evasión: ¿cómo Podría ralentizar los escaneos, distribuir las conexiones entre engañaría un diferentes direcciones IP, utilizar servicios legítimos, modificar atacante al los patrones de tráfico o imitar el comportamiento habitual de modelo? los usuarios para reducir las señales estadísticas que utiliza el modelo. 

Técnicas T1046: Network Service Discovery; T1110: Brute Force; T1498: ATT&CK que Network Denial of Service. La cobertura sería parcial y cubriría dependería de los comportamientos concretos que hayamos entrenado y validado. 

### **¿Por qué he elegido este ejemplo?** 

Porque permite conectar toda la teoría del laboratorio con un problema real. 

Tenemos: 

1. Un problema: detectar intrusiones. 

2. Datos: conexiones de red. 

3. Características: propiedades de las conexiones. 

4. Etiquetas: actividad normal o maliciosa. 

5. Un algoritmo: clasificador. 

6. Un proceso de evaluación: comprobar si reconoce ataques no utilizados durante el entrenamiento. 

7. Un adversario: alguien que puede modificar su comportamiento para evadir el detector. 

Este es el ciclo fundamental de un proyecto de Machine Learning aplicado a ciberseguridad. 

# **11. Parte G: aprender un umbral sin utilizar Scikit-learn** 

Esta parte es especialmente interesante porque nos permite comprender qué hace realmente un algoritmo de aprendizaje cuando busca una regla. 

Hasta ahora habíamos utilizado Scikit-learn para entrenar árboles de decisión. 

La biblioteca realizaba los cálculos por nosotros. 

Ahora vamos a construir manualmente un mecanismo muy sencillo para encontrar un umbral que permita separar dos clases. 

No utilizaremos un algoritmo complejo. 

Solo necesitaremos operaciones matemáticas y NumPy. 

## **11.1. El problema que queremos resolver** 

El código es: 

None import numpy as np cps = np.array([2, 3, 40, 55]) y4 = np.array([0, 0, 1, 1]) 

Tenemos dos arrays. 

El primero: 

None cps = [2, 3, 40, 55] 

Contiene los valores de una característica numérica. 

El nombre cps puede interpretarse como conexiones por segundo en este ejemplo. 

El segundo: 

None y4 = [0, 0, 1, 1] 

Contiene las etiquetas correctas. 

- 0: normal. 

- 1: ataque. 

Por tanto, nuestra información es: 

**CP Etiqueta S** 

- 2 Normal 

- 3 Normal 40 Ataque 

- 55 Ataque 

Queremos encontrar un umbral que permita distinguir los dos grupos. 

La regla será: 

None pred = (cps > t).astype(int) 

Es decir: 

«Si el valor supera el umbral, clasificamos el registro como ataque». 

La pregunta es: 

**¿Qué valor debe tener t para minimizar los errores?** 

## **11.2. ¿Qué es un umbral?** 

Un umbral es un valor que utilizamos como punto de separación. 

Por ejemplo: 

None CPS > 20 `→` Ataque CPS <= 20 `→` Normal 

Con nuestros datos: 

**CP Predicción S** 

- 2 Normal 

- 3 Normal 

- 40 Ataque 

#### 55 Ataque 

Todas las clasificaciones son correctas. 

Por tanto, 20 es un umbral válido. 

Pero ¿es el único? 

No. 

Por ejemplo, 15 también funciona. 

Y 25 también. 

Y 30. 

Tenemos un intervalo de valores que separa perfectamente las clases. 

Ahora vamos a conseguir que el programa encuentre automáticamente un umbral válido. 

## **11.3. Construcción de candidatos** 

El código es: 

None candidatos = np.r_[ cps.min() - 1, (cps[:-1] + cps[1:]) / 2, cps.max() + 1 ] 

Vamos a dividirlo. 

**cps.min()** 

Devuelve el valor mínimo: 

None 2 

Por tanto: 

None cps.min() - 1 

devuelve: 

None 1 

Es un umbral por debajo de todos los valores. 

**cps[:-1]** 

Selecciona todos los elementos excepto el último. 

Resultado: 

None [2, 3, 40] 

**cps[1:]** 

Selecciona todos los elementos excepto el primero. 

Resultado: 

None [3, 40, 55] 

Ahora tenemos dos listas: 

None [2, 3, 40] [3, 40, 55] 

Representan parejas consecutivas. 

Podemos combinarlas: 

**Primer valor Segundo valor** 

2 3 3 40 40 55 

### **¿Qué hace esta operación?** 

None (cps[:-1] + cps[1:]) / 2 

Calcula la media entre cada pareja. 



<!-- Start of picture text -->
2+3<br>= 2. 5<br>2<br>3+40<br>= 21. 5<br>2<br>40+55<br>= 47. 5<br>2<br><!-- End of picture text -->

Obtenemos: 

None [2.5, 21.5, 47.5] 

¿Y por qué calculamos los puntos intermedios? 

Porque queremos probar separaciones entre valores consecutivos. 

Si los valores están ordenados, las predicciones de una regla basada en umbrales solamente cambian cuando el umbral atraviesa uno de esos valores. 

Por tanto, probar los puntos intermedios nos permite explorar las diferentes separaciones relevantes. 

### **Último elemento** 

None cps.max() + 1 

El máximo es 55. 

Añadimos 1: 

None 56 

Es un umbral superior a todos los valores. 

### **¿Qué hace np.r_?** 

Concatena los diferentes valores y arrays. 

Por tanto: 

None candidatos = np.r_[ 1, [2.5, 21.5, 47.5], 56 ] 

Resultado: 

None [1, 2.5, 21.5, 47.5, 56] 

Estos son los umbrales que vamos a evaluar. 

## **11.4. Evaluación de los umbrales** 

El siguiente bloque: 

None for t in candidatos: pred = (cps > t).astype(int) print( f"t={t:6.1f} errores={int((pred != y4).sum())}" ) 

Recorre cada umbral. 

Para cada uno: 

1. Genera predicciones. 

2. Las compara con las etiquetas reales. 

3. Cuenta cuántos errores se han producido. 

Vamos a hacerlo manualmente. 

### **Umbral 1** 

None t = 1 

Predicciones: 

None [1, 1, 1, 1] 

Todos los valores superan 1. 

Las etiquetas reales son: 

None [0, 0, 1, 1] 

Tenemos dos errores. 

### **Umbral 2.5** 

None t = 2.5 

Predicciones: 

None [0, 1, 1, 1] 

El valor 3 se clasifica erróneamente como ataque. 

Tenemos un error. 

### **Umbral 21.5** 

None t = 21.5 

Predicciones: 

None [0, 0, 1, 1] 

Coinciden exactamente con las etiquetas reales. 

Tenemos cero errores. 

### **Umbral 47.5** 

None t = 47.5 

Predicciones: 

None [0, 0, 0, 1] 

El valor 40 se clasifica erróneamente como normal. 

Tenemos un error. 

### **Umbral 56** 

None t = 56 

Predicciones: 

None [0, 0, 0, 0] 

Los ataques se clasifican como normales. 

Tenemos dos errores. 

### **Resultado** 

#### **Umbral Errores** 

1 2 2,5 1 21,5 0 47,5 1 56 2 

Por tanto: 

#### **Solo uno de los umbrales candidatos genera cero errores: 21,5.** 

Una precisión conceptual: no existe un único umbral matemáticamente válido. Cualquier valor desde 3 (incluido) hasta un valor inferior a 40 produce las mismas clasificaciones correctas. El programa encuentra uno de ellos, concretamente el punto medio entre las dos clases. 

## **11.5. Añadir un quinto flujo** 

El ejercicio propone añadir: 

None cps = 25 ataque = 1 

Ahora tenemos: 

- **CP Etiqueta** 

**S** 

- 2 Normal 

- 3 Normal 

- 25 Ataque 

- 40 Ataque 

- 55 Ataque 

Observa qué ha cambiado. 

Antes, el menor valor de ataque era 40. 

Ahora es 25. 

Por tanto, si queremos separar las clases mediante un umbral, debemos considerar: 

- Mayor valor normal: 3. 

- Menor valor de ataque: 25. 

Calculamos el punto medio: 



<!-- Start of picture text -->
𝑡= 3+25<br>2<br><!-- End of picture text -->

\[ \boxed{t=14} \] 

Ahora podemos utilizar: 

None CPS > 14 `→` Ataque CPS <= 14 `→` Normal 

Todas las clasificaciones son correctas. 

### **Importante: hay que mantener ordenados los datos** 

Si añadimos el nuevo registro al final: 

None cps = np.array([2, 3, 40, 55, 25]) y4 = np.array([0, 0, 1, 1, 1]) 

El código original presupone que los datos están ordenados. 

Por tanto, antes de calcular los puntos medios debemos ordenarlos manteniendo correctamente la correspondencia entre características y etiquetas: 

None orden = np.argsort(cps) cps = cps[orden] 

y4 = y4[orden] 

Ahora tendremos: 

None cps = [2, 3, 25, 40, 55] y4  = [0, 0, 1, 1, 1] 

Los candidatos serán: 

None [1, 2.5, 14, 32.5, 47.5, 56] 

El umbral perfecto es 14. 

### **¿Qué ha cambiado conceptualmente?** 

Hemos incorporado un nuevo ejemplo que modifica la separación entre las clases. 

El umbral anterior, 21.5, sigue funcionando, porque todavía se encuentra entre 3 y 25. 

Sin embargo, si utilizamos el criterio de elegir el punto medio del intervalo entre las clases, el nuevo umbral será 14. 

Esto es exactamente lo que hacen conceptualmente los algoritmos cuando buscan puntos de separación a partir de los datos. 

## **11.6. Penalizar cinco veces más los falsos negativos** 

Esta es la última pregunta del ejercicio. 

Hasta ahora todos los errores tenían el mismo coste. 

Pero en ciberseguridad no siempre es así. 

Imagina que estamos construyendo un detector de ransomware. 

Dejar pasar un ataque puede provocar: 

- Pérdida de datos. 

- Cifrado de servidores. 

- Interrupción de servicios. 

- Daños económicos. 

- Compromiso de información sensible. 

En cambio, generar una falsa alarma puede suponer que un analista tenga que investigar un evento legítimo. 

Ambos errores tienen un coste diferente. 

Por eso podemos asignar un peso a cada tipo de error. 

En este caso: 

𝐶𝑜𝑠𝑡𝑒(𝐹𝑁) = 5 𝐶𝑜𝑠𝑡𝑒(𝐹𝑃) = 1 

Es decir: 

Un falso negativo cuesta cinco veces más que un falso positivo. 

### **¿Cómo lo implementamos?** 

Podemos modificar el código para calcular los dos tipos de error por separado: 

None 

for t in candidatos: pred = (cps > t).astype(int) fp = ((y4 == 0) & (pred == 1)).sum() fn = ((y4 == 1) & (pred == 0)).sum() coste = fp + (5 * fn) print( f"t={t:5.1f} FP={fp} FN={fn} COSTE={coste}" ) 

Veamos qué hace. 

None (y4 == 0) & (pred == 1) 

Busca los casos donde: 

- La realidad es normal. 

- El modelo predice ataque. 

Es decir, falsos positivos. 

Después: 

None (y4 == 1) & (pred == 0) 

Identifica los falsos negativos. 

Finalmente: 

None coste = fp + (5 * fn) 

Calcula el coste total. 

### **Resultados con el quinto flujo** 

#### **Umbral FP FN Coste total** 

|1|2|0|2|
|---|---|---|---|
|2,5|1|0|1|
|14|0|0|0|
|32,5|0|1|5|
|47,5|0|2|10|
|56|0|3|15|



El umbral óptimo sigue siendo: 

\[ \boxed{t=14} \] 

¿Por qué no ha cambiado? 

Porque existe una separación que permite clasificar todos los ejemplos correctamente. 

No tenemos que sacrificar falsos positivos para reducir falsos negativos. 

El coste no cambia la decisión porque ya existe un umbral con coste cero. 

### **¿Qué ocurriría si las clases se solaparan?** 

Aquí está la verdadera importancia de la ponderación. 

Imagina que añadimos conexiones normales con valores elevados de CPS y conexiones maliciosas con valores bajos. 

Ahora no podremos separar perfectamente las clases con un único umbral. 

Tendremos que decidir qué errores estamos dispuestos a cometer. 

Como los falsos negativos cuestan cinco veces más, nos interesará reducirlos, aunque para ello tengamos que aceptar algún falso positivo. 

En nuestra regla: 

None 

pred = (cps > t).astype(int) 

Reducir el umbral significa clasificar más conexiones como ataques. 

Esto normalmente produce: 

- Más verdaderos positivos. 

- Menos falsos negativos. 

- Más falsos positivos. 

Por el contrario, aumentar el umbral suele reducir falsas alarmas, pero puede dejar pasar más ataques. 

Este es el compromiso entre detección y falsas alarmas. 

### **Respuestas para entregar** 

#### **1. ¿Cuántos umbrales dan cero errores?** 

De los candidatos generados por el código, solamente uno: 21,5. No obstante, cualquier umbral comprendido entre 3 (incluido) y 40 (excluido) permite clasificar correctamente los cuatro ejemplos. 

#### **2. ¿Cuál eliges?** 

Elegiría 21,5 porque es el punto medio entre el mayor valor normal (3) y el menor valor de ataque (40). Maximiza la separación respecto a ambos límites y evita favorecer artificialmente a una de las clases. 

#### **3. ¿Qué cambia al añadir un quinto flujo con CPS=25 y etiqueta de ataque?** 

El menor valor de ataque pasa de 40 a 25. Por tanto, el punto medio entre la última conexión normal y la primera maliciosa pasa a ser 14. Este umbral sigue separando perfectamente todas las muestras. 

#### **4. ¿Qué sucede al penalizar cinco veces más los falsos negativos?** 

Utilizamos una función de coste: coste = FP + 5 × FN. El umbral 14 sigue siendo el óptimo porque consigue cero falsos positivos y cero falsos negativos. Si las clases se solapasen, penalizar más los falsos negativos favorecería umbrales más bajos, aumentando la sensibilidad del detector aunque pudiesen producirse más falsas alarmas. 

# **12. Ampliación: reglas contra modelos y deriva (** **_Concept Drift_ )** 

Esta ampliación es especialmente interesante porque introduce una situación mucho más cercana a un problema real de ciberseguridad. 

Vamos a comparar: 

- Una regla manual. 

- Un modelo de regresión logística. 

Y después estudiaremos qué ocurre cuando cambia el comportamiento de los atacantes. 

El concepto fundamental es: 

**Un modelo que funciona bien hoy puede perder eficacia mañana porque el comportamiento del entorno o de los atacantes ha cambiado.** 

## **12.1. ¿Qué problema queremos resolver?** 

Queremos clasificar correos electrónicos en dos categorías: 

- Phishing. 

- Correo legítimo. 

Imagina que trabajas en un sistema de seguridad de correo. 

Cada día recibes miles de mensajes. 

Quieres identificar cuáles pueden intentar robar credenciales, distribuir malware o engañar a los usuarios. 

Vamos a utilizar tres características: 

**Feature Significado** 

urgent El correo contiene lenguaje que indica urgencia. e dom_di El dominio presenta una discrepancia respecto al esperado. st adj_ex El correo contiene un adjunto ejecutable. e 

Son señales simplificadas. 

Por ejemplo: 

None Asunto: URGENTE: Verifique su cuenta inmediatamente 

Podría activar urgente=1. 

Un correo que incluye un enlace con un dominio distinto al dominio esperado podría activar dom_dist=1. 

Un adjunto ejecutable podría activar adj_exe=1. 

La idea es combinar diferentes señales para distinguir phishing de correo legítimo. 

## **12.2. Generación de datos sintéticos** 

Primero: 

None import numpy as np 

rng = np.random.default_rng(7) 

n = 5000 

Estamos utilizando NumPy. 

Definimos: 

- Una semilla aleatoria. 

- 5.000 correos sintéticos. 

### **¿Qué significa datos sintéticos?** 

Son datos generados artificialmente para simular una situación. 

No estamos utilizando una base de datos real de correos. 

Estamos creando ejemplos controlados con determinadas probabilidades para poder experimentar. 

Esto tiene ventajas: 

- Sabemos cómo se han generado. 

- Conocemos las etiquetas correctas. 

- Podemos controlar la frecuencia de los comportamientos. 

- Podemos modificar las condiciones. 

- Podemos reproducir los experimentos. 

Pero también tiene limitaciones: 

Un conjunto de datos sintético no necesariamente representa el comportamiento real de los correos maliciosos. 

### **¿Qué hace default_rng(7)?** 

Crea un generador de números aleatorios. 

La semilla 7 permite reproducir la generación de datos. 

Si ejecutamos repetidamente el mismo código con la misma semilla, obtendremos los mismos datos en las mismas condiciones de ejecución. 

## **12.3. Creación de las etiquetas** 

None yb = rng.random(n) < 0.10 

#### Vamos a descomponerlo. 

None rng.random(n) 

Genera 5.000 valores aleatorios entre 0 y 1. 

Por ejemplo: 

None 0.15 0.82 0.04 0.91 0.03 ... 

Después: 

None < 0.10 

Compara cada número con 0.10. 

Los números inferiores a 0.10 se convierten en True. 

Los demás, en False. 

Por tanto, estamos creando una variable booleana. 

La probabilidad de obtener True es del 10 %. 

La interpretamos así: 

- True: phishing. 

- False: correo legítimo. 

En promedio, de los 5.000 correos: 

5000 × 0. 10 = 500 

Esperamos unos 500 correos de phishing y 4.500 legítimos. 

#### **Aquí estamos introduciendo una tasa base del 10 %.** 

Esto es mucho más equilibrado que el 0,01 % de la Parte E. 

## **12.4. Creación de la característica urgente** 

None urgente = np.where( yb, rng.random(n) < 0.60, rng.random(n) < 0.05 ) 

Esta instrucción introduce un concepto importante: generar características en función de la etiqueta. 

Recordemos: 

- yb=True: phishing. 

- yb=False: correo legítimo. 

La función np.where() funciona conceptualmente así: 

None np.where(condicion, valor_si_verdadero, valor_si_falso) 

En nuestro caso: 

Si el correo es phishing: 

None rng.random(n) < 0.60 

La probabilidad de que contenga lenguaje urgente es del 60 %. 

Si el correo es legítimo: 

None rng.random(n) < 0.05 

La probabilidad es del 5 %. 

Por tanto: 

**Tipo de correo Probabilidad de contener urgencia** Phishing 60 % Legítimo 5 % 

Esto significa que los correos de phishing tienen más probabilidades de presentar esa característica. 

Pero cuidado. 

No todos los correos de phishing contienen lenguaje urgente. 

Y algunos correos legítimos también lo contienen. 

Por tanto, no es una señal perfecta. 

### **¿Qué significa estadísticamente?** 

La característica urgente presenta una asociación con la etiqueta phishing. 

Un algoritmo podría aprender que los correos que contienen esa señal tienen más probabilidades de ser maliciosos. 

Pero no debería utilizarla como única condición. 

## **12.5. Creación de dominio diferente** 

None dom_dist = np.where( yb, rng.random(n) < 0.70, rng.random(n) < 0.03 ) 

Aplicamos la misma lógica. 

Si el correo es phishing: 

● Probabilidad de presentar un dominio diferente: 70 %. 

Si es legítimo: 

● Probabilidad: 3 %. 

Por tanto: 

**Tipo de correo Probabilidad de dominio diferente** Phishing 70 % Legítimo 3 % 

Esta característica tiene una asociación incluso más marcada que urgente. 

Por tanto, puede resultar especialmente útil. 

### **Ejemplo** 

Imagina que recibes un correo que aparentemente procede de: 

None security@empresa.com 

Pero el dominio real utilizado en los enlaces no coincide con el esperado. 

Podríamos considerar esa discrepancia como una señal. 

Una aclaración: el ejemplo del laboratorio es una simplificación extrema. En un entorno real, hay que considerar dominios legítimos de proveedores, servicios de terceros, redirecciones, plataformas de marketing y otros comportamientos que pueden provocar discrepancias sin que exista phishing. 

## **12.6. Creación de adjuntos ejecutables** 

None adj_exe = np.where( yb, rng.random(n) < 0.25, rng.random(n) < 0.01 

) 

Probabilidades: 

**Tipo de correo Probabilidad de adjunto ejecutable** Phishing 25 % Legítimo 1 % 

Esta señal puede aportar información relevante. 

Sin embargo, muchos ataques de phishing utilizan enlaces y no adjuntos. 

Y los adjuntos ejecutables no siempre son maliciosos. 

De nuevo, estamos utilizando una característica probabilística. 

## **12.7. Construcción de Xb** 

None Xb = np.c_[ urgente, dom_dist, adj_exe ].astype(int) 

Ahora combinamos las tres características. 

np.c_ permite concatenarlas como columnas. 

Obtenemos una matriz similar a esta: 

|**urgente**|**dom_dist**|**adj**|**_exe**|
|---|---|---|---|
|0|0|0||
|1|1|0||
|0|1|0||



1 1 1 0 0 0 

Cada fila representa un correo. 

Cada columna representa una característica. 

Después: 

None .astype(int) 

Convierte los valores booleanos a números enteros: 

- False → 0. 

- True → 1. 

Ya tenemos nuestras características: 



<!-- Start of picture text -->
𝑋𝑏<br><!-- End of picture text -->

Y nuestras etiquetas: 



<!-- Start of picture text -->
𝑦𝑏<br><!-- End of picture text -->

Es el mismo esquema que utilizamos con NSL-KDD. 

## **12.8. Separar entrenamiento y prueba** 

El código es: 

None from sklearn.model_selection import train_test_split Xtr, Xte, ytr, yte = train_test_split( Xb, yb, test_size=0.3, stratify=yb, 

random_state=7 ) 

Vamos a entenderlo. 

train_test_split() divide los datos en dos conjuntos. 

Tenemos 5.000 correos. 

Indicamos: 

None test_size=0.3 

Queremos utilizar: 

- 70 % para entrenamiento. 

- 30 % para prueba. 

Por tanto: 

#### **Conjunto Registros** 

Train 3.500 Test 1.500 Total 5.000 

### **¿Qué significa stratify=yb?** 

Este parámetro es importante. 

Recordemos que el conjunto original tiene aproximadamente: 

- 10 % phishing. 

- 90 % legítimos. 

Queremos mantener una proporción similar en entrenamiento y prueba. 

Sin stratify, la división aleatoria podría generar diferencias importantes en la distribución de clases. 

Por ejemplo: 

None Train: 12 % phishing Test: 5 % phishing 

Eso complicaría la comparación. 

Con: 

None stratify=yb 

intentamos preservar la distribución de las etiquetas en ambos conjuntos. 

Es especialmente útil cuando existe desbalanceo de clases. 

### **¿Qué hace random_state=7?** 

Fija la semilla del proceso de división. 

Así podemos repetir el experimento de forma reproducible. 

# **13. Comparación de una regla manual y una regresión logística** 

Ahora llega el momento de comparar los dos detectores. 

## **13.1. Regla manual** 

None regla = Xte[:, 0] == 1 

Recordemos el orden de las columnas: 

None 0 `→` urgente 1 `→` dom_dist 

2 `→` adj_exe 

Por tanto: 

None Xte[:, 0] 

selecciona la primera característica de todos los correos de prueba. 

Es decir, urgente. 

La regla es: 

None Si urgente = 1: Phishing Si urgente = 0: Legítimo 

Es una regla extremadamente sencilla. 

No tiene en cuenta el dominio ni los adjuntos. 

### **Evaluar la regla** 

None print( "Regla P=%.2f R=%.2f" % ( precision_score(yte, regla), recall_score(yte, regla) ) ) 

Estamos calculando dos métricas. 

#### **Precision:** 

De todos los correos que hemos marcado como phishing, ¿cuántos realmente lo son? 

#### **Recall:** 

De todos los correos de phishing existentes, ¿cuántos hemos identificado? 

Los resultados de esta ejecución son aproximadamente: 

None 

Regla P=0.62 R=0.66 

Esto significa: 

- Precision del 62 %. 

- Recall del 66 %. 

La regla identifica aproximadamente dos tercios del phishing, pero genera bastantes falsas alarmas. 

## **13.2. ¿Qué es la regresión logística?** 

Ahora vamos a utilizar otro algoritmo de Machine Learning. 

None 

from sklearn.linear_model import LogisticRegression 

La regresión logística es un algoritmo de clasificación. 

A pesar de incluir la palabra regresión, se utiliza habitualmente para resolver problemas de clasificación binaria. 

Su funcionamiento consiste en combinar diferentes características mediante una función matemática y estimar la probabilidad de pertenencia a una clase. 

En nuestro caso: 

- Probabilidad de phishing. 

- Probabilidad de correo legítimo. 

### **¿Cómo funciona conceptualmente?** 

El modelo aprende un conjunto de coeficientes. 

Podemos representar su funcionamiento mediante: 



<!-- Start of picture text -->
𝑧= 𝑏+ 𝑤1𝑥1 + 𝑤2𝑥2 + 𝑤3𝑥3<br><!-- End of picture text -->

Donde: 

- 𝑏: término independiente. 

- 𝑤1, 𝑤2, 𝑤3: coeficientes aprendidos. 

- : características del correo. 

- 𝑥1, 𝑥2, 𝑥3 

En nuestro caso: 



<!-- Start of picture text -->
𝑧= 𝑏+ 𝑤1(𝑢𝑟𝑔𝑒𝑛𝑡𝑒) + 𝑤2(𝑑𝑜𝑚_𝑑𝑖𝑠𝑡) + 𝑤3(𝑎𝑑𝑗_𝑒𝑥𝑒)<br><!-- End of picture text -->

Después utilizamos la función sigmoide: 



<!-- Start of picture text -->
1<br>𝑃(𝑝ℎ𝑖𝑠ℎ𝑖𝑛𝑔) = −𝑧<br>1+𝑒<br><!-- End of picture text -->

Esta función transforma el resultado matemático en un valor entre 0 y 1. 

Por ejemplo: 

None 0.05 `→` 5 % de probabilidad estimada 0.50 `→` 50 % de probabilidad estimada 0.95 `→` 95 % de probabilidad estimada 

Esto es una probabilidad estimada por el modelo, no una garantía de que el correo sea malicioso. 

### **¿Qué hace fit()?** 

None modelo = LogisticRegression().fit(Xtr, ytr) 

Entrena el modelo. 

Le proporcionamos: 

- Características de entrenamiento. 

● Etiquetas conocidas. 

El algoritmo aprende los coeficientes que permiten relacionar las características con la probabilidad de phishing. 

### **¿Qué hace predict()?** 

None pred = modelo.predict(Xte) 

Utiliza el modelo entrenado para clasificar los correos del conjunto de prueba. 

Por defecto, en esta configuración de regresión logística, utiliza un umbral de probabilidad de 0,5 para tomar la decisión binaria. 

Es decir: 

None Probabilidad >= 0.5 `→` Phishing Probabilidad < 0.5 `→` Legítimo 

En producción, ese umbral se puede ajustar según el coste de los errores y las necesidades del SOC. 

### **Evaluación** 

None print( "Modelo P=%.2f R=%.2f" % ( precision_score(yte, pred), recall_score(yte, pred) ) ) 

En esta ejecución obtenemos aproximadamente: 

None Modelo P=0.99 R=0.59 

Comparamos: 

|**Detector**|**Precision**|**Recall**|
|---|---|---|
|Regla manual|0,62|0,66|
|Regresión logística|0,99|0,59|



¡Esto es muy interesante! 

El modelo tiene una Precision muy superior, pero un Recall inferior. 

¿Qué significa? 

La regresión logística genera muy pocas falsas alarmas, pero deja escapar más correos de phishing que la regla manual. 

La regla manual detecta una proporción mayor de los correos maliciosos, pero también clasifica incorrectamente más correos legítimos. 

Por tanto: 

#### **El modelo de Machine Learning no es automáticamente mejor en todas las métricas.** 

Depende de qué objetivo queramos priorizar. 

En este caso, el modelo consigue una Precision extraordinariamente elevada, pero quizá no resulta adecuado si nuestro principal objetivo es no dejar escapar phishing. 

Podríamos investigar diferentes umbrales de clasificación para encontrar otro equilibrio. 

## **13.3. ¿Qué representan los coeficientes?** 

El último bloque es: 



<!-- Start of picture text -->
None<br>print(<br>    dict(<br>        zip(<br>            [<br>                "urgente",<br>                "dominio_distinto",<br><!-- End of picture text -->

"adjunto_exe" ], modelo.coef_[0].round(2) ) ) ) 

#### Vamos por partes. 

### **modelo.coef_** 

Contiene los coeficientes que ha aprendido la regresión logística. 

En nuestra ejecución: 

|**Característica**|**Coeficiente aproximado**|
|---|---|
|urgente|3,18|
|dominio_distinto|3,91|
|adjunto_exe|2,45|



¿Qué significan? 

Son pesos que indican cómo influye cada característica en el resultado matemático del modelo. 

En este ejemplo, los tres son positivos. 

Esto significa que la presencia de esas señales incrementa los logaritmos de las probabilidades relativas de phishing, manteniendo constantes las otras características. 

De forma simplificada: 

- urgente: aporta una señal positiva. 

- dom_dist: aporta una señal positiva todavía mayor. 

- adj_exe: también aporta una señal positiva. 

### **¿Qué significa el coeficiente mayor de dominio_distinto?** 

El modelo ha aprendido que esta característica proporciona una asociación importante con la etiqueta phishing. 

Esto encaja con los datos artificiales que generamos: 

- 70 % de phishing presentan esta característica. 

- Solo 3 % de correos legítimos la presentan. 

Por tanto, resulta lógico que el modelo le asigne un peso elevado. 

### **Atención: los coeficientes no son porcentajes** 

Un coeficiente de 3,91 no significa: 

«El dominio diferente supone un 391 % de probabilidad de phishing». 

Tampoco significa que esa característica sea causalmente responsable del ataque. 

Son pesos matemáticos asociados al modelo. 

En este ejemplo podemos interpretarlos como asociaciones aprendidas porque conocemos cómo hemos generado los datos, pero no debemos extrapolar esa interpretación directamente a un entorno real. 

# **14. Variante de deriva: ¿qué pasa si los atacantes cambian su comportamiento?** 

Esta parte introduce uno de los problemas más importantes de los sistemas de detección basados en Machine Learning. 

Imagina que has desplegado tu modelo. 

Inicialmente funciona muy bien porque: 

- Muchos correos de phishing contienen lenguaje urgente. 

- Muchos utilizan dominios diferentes. 

- Algunos incluyen adjuntos ejecutables. 

Pero los atacantes evolucionan. 

Empiezan a registrar dominios que parecen legítimos y coherentes con la organización atacada. 

Por ejemplo, en lugar de utilizar dominios evidentemente extraños, utilizan dominios visualmente parecidos al dominio legítimo. 

Como consecuencia, la característica dom_dist deja de ser tan frecuente en los correos maliciosos. 

En el laboratorio vamos a modificar: 



<!-- Start of picture text -->
None<br>P(dom_dist = 1 | phishing)<br><!-- End of picture text -->

De: 



<!-- Start of picture text -->
None<br>0.70<br><!-- End of picture text -->



<!-- Start of picture text -->
A:<br><!-- End of picture text -->



<!-- Start of picture text -->
None<br>0.20<br><!-- End of picture text -->

Ahora únicamente el 20 % de los correos maliciosos presentan esa característica. 

El modelo ya no recibe el mismo tipo de información que recibió durante el entrenamiento. 

## **14.1. ¿Qué es Concept Drift?** 

Concept Drift hace referencia al cambio en la relación entre los datos de entrada y las etiquetas que queremos predecir. 

En un entorno de seguridad puede suceder porque: 

- Los atacantes modifican sus técnicas. 

- Aparecen nuevas familias de malware. 

- Cambian los servicios de una organización. 

- Los usuarios modifican sus patrones de actividad. 

- Cambia la infraestructura. 

- Se introducen nuevas tecnologías. 

Es importante distinguirlo de otro concepto: 

**Data Drift:** cambian las distribuciones de las características de entrada. 

**Concept Drift:** cambia la relación entre las características y la clase que queremos predecir. 

En nuestro ejemplo, la frecuencia de dom_dist en los correos de phishing disminuye. 

Esto es un cambio en la distribución de la característica asociada a una clase y puede terminar perjudicando el rendimiento del modelo. 

No todos los cambios de distribución implican necesariamente Concept Drift, pero pueden ser una señal de que el modelo necesita revisión. 

## **14.2. Simular el cambio** 

El ejercicio no proporciona el código concreto para generar el segundo dataset. 

Una manera sencilla de aislar el efecto de dom_dist consiste en reutilizar los mismos correos de prueba, manteniendo sus etiquetas y las otras características, y modificar la distribución de esa señal únicamente entre los correos de phishing. 

None Xte_drift = Xte.copy() rng_drift = np.random.default_rng(2026) mask_phish = yte == 1 Xte_drift[mask_phish, 1] = ( rng_drift.random(mask_phish.sum()) < 0.20 ).astype(int) 

¿Qué estamos haciendo? 

1. Copiamos el conjunto de prueba. 

2. Identificamos los correos que realmente son phishing. 

3. Sustituimos su característica dom_dist. 

4. Ahora solo el 20 % de esos correos tendrá dom_dist=1. 

El resto de las características se mantienen. 

Es un experimento controlado para aislar el efecto de esa variable. 

Ahora volvemos a utilizar el modelo original: 

None pred_drift = modelo.predict(Xte_drift) 

Importante: 

#### **No estamos reentrenando el modelo.** 

Queremos comprobar cómo se comporta el modelo anterior cuando cambia el comportamiento de los datos. 

Finalmente: 

None print( "Recall anterior:", recall_score(yte, pred) ) print( "Recall con deriva:", recall_score(yte, pred_drift) ) 

Los resultados de esta simulación reproducible son aproximadamente: 

|**Situación**|**Recall**|
|---|---|
|Distribución original|58,94<br>%|
|Después del cambio|21,85<br>%|



El descenso es de aproximadamente: 

58. 94 −21. 85 = 37. 09 

Es decir: 

#### **El Recall cae unos 37 puntos porcentuales.** 

En términos relativos, la caída es aproximadamente del 63 %. 

Los valores exactos dependen de cómo se genere el segundo dataset, pero esta simulación mantiene las mismas etiquetas y modifica únicamente la característica estudiada. 

### **¿Por qué cae tanto?** 

Porque durante el entrenamiento el modelo ha aprendido que dom_dist es una señal muy importante. 

Tiene un coeficiente elevado: 

None 

dom_dist = 3.91 

Cuando los atacantes dejan de presentar esa característica con tanta frecuencia, el modelo pierde una de sus señales más útiles. 

Muchos correos maliciosos dejan de alcanzar la puntuación necesaria para clasificarse como phishing. 

Por tanto, aparecen más falsos negativos. 

### **¿Qué haríamos en un entorno real?** 

No deberíamos asumir que el modelo seguirá funcionando indefinidamente. 

Necesitamos establecer mecanismos para detectar cambios. 

Por ejemplo: 

#### **1. Monitorizar el rendimiento.** 

Medir periódicamente Precision, Recall, FPR y otras métricas. 

#### **2. Monitorizar la distribución de las características.** 

Comprobar si las señales utilizadas por el modelo están cambiando. 

#### **3. Investigar las nuevas amenazas.** 

Identificar por qué están desapareciendo las características que antes permitían reconocer los ataques. 

#### **4. Incorporar nuevas señales.** 

Por ejemplo: 

#### ● Antigüedad del dominio. 

- Similitud con dominios legítimos. 

- Resultados SPF, DKIM y DMARC. 

- Reputación de URL. 

- Análisis de adjuntos. 

- Identidad y comportamiento del remitente. 

- Correlación con autenticaciones posteriores. 

#### **5. Entrenar y validar una nueva versión.** 

Incorporar ejemplos recientes correctamente etiquetados y evaluar el nuevo modelo antes de desplegarlo. 

No basta con volver a entrenar automáticamente con cualquier dato nuevo. 

Necesitamos etiquetas fiables y comprobar que el nuevo modelo realmente mejora. 

### **Conclusión de la ampliación** 

El problema no termina cuando conseguimos entrenar un modelo con buenos resultados. 

Un sistema de detección debe mantenerse y evaluarse continuamente porque las características del entorno y el comportamiento de los atacantes pueden cambiar. 

Un modelo que funcionaba correctamente hace seis meses puede no ser adecuado hoy. 

# **15. Autoevaluación: respuestas explicadas** 

Esta sección pretende comprobar si has entendido los conceptos fundamentales y puedes trasladarlos a un problema de seguridad que no sea exactamente el del laboratorio. 

Voy a responder las cinco preguntas desarrollando el razonamiento. 

## **Pregunta 1. Diferencia entre IA, ML y DL, con un ejemplo de seguridad de cada una** 

### **Inteligencia Artificial** 

Es el campo general que busca desarrollar sistemas capaces de realizar tareas que asociamos a capacidades inteligentes. 

No necesita necesariamente aprender de datos. 

**Ejemplo:** un SIEM que utiliza reglas para identificar más de 20 intentos fallidos de autenticación en un minuto. 

La condición ha sido definida manualmente. 

### **Machine Learning** 

Es una rama de IA en la que los algoritmos aprenden relaciones y patrones a partir de datos. 

**Ejemplo:** un clasificador entrenado con registros de autenticación que aprende a diferenciar comportamientos legítimos de intentos de fuerza bruta. 

El analista proporciona ejemplos y etiquetas, y el algoritmo aprende a realizar clasificaciones. 

### **Deep Learning** 

Es una rama de ML que utiliza redes neuronales profundas, compuestas por múltiples capas, para aprender representaciones complejas. 

**Ejemplo:** una red neuronal que analiza secuencias de eventos y comportamientos de procesos para identificar patrones asociados a malware. 

### **Resumen** 

|**Concept**<br>**o**|**Característica principal**|**Ejemplo**|
|---|---|---|
|IA|Campo general de sistemas inteligentes.|Motor de reglas de un<br>SIEM.|
|ML|Aprende patrones a partir de datos.|Clasificador de fuerza<br>bruta.|
|DL|Aprende representaciones complejas<br>mediante redes neuronales profundas.|Red neuronal para<br>detectar malware.|



La relación es jerárquica: 

𝐷𝐿⊂𝑀𝐿⊂𝐼𝐴 

## **Pregunta 2. ¿Por qué una exactitud del 99,9 % no demuestra que un detector sirva?** 

Porque Accuracy no tiene en cuenta suficientemente las consecuencias operativas de los diferentes tipos de error. 

Cuando trabajamos con eventos muy poco frecuentes, un modelo puede obtener una exactitud extraordinaria simplemente clasificándolo todo como normal. 

### **Ejemplo** 

Tenemos 100.000 eventos: 

- 99.900 son legítimos. 

- 100 son ataques. 

Creamos un detector que clasifica absolutamente todos los eventos como legítimos. 

Resultado: 

**Métrica Resultado** TN 99.900 TP 0 FP 0 FN 100 

Calculamos Accuracy: 

|𝐴𝑐𝑐𝑢𝑟𝑎𝑐𝑦=|99900<br>100000|
|---|---|



\[ \boxed{Accuracy=99.9\%} \] Parece un resultado excelente. Pero: 

𝑇𝑃 𝑅𝑒𝑐𝑎𝑙𝑙= 𝑇𝑃+𝐹𝑁 \[ Recall=\frac{0}{100}=0\% \] El detector no identifica ningún ataque. 

### **Conclusión** 

Accuracy debe analizarse conjuntamente con otras métricas: 

- Precision. 

- Recall. 

- FPR. 

- F1-score. 

- Matriz de confusión. 

Además, en sistemas de detección de ciberseguridad necesitamos considerar la tasa base y el coste operativo de las falsas alarmas. 

## **Pregunta 3. Tres cosas que pueden hacer fallar en tu red un modelo entrenado con NSL-KDD** 

Hay muchas razones. Las tres siguientes son especialmente importantes. 

### **1. Diferencias entre el tráfico histórico y el tráfico moderno** 

NSL-KDD deriva de un entorno de tráfico histórico de finales de los años noventa. 

Las redes actuales tienen características diferentes: 

- Servicios cloud. 

- Aplicaciones SaaS. 

- Comunicaciones cifradas. 

- Arquitecturas distribuidas. 

- Contenedores. 

- Microservicios. 

- Infraestructuras híbridas. 

- Dispositivos IoT. 

Los patrones que permitían distinguir los ataques en el dataset pueden no ser representativos de las amenazas y comunicaciones actuales. 

Un modelo puede haber aprendido características que ya no resultan relevantes. 

### **2. Cambio de distribución entre el dataset y la organización** 

Imagina que el modelo ha aprendido que una elevada cantidad de conexiones hacia un mismo servicio representa un comportamiento sospechoso. 

Sin embargo, nuestra organización tiene aplicaciones que generan miles de conexiones legítimas. 

El modelo podría producir numerosas falsas alarmas. 

También puede suceder lo contrario. 

Un atacante puede aprovechar comportamientos habituales de nuestra organización para ocultar su actividad. 

El problema es que los datos de entrenamiento no representan correctamente el entorno donde desplegamos el detector. 

### **3. Ataques desconocidos y evasión** 

El modelo puede haber aprendido los patrones de determinadas familias de ataques, pero eso no significa que reconozca todas las técnicas posibles. 

Un atacante podría: 

- Modificar el ritmo de las conexiones. 

- Distribuir la actividad entre varias IP. 

- Utilizar servicios legítimos. 

- Reducir las señales estadísticas que el modelo considera sospechosas. 

- Emplear técnicas que no aparecen en el entrenamiento. 

Además, los patrones pueden cambiar con el tiempo. 

El modelo necesita monitorización y actualizaciones basadas en datos recientes. 

### **Resumen** 

1. NSL-KDD contiene tráfico y ataques históricos que no representan necesariamente una red moderna. 

2. Las características del tráfico y su distribución pueden ser diferentes en nuestra organización. 

3. Los atacantes pueden utilizar comportamientos desconocidos o modificar sus técnicas para evadir el modelo. 

## **Pregunta 4. ¿Qué significa que un modelo generalice?** 

Significa que es capaz de aplicar los patrones aprendidos durante el entrenamiento a ejemplos que no ha visto anteriormente. 

Un modelo no debe limitarse a memorizar los registros utilizados durante su entrenamiento. 

Debe identificar relaciones suficientemente generales como para realizar predicciones correctas sobre datos nuevos. 

### **Ejemplo** 

Entrenamos un detector de phishing con 10.000 correos. 

Después le proporcionamos otros 2.000 correos que nunca había visto. 

Si mantiene un buen rendimiento sobre esos nuevos ejemplos, significa que está generalizando correctamente, suponiendo que representan el entorno donde queremos utilizarlo. 

Si obtiene un 99 % de Accuracy durante el entrenamiento y un 50 % durante la prueba, probablemente no está generalizando adecuadamente. 

### **Conclusión** 

Generalizar es aprender patrones, no memorizar ejemplos. 

Es uno de los objetivos fundamentales del Machine Learning. 

## **Pregunta 5. ¿Qué dato necesitas para conocer la precisión real de un detector en tu SOC?** 

Necesitamos conocer cuántas alertas son verdaderos positivos y cuántas son falsos positivos en condiciones reales de funcionamiento. 

Recordemos: 

𝑇𝑃 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛= 𝑇𝑃+𝐹𝑃 

Por ejemplo: 

Durante un mes, nuestro detector genera 1.000 alertas. 

Los analistas investigan los resultados y determinan que: 

- 200 corresponden a incidentes reales. 

- 800 son falsas alarmas. 

Entonces: 

\[ \boxed{Precision=20\%} \] 

200 𝑃𝑟𝑒𝑐𝑖𝑠𝑖𝑜𝑛= 1000 

Para conseguir una estimación fiable necesitamos: 

- Un periodo de observación representativo. 

- Alertas investigadas y correctamente etiquetadas. 

- Criterios consistentes para determinar si un evento es malicioso. 

- Considerar las características de la infraestructura. 

- Evitar calcular la métrica exclusivamente sobre los eventos que han sido más fáciles de investigar. 

Si solo investigamos las alertas que consideramos sospechosas y dejamos sin clasificar el resto, nuestra estimación podría estar sesgada. 

**La precisión real de un detector en un SOC no se obtiene a partir de su Accuracy en un dataset académico ni de la probabilidad que devuelve el modelo. Se obtiene contrastando sus alertas con resultados reales y etiquetas fiables.** 

# **16. Antes de entregar: qué estamos haciendo y por qué** 

El apartado final del notebook indica cómo preparar la entrega. 

Sin embargo, es interesante entender qué estamos comprobando. 

## **16.1. Reiniciar el kernel y ejecutar todo** 

Cuando trabajamos con notebooks es relativamente fácil generar dependencias accidentales. 

Por ejemplo: 

1. Ejecutas una celda. 

2. Creas una variable. 

3. Modificas otra celda. 

4. Ejecutas únicamente la segunda. 

5. El notebook parece funcionar porque todavía existe una variable anterior en memoria. 

Pero cuando otra persona abre el documento y ejecuta las celdas desde cero, puede fallar. 

Por eso reiniciamos el kernel y ejecutamos todas las celdas. 

Estamos comprobando la reproducibilidad del laboratorio. 

### **¿Qué significa reproducibilidad?** 

Significa que otra persona puede repetir el procedimiento siguiendo las instrucciones y obtener resultados equivalentes. 

En Machine Learning es especialmente importante porque los resultados deben poder verificarse. 

## **16.2. ¿Qué archivos hay que entregar?** 

El laboratorio solicita tres elementos: 

**Archivo Contenido** 

ia1_panorama.i Notebook con el código, explicaciones y respuestas. pynb utils.py Módulo que permite cargar NSL-KDD. 

Ficha de la Parte F Descripción del caso de uso propuesto. 

El notebook documenta el proceso experimental. 

El módulo contiene la funcionalidad reutilizable. 

La ficha demuestra que puedes plantear un problema de seguridad y analizar cómo podría resolverse mediante IA. 

# **17. Observaciones importantes: qué demuestra realmente el laboratorio y qué no** 

Hay algunas cuestiones metodológicas y técnicas que conviene tener claras. Son especialmente importantes si posteriormente quieres aplicar estos conocimientos a proyectos de detección reales. 

## **17.1. NSL-KDD no representa una red real moderna** 

NSL-KDD es útil para aprender porque proporciona: 

- Datos etiquetados. 

- Diferentes familias de ataques. 

- Características numéricas y categóricas. 

- Separación entre entrenamiento y prueba. 

- Un entorno reproducible. 

Pero tiene limitaciones. 

Sus datos proceden de tráfico histórico, derivado de las evaluaciones DARPA de los años noventa. 

No representa directamente: 

- Tráfico cloud moderno. 

- Comunicaciones actuales cifradas. 

- Arquitecturas Zero Trust. 

- Comportamientos actuales de aplicaciones SaaS. 

- Infraestructuras Kubernetes. 

- Amenazas modernas. 

- Comportamientos actuales de usuarios y dispositivos. 

De hecho, investigaciones recientes siguen señalando la antigüedad de NSL-KDD y su falta de representación de amenazas modernas como limitaciones del dataset. <u>Springer</u> 

Por tanto, debes interpretarlo como un laboratorio de aprendizaje, no como una solución que puedas desplegar directamente en un SOC. 

## **17.2. Una característica no es necesariamente una prueba de ataque** 

Supongamos: 

None serror_rate = 0.95 

Es una señal que puede resultar interesante. 

Pero no significa que necesariamente exista un ataque. 

Podría haber situaciones legítimas que produzcan comportamientos similares. 

Esto nos lleva a distinguir: 

- Indicador. 

- Característica. 

- Evidencia. 

- Clasificación. 

- Confirmación de incidente. 

Una característica aporta información al modelo, pero no demuestra por sí sola que se esté produciendo un ataque. 

## **17.3. El árbol de profundidad 1 no combina las tres características** 

Aunque proporcionemos: 

None X = df[[ "serror_rate", "same_srv_rate", "count" ]] 

Con: 

None max_depth=1 

el árbol únicamente realiza una división. 

Tiene que seleccionar una característica y un umbral. 

Para construir combinaciones de decisiones necesita aumentar su profundidad. 

Es importante no confundir que el modelo reciba tres características con que utilice necesariamente las tres en su decisión. 

## **17.4. La Accuracy no es suficiente para evaluar un IDS** 

El laboratorio utiliza Accuracy como primera aproximación. 

Pero para evaluar un detector de intrusiones en un SOC también necesitaríamos: 

- Precision. 

- Recall. 

- FPR. 

- Matriz de confusión. 

- F1-score. 

- Curvas Precision-Recall. 

- Coste operativo de las alertas. 

El objetivo no es conseguir el porcentaje más alto de aciertos a cualquier precio. 

Es conseguir un sistema que detecte las amenazas relevantes y que pueda utilizarse operativamente. 

## **17.5. Los datos de entrenamiento determinan qué puede aprender el modelo** 

Un modelo supervisado aprende a partir de los ejemplos disponibles. 

Si entrenamos exclusivamente con ataques SYN flood, no debemos esperar que identifique automáticamente cualquier otra técnica de ataque. 

Si las etiquetas son incorrectas, puede aprender relaciones incorrectas. 

Si los datos no son representativos, puede fallar al desplegarlo. 

Si cambia el comportamiento de los atacantes, puede perder rendimiento. 

Por eso la recopilación, preparación, etiquetado y validación de datos son tan importantes como elegir el algoritmo. 

## **17.6. Algunas mejoras posibles en el código** 

El laboratorio es adecuado como introducción, pero conviene identificar algunas cuestiones: 

|**Bloque**|**Observación**|**Mejora**|
|---|---|---|
|Preparación|No se verifica la integridad de<br>los archivos descargados.|Comprobar hashes.|
|load_nsl_|Cualquier valor diferente de|Validar los valores permitidos.|
|kdd()|trainselecciona el test.||
|Etiquetas|La conversión supone que la<br>etiqueta normal coincide<br>exactamente connormal.|Normalizar espacios y formato<br>cuando se reutilice con otros<br>datasets.|



|Parte B|Los histogramas utilizan<br>frecuencias absolutas.|Utilizar intervalos comunes y<br>densidades para comparar<br>distribuciones.|
|---|---|---|
|Parte C|El modelo se evalúa con datos<br>de entrenamiento.|Utilizar un conjunto<br>independiente.|
|Parte D|Se examina el test para<br>diferentes profundidades.|Utilizar validación para<br>seleccionar hiperparámetros.|
|Parte D|Solo se mide Accuracy.|Incorporar Precision, Recall y<br>FPR.|
|Parte G|Se presupone quecpsestá<br>ordenado.|Ordenar las características<br>manteniendo las etiquetas<br>correspondientes.|
|Ampliación|Se utiliza el umbral<br>predeterminado de regresión<br>logística.|Experimentar con umbrales<br>según el coste de los errores.|



También es importante comprender que los resultados de la ampliación sintética no son extrapolables directamente al comportamiento de un detector real de phishing. 

Los datos se han generado artificialmente con probabilidades predefinidas. Sirven para comprender las relaciones entre características, clasificación y deriva. 

**Nota sobre los resultados numéricos:** he inspeccionado el notebook adjunto y no contiene resultados de ejecución guardados. Por tanto, las cifras concretas de las partes C y D deben comprobarse ejecutando el cuaderno con sus datasets. Los ejemplos numéricos que he utilizado para explicar esas partes son ilustrativos. Los resultados de la ampliación sintética que he indicado corresponden a la ejecución reproducible del código y a la simulación de deriva descrita. 

# **18. La metodología completa: cómo se desarrolla un proyecto de Machine Learning en ciberseguridad** 

Quiero terminar conectando todas las partes. 

El laboratorio puede parecer una colección de ejercicios independientes, pero en realidad sigue una metodología bastante próxima a la que utilizaríamos en un proyecto real. 

La podemos resumir en diez fases. 

|**Fase**|**Qué hacemos**|**Parte del**<br>**laboratorio**|
|---|---|---|
|1. Definición del<br>problema|Decidir qué queremos detectar.|Introducción y F|
|2. Recopilación de<br>datos|Obtener información relevante.|A|
|3. Etiquetado|Determinar qué ejemplos son<br>ataques y cuáles no.|A|
|4. Análisis exploratorio|Comprender distribución,<br>características y posibles problemas.|B|
|5. Selección de<br>características|Decidir qué información<br>proporcionamos al algoritmo.|C y D|
|6. Entrenamiento|Aprender relaciones entre<br>características y etiquetas.|C y D|
|7. Validación|Elegir los parámetros adecuados.|D|
|8. Evaluación|Comprobar el rendimiento sobre<br>datos desconocidos.|D y E|
|9. Optimización<br>operacional|Ajustar el detector según costes y<br>tasa base.|E y G|
|10. Monitorización y<br>actualización|Comprobar si el modelo sigue<br>funcionando correctamente.|Ampliación de<br>deriva|



Vamos a ver cómo se relacionan. 

### **Fase 1. Definir el problema** 

Primero debemos saber qué queremos resolver. 

Ejemplo: 

«Queremos identificar comportamientos compatibles con escaneos de puertos en una red corporativa». 

Esto determina qué información necesitamos. 

### **Fase 2. Recopilar datos** 

Necesitamos información relevante. 

En nuestro caso son registros de conexiones de red. 

En un entorno real podríamos utilizar: 

- Zeek. 

- Suricata. 

- NetFlow. 

- Firewall. 

- Telemetría de red. 

- Registros de autenticación. 

### **Fase 3. Etiquetar** 

Necesitamos conocer qué ejemplos son legítimos y cuáles maliciosos. 

Podemos utilizar investigaciones de incidentes, ejercicios controlados o datasets etiquetados. 

Sin etiquetas fiables, el entrenamiento supervisado pierde calidad. 

### **Fase 4. Explorar los datos** 

Comprobamos: 

- Distribución de clases. 

- Valores extremos. 

- Características. 

- Escalas. 

- Datos ausentes. 

- Correlaciones. 

- Posibles anomalías. 

Esto es fundamental para evitar entrenar modelos sobre datos defectuosos. 

### **Fase 5. Seleccionar características** 

Decidimos qué información recibirá el modelo. 

Por ejemplo: 

None X = df[[ "duration", "count", "serror_rate", "same_srv_rate" ]] 

Y definimos el objetivo: 

None y = df["is_attack"] 

### **Fase 6. Entrenar** 

Seleccionamos un algoritmo. 

Por ejemplo: 

None DecisionTreeClassifier() 

Le proporcionamos: 

None model.fit(X_train, y_train) 

El algoritmo aprende relaciones entre características y etiquetas. 

### **Fase 7. Validar** 

Comparamos diferentes configuraciones. 

Por ejemplo: 

- Profundidad del árbol. 

- Características utilizadas. 

- Parámetros del algoritmo. 

- Umbral de clasificación. 

Seleccionamos una configuración adecuada utilizando datos de validación. 

### **Fase 8. Evaluar** 

Comprobamos el rendimiento final sobre datos que no se han utilizado durante el entrenamiento ni la selección del modelo. 

Calculamos: 

- Accuracy. 

- Precision. 

- Recall. 

- FPR. 

- F1-score. 

Además, analizamos la matriz de confusión. 

### **Fase 9. Optimizar para producción** 

Aquí aparece una diferencia importante entre desarrollar un modelo y desplegar un detector. 

En un laboratorio podemos conseguir métricas elevadas. 

En producción tenemos que considerar: 

- Tasa base. 

- Número de alertas. 

- Capacidad del SOC. 

- Criticidad de los activos. 

- Coste de los falsos positivos. 

- Coste de los falsos negativos. 

Puede ser necesario modificar el umbral de decisión. 

### **Fase 10. Monitorizar y actualizar** 

Una vez desplegado, el trabajo no termina. 

Necesitamos comprobar: 

- Si cambian las características del tráfico. 

- Si aparecen nuevos ataques. 

- Si disminuye Recall. 

- Si aumenta la FPR. 

- Si cambian las necesidades de la organización. 

- Si necesitamos entrenar una nueva versión. 

Esto es especialmente importante en ciberseguridad porque los atacantes modifican sus comportamientos. 

# **19. Resumen final: los conceptos que deberías dominar después de esta sesión** 

Te dejo una última tabla que conecta los principales conceptos del laboratorio. 

|**Concepto**|**Qué debes entender**|
|---|---|
|Inteligencia<br>Artificial|Campo general de sistemas capaces de realizar tareas<br>inteligentes.|
|Machine Learning|Algoritmos que aprenden patrones a partir de datos.|
|Deep Learning|Machine Learning basado en redes neuronales profundas.|
|Dataset|Conjunto organizado de ejemplos.|
|Feature|Característica utilizada para realizar predicciones.|
|Label|Clasificación correcta que asociamos a cada ejemplo.|
|Supervised<br>Learning|Aprendizaje mediante ejemplos etiquetados.|
|Binary<br>Classification|Clasificación entre dos categorías.|
|Training|Proceso mediante el cual el modelo aprende.|
|Inference|Utilización del modelo para producir predicciones.|
|Decision Tree|Modelo que aprende decisiones mediante condiciones y<br>umbrales.|
|max_depth|Profundidad máxima de un árbol.|
|Gini|Medida de impureza utilizada para evaluar divisiones.|
|Accuracy|Proporción de predicciones correctas.|
|True Positive|Ataque correctamente detectado.|
|True Negative|Tráfico legítimo correctamente identificado.|



|False Positive|Tráfico legítimo clasificado como ataque.|
|---|---|
|False Negative|Ataque que no se ha detectado.|
|Precision|Proporción de alertas que realmente son ataques.|
|Recall|Proporción de ataques reales que detectamos.|
|TPR|Tasa de verdaderos positivos; equivalente a Recall.|
|FPR|Tasa de falsos positivos.|
|Base Rate|Frecuencia real de ataques antes de aplicar el detector.|
|Overfitting|El modelo aprende demasiado las particularidades del<br>entrenamiento y generaliza mal.|
|Generalization|Capacidad de aplicar lo aprendido a datos desconocidos.|
|Feature Scaling|Transformación de características para modificar sus<br>escalas.|
|Threshold|Umbral utilizado para tomar una decisión.|
|Logistic<br>Regression|Modelo que estima probabilidades de pertenencia a una<br>clase mediante una función logística.|
|Concept Drift|Cambio en la relación entre las características y el resultado<br>que queremos predecir.|
|Data Drift|Cambio en la distribución de las características de entrada.|



## **La idea más importante de toda la sesión** 

Quédate con este razonamiento: 

Imagina que mañana empiezas a desarrollar un detector de intrusiones para una empresa. 

No empezarías preguntándote qué algoritmo de Machine Learning utilizar. 

Empezarías preguntándote: 

1. ¿Qué comportamiento quiero detectar? 

2. ¿Qué información necesito para reconocerlo? 3. ¿De dónde obtendré esos datos? 

4. ¿Cómo sabré cuáles son maliciosos? 

5. ¿Qué características pueden ayudarme? 

6. ¿Qué algoritmo puede aprender las relaciones relevantes? 

7. ¿Cómo comprobaré que funciona con tráfico que no conoce? 

8. ¿Cuántas falsas alarmas generará? 

9. ¿Qué ataques puede dejar escapar? 

10. ¿Cómo sabré cuándo deja de funcionar correctamente? 

**Machine Learning es una herramienta dentro de un proceso de detección mucho más amplio. El éxito del proyecto depende tanto de los datos, las etiquetas, la metodología de evaluación y el contexto de seguridad como del algoritmo seleccionado.** 

