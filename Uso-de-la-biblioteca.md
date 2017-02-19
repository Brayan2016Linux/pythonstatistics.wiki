# Funciones principales:

La versión 1.0 actualmente está diseñada para trabajar desde consola o de un gui construido en java, se espera que la versión final también trabaje bajo Android java nativo.

El primer paso es importar las librerías correspondientes:

`import statistics`

_Ejemplo 1:_ Lista de datos ordenada:

`print("Lista valores ordenada:")`

`myValuesOrdered = []`

`myValuesOrdered = statistics.orderedValues(myValues)`

`print(myValuesOrdered)`


_Ejemplo 2:_ Lista de cuartiles:
        
 `myQuartiles = statistics.quartile(myValues)`

 `print("Los cuartiles son :")`

 `print(myQuartiles)`


_Ejemplo 3:_ Cálculo de percentiles
        
 `print("Percentil Académico 75%: ")`

 `myPercentileAc25 = statistics.PercentileR6(myValues, 75);`

 `print("El percentil 75: ", myPercentileAc25);`


_Ejemplo 4:_ Cálculo de las frecuencia absoluta de una variable

`import frequency`

* _Cuantitativa:_

`newValues3 = [<values>]`

`linfC = []`

`lsufC = []`

`frequency1 = []`

`linfC = frequency.inferiorLimitClass(newValues3, 6)`

`lsupC = frequency.superiorLimitClass(newValues3, 6)`

`frequency1 = frequency.quantitativeVariableFrequency(newValues3, 6)`

* _Cualitativa:_

`newValues4 = [<values>]`

`categories = []`

`frequency2 = []`

`categories = frequency.qualitativeVariableClass(newValues4);`

`frequency2 = frequency.qualitativeVariableFrequency(newValues4);`