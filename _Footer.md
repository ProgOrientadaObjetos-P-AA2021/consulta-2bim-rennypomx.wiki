# ¿Qué es una interfaz en java?
> Es una especie de plantilla para la construcción de clases. Normalmente una interfaz se compone de un conjunto de declaraciones 
> de cabeceras de métodos (sin implementar, de forma similar a un método abstracto) que especifican un protocolo de comportamiento 
> para una o varias clases. Además, una clase puede implementar una o varias interfaces: en ese caso, la clase debe proporcionar la
> declaración y definición de todos los métodos de cada una de las interfaces o bien declararse como clase abstract. Por otro lado, 
> una interfaz puede emplearse también para declarar constantes que luego puedan ser utilizadas por otras clases.

***

# ¿Como declaramos una interfaz en java?
> La declaración de una interfaz es similar a una clase, aunque emplea la palabra reservada interface en lugar de class y no incluye 
> ni la declaración de variables de instancia ni la implementación del cuerpo de los métodos (sólo las cabeceras). La sintaxis de 
> declaración de una interfaz es la siguiente:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-rennypomx/blob/main/01.PNG)

> Una interfaz declarada como public debe ser definida en un archivo con el mismo nombre de la interfaz y con extensión .java. Las cabeceras de los métodos declarados en el cuerpo de la interfaz se separan entre sí por caracteres de punto y coma y todos son declarados implícitamente como public y abstract (se pueden omitir). Por su parte, todas las constantes incluidas en una interfaz se declaran implícitamente como public, static y final (también se pueden omitir) y es necesario inicializarlas en la misma sentencia de declaración.
> Por ejemplo, la interfaz Modificacion declara la cabecera de un único método:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-rennypomx/blob/main/02.PNG)

> que se almacena en el archivo fuente Modificacion.java y que, al compilarse:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-rennypomx/blob/main/03.PNG)

> genera un archivo Modificacion.class. Al no corresponder a una clase que implementa un método main, este archivo no puede ejecutarse con el intérprete de Java.
> Segundo ejemplo: la interfaz constantes declara dos constantes reales con el siguiente código fuente:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-rennypomx/blob/main/04.PNG)

> que se almacena en el archivo fuente Constantes.java y que, al compilarse, genera un archivo Constantes.class
> Tercer ejemplo: la interfaz Numerico declara una constante real y dos cabeceras de métodos con el siguiente código fuente:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-rennypomx/blob/main/05.PNG)

***


# ¿Cómo implementar una interfaz en una clase en Java?
> Para declarar una clase que implemente una interfaz es necesario utilizar la palabra reservada implements en la cabecera de declaración de la clase. Las cabeceras de los métodos (identificador y número y tipo de parámetros) deben aparecer en la clase tal y como aparecen en la interfaz implementada. Por ejemplo, la clase Acumulador implementa la interfaz Modificacion y por lo tanto debe declarar un método incremento:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-rennypomx/blob/main/06.PNG)

> Esta cabecera con la palabra implements... implica la obligación de la clase Acumulador de definir el método incremento declarado en la interfaz Modificacion. El siguiente código muestra un ejemplo de uso de la clase Acumulador.

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-rennypomx/blob/main/07.PNG)

> La compilación y posterior ejecución del código anterior origina la siguiente salida por pantalla:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-rennypomx/blob/main/08.PNG)

> La clase Acumulador tendría también la posibilidad de utilizar directamente las constantes declaradas en la interfaz si las hubiera.

> Para poder emplear una constante declarada en una interfaz, las clases que no implementen esa interfaz deben anteponer el identificador de la interfaz al de la constante.

### BIBLIOGRAFIA:
https://www.arkaitzgarro.com/java/capitulo-18.html