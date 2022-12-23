#### 2022-ISO2-C04-ET.01


# Explicación del programa
La clase Bisiesto define una clase que representa una fecha y tiene métodos para verificar si un año es bisiesto.

El constructor Bisiesto(int dia, int mes, int anio) recibe tres parámetros: el día, el mes y el año de la fecha. Además, este constructor lanza una excepción de tipo NumeroFueraDeRangoException si alguno de los parámetros no está dentro del rango permitido (por ejemplo, si el día es menor que 1 o mayor que 31).


![ECLIPSE - p1 1 1_src_main_java_C04_C04_ISO2_ET01_Bisiesto java - Eclipse IDE 23_12_2022 17_06_59 (2)](https://user-images.githubusercontent.com/115927285/209366393-9550bd4d-6400-4c0c-b117-a70dbdbabb1f.png)

Los métodos getDia(), getMes() y getAnio() son getters que permiten acceder al valor de las variables de instancia dia, mes y anio, respectivamente.

Los métodos setDia(int dia), setMes(int mes) y setAnio(int anio) son setters que permiten modificar el valor de las variables de instancia dia, mes y anio, respectivamente. Además, estos métodos lanzan una excepción de tipo NumeroFueraDeRangoException si el valor proporcionado no está dentro del rango permitido.

![ECLIPSE - p1 1 1_src_main_java_C04_C04_ISO2_ET01_Bisiesto java - Eclipse IDE 23_12_2022 17_11_45 (2)](https://user-images.githubusercontent.com/115927285/209365677-308ae690-9538-4198-bcc1-60a78a05e2ea.png)

Por último, el método bisiesto(int anio) verifica si un año es bisiesto. Un año es bisiesto si es divisible por 4 (es decir, si el resto de la división del año entre 4 es 0), excepto si es divisible por 100 (en cuyo caso no es bisiesto) a menos que también sea divisible por 400 (en cuyo caso sí es bisiesto). Este método también lanza una excepción de tipo NumeroFueraDeRangoException si el valor del año es negativo. Si el año es bisiesto, el método devuelve true, de lo contrario devuelve false.

![ECLIPSE - p1 1 1_src_main_java_C04_C04_ISO2_ET01_Bisiesto java - Eclipse IDE 23_12_2022 17_15_07 (2)](https://user-images.githubusercontent.com/115927285/209366063-52e73b02-12c6-441d-bf81-15746e92dae7.png)

Tambien hemos creado una clase que contiene una excepción, *"NumeroFueraDeRangoException"*, la cual podemos ver en la siguiente imagen.
![image](https://user-images.githubusercontent.com/114807919/209401824-c6c01c91-744d-4402-951c-2a317b0def07.png)



----- 

# Pruebas mediante JUnit

Mediante las pruebas unitarias realizadas hemos obtenido una cobertura del **81.4%**, como bien vemos en la segunda foto. La primera foto, nos indica la correcta ejecución mediante JUnit.

![image](https://user-images.githubusercontent.com/114807919/209358871-4de83843-d2de-40b0-8684-fe1df82aef00.png)

![image](https://user-images.githubusercontent.com/114807919/209359323-e2fb760a-8cdc-4b16-8d0f-cfea83d49e98.png)

--------

# JaCoCo
A continuación, les detallaremos la cobertura obtenida en la siguiente foto, la cual nos indica *Missed Instructions* con una cobertura del **82%** y *Missed Branches* con una cobertura de **61%** 

![image](https://user-images.githubusercontent.com/114807919/209360160-70c49b9f-c474-4f8c-8a2d-ef9c6cb9af09.png)

-------- 

# Información Adicional
También, con JUnit podemos ver el numero de test que han sido ejecutados, con que tanto por ciento han sido correcta la ejecución y el tiempo que ha tardado en llevar a cabo esas pruebas. En nuestro caso ha tenido un éxito del **100%** y ha tardado **0.006**, además de 0 errores, 0 fallos y 0 saltos.
![image](https://user-images.githubusercontent.com/114807919/209360714-2973bd08-2177-4bbc-b418-cd0ea098ba1c.png)



