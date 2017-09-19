### Bienvenido a la Wiki del proyecto IWVG.SwC.cijaraadrian 

Mejoras establecidas por clases

Point   | User | Decimal Collection 
------- | ------- | -------
 1 Duplicar los atributos x,y del punto | 2 Devolver el numero de caracteres que componen name + familyName. | 3 Quitar el ultimo elemento
	 	

	
Mejoras para Fraction |
------- |
4 Operacion multiplicacion de fraccion |	
5 Operacion dividir fracciones |
6 Obtener que fraccion es mayor|

***1 - Point***

   La clase dispone de 2 atributos : *X* e *Y* de tipo int
   Se desea realizar una operacion para duplicar el valor del punto, es decir , *X* * 2 , *Y* * 2
   El metodo no debe devolver ningun valor, únicamente duplicara el valor de los atributos de la clase.

***2 - User***

   Los atributos que necesitamos de esta clase son : *name* y *familyName*.
   Se desea obtener el numero de caracteres que componen los atributos, por ejemplo : 
      - *name* = 'Luis Miguel'
      - *familyName* = 'Rodriguez'
      - El resultado esperado del nuevo metodo sera 20 **(Los espacios son caracteres a contar)**

***3 - Decimal Collection***

   Dispone de un atributo **List<double>** llamado **collection**.
   Se desea poder eliminar el ultimo elemento de la lista.
   Para poder realizar esta tarea disponemos de metodos ya existentes como **Object.size()** y **Object.remove()** muy utiles.

# Fraccion

   Disponemos de 2 atributos **numerator** y **denominator**

***4 - Multiplicacion de fracciones***

  La operacion de multiplicacion de fracciones se puede hacer de varias formas, una de ellas es la siguiente.
  Dadas 2 fracciones, el resultado de multiplicarlas es : Numerador1 * Numerador2 partido de Denominador1 * Denominador2.
   Se esperan 2 parametros (fraccion1 , fraccion2) y que devuelva una fraccion resultado de multiplicar ambas.

![](http://www.estudiantes.info/matematicas/matematicas/imagenes/multiplicacion-fraccion.jpg)


***5 - Operacion dividir fracciones***

   Uno de los metodos para realizar la division entre dos fracciones es mutiplicar "en cruz"
   Se esperan 2 parametros de entrada (fraccion1 , fraccion2) y que devuelva un objeto fraccion con el valor de la operacion.

![](http://www.estudiantes.info/matematicas/matematicas/imagenes/division_fraccion.jpg)

***6 - Obtener la fraccion mayor***
   
   Basta con dividir el numerador entre el denominador de cada fraccion y comparar los resultados.
   Se esperan 2 parametros de entrada (fraccion1 , fraccion2) y que devuelva true si fraccion1 es mayor que fraccion2, false en caso contrario. 

  