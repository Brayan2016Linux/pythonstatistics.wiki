# Funciones incluidas en la librería

**Análisis de variables cuantitativas:**

El análisis de variables cuantitativas posee las siguientes funciones, tanto descriptivo como estudio de medidas de tendencia central, de posición y relación.

* **ordered_values**: devuelve una lista ordenada de datos en forma ascendente
* **percentile_R6**: o percentil académico, normalmente utilizado en los cursos de estadística básica.
* **percentile_R7**: utilizado en las hojas de cáculo como Excel y Calc.
* **percentile_R8**: utilizado en programas como Maple-7.
* **aritmethic_mean**: Calcula la media aritmética.
* **sum_of_square_value**: Calcula la suma de los valores cuadrados de los datos ingresados.
* **weighted_mean**: Calcula la media ponderada dado los datos de la muestra y la matriz de pesos.
* **min_value**: Calcula el valor mínimo del conjunto de datos.
* **max_value**: Calcula el valor máximo del conjunto de datos.
* **first_quartile**: Calcula el valor del primer cuartil.
* **second_quartile**: Calcula el valor del segundo cuartil.
* **third_quartile**: Calcula el valor del cuarto cuartil.
* **quartile**: Devuelve una lista con los valores de los 4 cuartiles.
* **data_range**: Calcula el recorrido de todos los datos.
* **median_value**: devuelve el valor de la mediana, es equivalente al segundo cuartil.
* **standard_desviation_sigma**: devuelve el valor de la desviación estándar para una distribución.
* **standard_desviation_normal**: devuelve el valor de la desviación estándar para una muestra.
* **variance_desviation_sigma**: devuelve el valor de la variancia para una distribución.
* **variance_desviation_normal**: devuelve el valor de la variancia para una muestra.
* **variation_coefficient_sigma**: devuelve el valor del coeficiente de variación para una distribución.
* **variation_coefficient_normal**: devuelve el valor del coeficiente de variación para una muestra.
* **normalized_value**: devuelve el valor normal (x - promedio) / desviación estándar
* **normalized_list_of_data**: devuelve una lista con los valores normalizados conociendo media y desviación estándar
* **normalized_list_T_Studend**: devuelve la lista normalizada utilizando los valores de la muestra.

**Coeficiente de Pearson:**

Medida de relación entre dos variables cuantitativas.

* **covariance_XY**: devuelve la covariancia de dos variables cuantitativas.
* **pearson_sigma_XY**: devuelve el valor del coeficiente de Pearson para una distribución de dos variables cuantitativas.
* **pearson_normal_XY**: devuelve el valor del coeficiente de Pearson para una muestra de dos variables cuantitativas.
* **sum_value_XY**: devuelve la suma de los productos de dos variables cuantitativas.

**Valores de Frecuencia:**

La frecuencia es el número de veces que un dato se repite ya sea dentro de un intervalo de clase para las variables cuantitativas como en una categoría para las variables cualitativas, por lo tanto la librería debe devolver los elementos necesarios para confeccionar tablas de diferente tipo según la naturaleza de las variables.

* **inferior_limit_class_value**: devuelve los límites inferiores de un intervalo de clase.
* **superior_limit_class_value**: devuelve los límites superiores de un intervalo de clase.
* **quantitative_frequency**: devuelve los valores de la frecuencia para cada intervalo de clase.
* **class_range**: calcula la amplitud de cada intervalo de clase, cuando el usuario ingresa el número de clases deseada.
* **qualitative_classes**: devuelve las categorías que se utilizarán para clasificar las observaciones de las variables cualitativas.
* **qualitative_frequency**: devuelve la frecuencia de cada una de las categorías de las variables cualitativas.
* **number_of_values**: devuelve en número de datos de un vector o lista.
* **number_of_rows**: devuelve en número de filas de una matriz de contingencia.
* **number_of_column**: devuelve el núemro de columnas de una matriz de contingencia.
* **contingency_frequency_matrix**: devuelve las entradas de una tabla de contingencia en forma de matriz.
* **sum_of_rows_contingency_matrix**: devuelve una lista con la suma de cada fila de la matriz de la tabla contingencia.
* **sum_of_columns_contingency_matrix**: devuelve una lista con la suma de cada columna de la matriz de la tabla contingencia.
* **square_chi_index_contingency_matrix**: devuelve la matriz de índices de asociación del coeficiente de chi-cuadrado de dos conjuntos de variables cualitativas.
* **square_chi_idx_contingency**: devuelve índice del coeficiente de chi-cuadrado de dos conjuntos de variables cualitativas.
* **pearson_coefficient_of_contingency**: devuelve el coeficiente de Pearson de dos conjuntos de variables cualitativas.
* **chuprov_coefficient_of_contingency**: devuelve el coeficiente de Chuprov de dos conjuntos de variables cualitativas.