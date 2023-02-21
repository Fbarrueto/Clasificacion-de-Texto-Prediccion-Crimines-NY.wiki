# _**Sentiment Analysis **_

A continuación se presenta un problema clásico en el análisis de texto: Extraer la polaridad
de sentimiento asociado a un texto.El objetivo general de esta prueba es alcanzar el mejor desempeño posible para clasificar si
un tweet tiene una polaridad positiva o negativa en cuanto al sentimiento que expresa.
Para medir el desempeño, se evaluará con un conjunto de datos del cuál no tendrán acceso.
De esta manera evitaremos que los modelos aprendan información sobre el conjunto de
validación


## **1. Entrenamiento de modelos:**
○ En base a los modelos vistos en clase, implemente por lo menos 5. Para cada
uno de ellos justifique la elección de hiper parámetros. Si implementa
búsqueda de grilla para cada uno de ellos, defina el rango de valores a tomar
en cada hiper parámetro.
○ Reporte el desempeño de cada modelo en las muestras de entrenamiento y
validación. Comente sobre la capacidad de generalización de cada uno de
ellos haciendo uso de los conceptos vistos en el curso.
5. Seleccione los 2 mejores modelos, serialicelos y envíalos a evaluación. Recuerde que
el modelo serializado debe ser posterior al fit, para poder ejecutar predict en los
nuevos datos.

# _**Crimines NY **_

En esta ocasión trabajaremos con datos públicos del departamento de policía de New York.
El dataset es llamado stop_and_frisk_data y contiene información sobre interrogaciones
y detenciones realizadas por el departamento de policía de NY en la vía pública. El
diccionario de atributos se encuentra en el archivo 2009 SQF File Spec.xls.
Para todo nuestro estudio utilizaremos los datos correspondientes al año 2009 como
conjunto de entrenamiento y los datos del 2010 como conjunto de pruebas. Hay que hacer
notar que los datos que estamos utilizando son un muestreo del de la cantidad de registros
reales que contiene el dataset, esta decisión fue tomada debido a los largos tiempos de
entrenamiento y procesamiento que requiere el volumen de datos reales.

1. Debe analizar de forma exploratoria los atributos. Reporte la cantidad de datos
perdidos y presente su esquema de recodificación. Tenga presente que lo que
observe en el análisis exploratorio debe guiar su proceso de ingeniería de atributos,
por lo que se le recomienda que piense en aspectos de las variables involucradas
que puedan afectar el proceso mencionado.
2. Reporte la probabilidad de que un individuo sea arrestado en uno de los cinco
barrios, condicional al género y a la raza. Concluya, ¿qué implicancias éticas tienen
algunas conclusiones de lo que observa?.
3. Entregue un modelo predictivo que prediga efectivamente si un determinado
procedimiento concluirá en un arresto o no. Para ello, guíate por los siguientes
lineamientos:
○ Entrene por lo menos 3 modelos que sean capaces de predecir si se
producirá un arresto o no. Una vez que encuentre un modelo satisfactorio,
reporte al menos dos métricas de desempeño.
○ Refine aquellos atributos relevantes con alguna estrategia que crea
conveniente y reporte por lo menos 5 atributos relevantes para realizar la
predicción.
4. Genere al menos cinco modelos predictivos que permitan determinar si el
procedimiento policial concluirá en alguna acción violenta.
○ Para ello, debe generar un nuevo atributo como vector objetivo que indique
cuándo hubo violencia o no. Éste debe ser creado a partir de atributos
existentes que indiquen el tipo de violencia.
5. Seleccione los 2 mejores modelos, serialicelos y envíalos a evaluación. Recuerde que
el modelo serializado debe ser posterior al fit, para poder ejecutar predict en los
nuevos datos.



