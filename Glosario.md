### Conceptos clave dentro del Machine Learning
Para una mejor experiencia, en necesario entender algunos conceptos clave: 

#### Hiperparámetros en Random Forest

Un **hiperparámetro** es un valor que configuras antes de entrenar el modelo, y controla cómo funciona internamente el algoritmo. A diferencia de los **parámetros** (como los pesos aprendidos por un modelo), los hiperparámetros no se ajustan automáticamente durante el entrenamiento, sino que los eliges tú.

En **Random Forest**, algunos de los hiperparámetros más importantes son: 

1. `n_estimators`: Número de árboles en el bosque.
* Más árboles generalmente mejoran la precisión, pero aumentan el tiempo de entrenamiento.

2. `max_depth`: Profundidad máxima de cada árbol.
* Un árbol demasiado profundo puede sobreajustar los datos (overfitting).

3. `min_samples_split`: Número mínimo de muestras necesarias para dividir un nodo.
* Controla qué tan pronto el árbol deja de dividirse.

4. `min_samples_leaf`: Número mínimo de muestras necesarias en una hoja final.
* Reduce la fragmentación de los datos.

5. `max_features`: Número máximo de características consideradas al dividir un nodo.
* Limitar este valor puede hacer el modelo más rápido y prevenir sobreajuste. 


#### GridSearchCV 

**GridSearch** es una técnica para probar combinaciones de hiperparámetros de manera exhaustiva. Básicamente:  

* Tú defines un conjunto de valores posibles para cada hiperparámetro. 
* GridSearch prueba todas las combinaciones posibles de estos valores. 
* Evalúa cada combinación usando validación cruzada (cross-validation). 
* Devuelve la combinación que produce el mejor resultado. 
Ejemplo: Si tienes dos hiperparámetros (`n_estimators` con valores `[10, 50]` y `max_depth` con valores `[5, 10]`), GridSearch probaría estas combinaciones: 

`n_estimators=10, max_depth=5` 
`n_estimators=10, max_depth=10` 
`n_estimators=50, max_depth=5` 
`n_estimators=50, max_depth=10`   

**Ventaja**: Garantiza encontrar la mejor combinación en el espacio definido.  
**Desventaja**: Es computacionalmente costoso si hay muchas combinaciones.  
_Consejo_: Úsalo cuando tengas pocos hiperparámetros o valores posibles. _(ej., `[10, 50]` para `n_estimators`)_.

#### RandomizedSearchCV 
**RandomizedSearch** es una alternativa más eficiente a GridSearch. En lugar de probar todas las combinaciones posibles, selecciona un número aleatorio de combinaciones del espacio definido y las evalúa. 

Cómo funciona: 
* Tú defines un rango de valores posibles para cada hiperparámetro. 
* Especificas cuántas combinaciones aleatorias quieres probar. 
* RandomizedSearch selecciona combinaciones al azar y evalúa su rendimiento. 

**Ventaja**: Mucho más rápido que GridSearch, especialmente en problemas grandes.  
**Desventaja**: No garantiza encontrar la mejor combinación.  
_Consejo_: Úsalo cuando tengas muchos hiperparámetros y rangos amplios de valores.  

### Accuracy  
**Accuracy (Presición)** es una métrica que mide qué tan bien el modelo clasifica correctamente los datos de prueba. Específicamente, calcula el porcentaje de predicciones correctas frente al total de predicciones hechas.  
Su formula es la siguiente:  
`Precisión = Total de predicciones / Número de predicciones correctas `  

### Scoring  
En **GridSearchCV** define la métrica de clasificación que se utilizará para evaluar cada combinación de _hiperparámetros_ durante la búsqueda.  
> Propósito:  
> Comparar modelos entrenados con diferentes hiperparámetros.  
> Determinar qué combinación produce el mejor rendimiento según la métrica seleccionada.  

Algunas métricas más comunes para clasificación:  
1. **accuracy (Precisión)**: Porcentaje de predicciones correctas (default).
2. **precision**: Qué tan bien el modelo predice instancias positivas sin equivocarse.
3. **recall**: Qué porcentaje de las instancias positivas totales fueron correctamente predichas.
4. **f1**: Promedio armónico de precisión y recall.
5. **roc_auc**: Área bajo la curva ROC (útil para problemas desbalanceados).  

### cv en GridSearchCV  
**cv (Cross Validation)** indica el número de divisiones para la validación cruzada.  
Es una técnica para evaluar el modelo dividiendo los datos de entrenamiento en varias particiones (folds):  
1. Divide los datos en cv subconjuntos (folds).
2. Entrena el modelo en cv-1 subconjuntos y lo valida en el fold restante.
3. Repite este proceso cv veces, alternando los folds usados para validación.
4. Calcula un promedio de las métricas de validación para estimar el rendimiento del modelo.
