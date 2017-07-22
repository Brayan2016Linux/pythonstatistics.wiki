# Funciones principales:

La versión 1.2 actualmente está diseñada para trabajar desde consola. Se espera integrar pronto con las librerías gráficas de Pŷthon para mostrar los datos en gráficos.

El primer paso es importar las librerías correspondientes:

`from statistics import descriptive_stat as stat`

_Ejemplo 1:_ Lista de datos ordenada:

`print("Lista valores ordenada:")`

`myValuesOrdered = []`

`myValuesOrdered = stat.ordered_values(myValues)`

`print(myValuesOrdered)`


_Ejemplo 2:_ Lista de cuartiles:
        
 `myQuartiles = stat.quartile(myValues)`

 `print("Los cuartiles son :")`

 `print(myQuartiles)`


_Ejemplo 3:_ Cálculo de percentiles
        
 `print("Percentil Académico 75%: ")`

 `myPercentileAc25 = stat.percentile_R6(myValues, 75);`

 `print("El percentil 75: ", myPercentileAc25);`


_Ejemplo 4:_ Cálculo de las frecuencia absoluta de una variable

`from statistics import frequency as freq`

* _Cuantitativa:_

`newValues3 = [<values>]`

`linfC = []`

`lsufC = []`

`frequency1 = []`

`linfC = freq.inferior_limit_class_value(newValues3, 6)`

`lsupC = freq.superior_limit_class-value(newValues3, 6)`

`frequency1 = freq.quantitative_frequency(newValues3, 6)`

* _Cualitativa:_

`newValues4 = [<values>]`

`categories = []`

`frequency2 = []`

`categories = freq.qualitative_classes(newValues4);`

`frequency2 = freq.qualitative_frequency(newValues4);`