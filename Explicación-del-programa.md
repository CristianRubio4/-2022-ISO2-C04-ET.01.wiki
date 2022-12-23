La clase Bisiesto define una clase que representa una fecha y tiene métodos para verificar si un año es bisiesto.

El constructor Bisiesto(int dia, int mes, int anio) recibe tres parámetros: el día, el mes y el año de la fecha. Además, este constructor lanza una excepción de tipo NumeroFueraDeRangoException si alguno de los parámetros no está dentro del rango permitido (por ejemplo, si el día es menor que 1 o mayor que 31).

Los métodos getDia(), getMes() y getAnio() son getters que permiten acceder al valor de las variables de instancia dia, mes y anio, respectivamente.

Los métodos setDia(int dia), setMes(int mes) y setAnio(int anio) son setters que permiten modificar el valor de las variables de instancia dia, mes y anio, respectivamente. Además, estos métodos lanzan una excepción de tipo NumeroFueraDeRangoException si el valor proporcionado no está dentro del rango permitido.

Por último, el método bisiesto(int anio) verifica si un año es bisiesto. Un año es bisiesto si es divisible por 4 (es decir, si el resto de la división del año entre 4 es 0), excepto si es divisible por 100 (en cuyo caso no es bisiesto) a menos que también sea divisible por 400 (en cuyo caso sí es bisiesto). Este método también lanza una excepción de tipo NumeroFueraDeRangoException si el valor del año es negativo. Si el año es bisiesto, el método devuelve true, de lo contrario devuelve false.