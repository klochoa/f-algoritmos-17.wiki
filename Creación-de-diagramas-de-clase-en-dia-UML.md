**Fecha:** _Miercoles, 11 de Octubre de 2017_

**Tema:** _Creación de diagramas de clase en dia-uml_

**Desarrollo:**

## **_¿Que es Dia?_**

* Dia es una aplicación informática de propósito general para la creación de diagramas
* Dia está diseñado como un sustituto de la aplicación comercial Visio de Microsoft. Se puede utilizar para dibujar diferentes tipos de diagramas. Actualmente se incluyen diagramas entidad-relación, diagramas UML, diagramas de flujo, diagramas de redes, diagramas de circuitos eléctricos, etc.
* El uso de herramientas como dia(editor de diagramas), permite realizar un diseño de la aplicación empleando UML, de manera que se puedan generar las clases del diagrama dibujado automáticamente. Así, el diagrama de clases UML no es sólo una ayuda al diseño de aplicaciones, sino que se convierte en un aportación interesante a la programación, lo cuál puede ser un incentivo a tener en cuenta.


![DIA](http://3.bp.blogspot.com/-wjLh9Je9uAo/VH9XbDFLDnI/AAAAAAAAEzc/XRRg_KGj6Bo/s1600/DIA_1.PNG)

## **_Diagrama de clases_**

Los diagramas de clases son diagramas de estructura estática que muestran las clases del sistema y sus interrelaciones (incluyendo herencia, agregación, asociación, etc.). Los diagramas de clase son el pilar básico del modelado con UML, siendo utilizados tanto para mostrar lo que el sistema puede hacer (análisis), como para mostrar cómo puede ser construido (diseño). El diagrama de clases de más alto nivel, será lógicamente un dibujo de los paquetes que componen el sistema. Las clases se documentan con una descripción de lo que hacen, sus métodos y sus atributos. Las relaciones entre clases se documentan con una descripción de su propósito, sus objetos que intervienen en la relación y su opcionalidad (cuando un objeto es opcional el que intervenga en una relación).

* Los objetos se representan como clases.
* Los atributos son los elementos mas pequeños del objeto (clase)
* Los metodos indican lo que el objeto (clase) puede hacer su funcionalidad.
* La relacion indica como es su dependencia con otros objetos.

![Ejemplo de diagrama de clase](http://i.imgur.com/DnklkMe.png)

## **_El diagrama de clase está compuesto de tres partes:_**


**1. Sección superior**    Contiene el nombre de la Clase                                                                      
**2. Sección media**  Contiene los atributos (o variables de instancia) que caracterizan a la Clase (pueden ser private, protected o public).                                                                                                          

   **2.1  Atributos:** son valores que corresponden a un objeto, como color, material, cantidad, ubicación. Generalmente se conoce como la información detallada del objeto. Ejemplo: el objeto es una puerta, sus propiedades o atributos serían: la marca, tamaño, color y peso 
                                                                                                      
*   **public (+, ):** Indica que el atributo será visible tanto dentro como fuera de la clase, es decir, es accesible desde todos lados. 

*  **private (-, ):** Indica que el atributo sólo será accesible desde dentro de la clase (sólo sus métodos lo pueden utilizar).                                                                                                   
*  **protected (#, ):** Indica que el atributo no será accesible desde fuera de la clase, pero si podrá ser accesado por métodos de la clase además de las subclases que se deriven (ver herencia).
                                     
**3. Sección inferior**  Contiene los métodos u operaciones, los cuales son la forma como interactúa el objeto con su entorno (dependiendo de la visibilidad: private, protected o public).                                                   

 **3.1  Atributos:**  Operaciones/Métodos: son aquellas actividades o verbos que se pueden realizar con o para este objeto, como por ejemplo abrir, cerrar, buscar, cancelar, confirmar, cargar. El nombre de una operación se escribe con minúsculas si consta de una sola palabra. Si el nombre contiene más de una palabra, cada palabra será unida a la anterior y comenzará con una letra mayúscula, a excepción de la primera palabra que comenzará en minúscula. Por ejemplo: abrirPuerta, cerrarPuerta, buscarPuerta, etc.

*   **public (+, ):** Indica que el método será visible tanto dentro como fuera de la clase, es decir, es accesible desde todos lados.                                                                                    
*   **private (-, ):** Indica que el método sólo será accesible desde dentro de la clase (sólo otros métodos de la clase lo pueden utilizar).                                                                                                     
*   **protected (#, ):** Indica que el método no será accesible desde fuera de la clase, pero si podrá ser accesado por métodos de la clase además de métodos de las subclases que se deriven (ver herencia).