# ¿Que es la recursividad?
La recursividad (recursión) es aquella propiedad que posee un método por la cual puede llamarse a sí mismo. Aunque se puede utilizar la recursividad como una alternativa a la iteración, una solución recursiva es, normalmente, menos eficiente en términos de tiempo de computadora que una solución iterativa, debido a las operaciones auxiliares que llevan consigo las invocaciones suplementarias a los métodos

Un método recursivo puede llamar a otro método, que a su vez puede hacer una llamada de vuelta al método recursivo. A dicho proceso se le conoce como llamada recursiva indirecta o recursividad indirecta. Por ejemplo, el método A llama al método B, que hace una llamada de vuelta al método A. Esto se sigue considerando como recursividad, debido a que la segunda llamada al método A se realiza mientras la primera sigue activa; es decir, la primera llamada al método A no ha terminado todavía de ejecutarse (debido a que está esperando que el método B le devuelva un resultado) y no ha regresado al método original que llamó al método A

## Recursividad Directa

Se le llama caso de recursividad directa, cuando el programa o subprograma se llama directamente a sí mismo. Por ejemplo como se muestra en la siguiente figura, la cual representa un programa y en alguna parte de él aparece una llamada a sí mismo. Ejemplo de un método recursivo directo:

Programa que calcula e imprime el factorial del numero 5. 

      public class CalculoFactorial {
         public int factorial(int numero) {
             if ( numero <= 1 ) return 1; 
             else return numero * factorial( numero - 1 )
         } 
      } 
       public class PruebaFactorial { 
           public static void main( String args[] ) {
              CalculoFactorial calculoFactorial = new CalculoFactorial(); 
              System.out.printf(“5! = “+calculoFactorial.factorial(5)); 
           } 
       } 
     Impresión: 
     5! = 120 

## Recursividad Indirecta

Se le conoce a recursividad indirecta, cuando el subprograma llama a otro, y éste, en algún momento, llama nuevamente al primero. Por ejemplo, la siguiente figura muestra como el subprograma P llama al subprograma Q y éste, a su vez, invoca al primero; es decir, el control regresa a P Ejemplo de un método recursivo indirecto

Programa que calcula e imprime los 10 primeros Fibonacci 

         public class CalculoFibonacci { 

               public int fibonacci(int numero) { 
                   if ((numero == 0 ) || (numero == 1) )
                      return numero; 
                   else 
                      return fibonacci(numero - 1) + fibonacci(numero - 2); 
               }

                public void mostrarFibonacci() { 
                    for (int contador = 0; contador <= 10; contador++) 
                      System.out.printf( "Fibonacci de %d es: %dn", contador, fibonacci( contador) );
                } 
          }
 


          public class PruebaFibonacci { 
                public static void main(String args[]) {
                    CalculoFibonacci calculoFibonacci = new CalculoFibonacci(); 
                    calculoFibonacci.mostrarFibonacci(); 
                }
           } 

 Impresión:

 Fibonacci de 0 es: 0 

 Fibonacci de 1 es: 1 

 Fibonacci de 2 es: 1 

 Fibonacci de 3 es: 2 

 Fibonacci de 4 es: 3 

 Fibonacci de 5 es: 5

 Fibonacci de 6 es: 8

 Fibonacci de 7 es: 13

 Fibonacci de 8 es: 21 

 Fibonacci de 9 es: 34

 Fibonacci de 10 es: 55 

## Concluciones
El uso de la recursión permite a los programadores especificar soluciones naturales, sencillas, que serían, en caso contrario, difíciles de resolver. 

## Bibliografia
* https://es.slideshare.net/DigitalXlien/recursividad-en-poo-java
* https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_Java/Funciones_recursivas
* http://www.tutorialesprogramacionya.com/javaya/detalleconcepto.php?codigo=123&punto=&inicio=