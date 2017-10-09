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

## **_Interacciones objeto / clase en los diagramas de clase_**

Las interacciones entre objetos y clases es una parte integral de los diagramas de clase.

Herencia

![Interacciones de objeto](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/uml/class-diagram/class-diagram-inheritance-175x279.PNG)

Herencia es cuando un objeto hijo asume todas las características de su objeto padre. Por ejemplo, si tenemos el objeto vehículo, un hijo de clase Coche heredaría todos los atributos (velocidad, número de pasajeros, combustible) y los métodos (moverse(), detenerse(), cambiardedirección()) del padre de clase además de los atributos específicos (tipodemodelo, # de puertas, fabricantedelcoche) y los métodos de su propia clase (Radio(), limpiaparabrisas(), AA/calefacción()). La herencia se muestra en un diagrama de clase usando una línea sólida con una flecha cerrada y hueca.

## **_Asociaciones bidireccionales_**

![Asociaciones](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/uml/class-diagram/class-diagram-bi-directional-association-689x182.PNG)

Las asociaciones bidireccionales son las asociaciones por defecto entre dos clases y están representadas por una línea recta entre dos clases. Ambas clases son conscientes la una de la otra y sus relaciones entre ellas. En el ejemplo anterior, la clase Coche y la clase ViajePorCarretera están interralacionadas. En un extremo de la línea el Coche toma la asociación de “CocheAsignado” con el valor de multiplicidad de 0... 1 lo que significa que cuando exista la instancia ViajePorCarretera, puede tener una instancia de Coche asociada con ella o no tener Coches asociados con ella. En este caso, una clase Caravana separada con una multiplicidad de 0... * es necesaria para demostrar que ViajePorCarretera podría tener múltiples instancias de Coches asociadas con ella. Dado que una instancia de Coche podría tener múltiples asociaciones de “ObtenerViajePorCarretera” – en otras palabras, un coche podría ir a múltiples viajes por carretera – el valor de la multiplicidad se establece en 0... *.

## **_Asociación unidireccional_**

![Unidireccional](https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/uml/class-diagram/class-diagram-unidirectional-association-600x184.PNG)

Una asociación unidireccional se dibuja como una línea continua con una punta de flecha abierta apuntando desde la clase de complicidad a la clase conocida. En este caso, en su viaje por carretera hacia Arizona podría correr hacia una trampa de velocidad donde una cámara de velocidad registra su actividad de conducción, pero no sabe sobre ella hasta que le llega la notificación por correo. No se dibuja en la imagen, pero en este caso el valor de la multiplicidad sería 0...* en función de la cantidad de veces que usted conduce por la cámara de velocidad.

# **_Conclusiones:_**

* Dia es una aplicación informática de propósito general para la creación de diagramas.
* Se puede utilizar para dibujar diferentes tipos de diagramas. Actualmente se incluyen diagramas entidad-relación, diagramas UML, diagramas de flujo, diagramas de redes, diagramas de circuitos eléctricos, etc.
* Un diagrama de clase es el corazón de UML. 
* Representa los propósitos fundamentales de UML porque separa los elementos de diseño de la codificación del sistema.
* UML ha sido establecido como un modelo estandarizado para describir un enfoque de programación orientado a objetos.
* El diagrama de clase está compuesto de tres partes:

   * Sección superior – Nombre de la clase – Esta sección siempre es necesaria sin importar si está hablando del clasificador o de un objeto
   * Sección media – Atributos de la clase – Los atributos describen las variables que describen las cualidades de la clase. Esto solamente es necesario al describir una instancia específica de una clase.
   * Sección inferior – Operaciones de la clase (métodos) – Mostrado en formato de lista, cada operación tiene su propia línea. Las operaciones describen cómo una clase puede interactuar con los datos.

# **_Recomendaciones:_**

* Para hacer un buen diagrama hay que tener en cuenta su division de secciones.
* Cada clase no pueden poseer el mismo nombre de una variable que ya tenga otra clase.
* Al trabajar con herencia tener en cuenta la jerarquia de clases objetos y metodos que las componen.

# **_Bibliogrfia:_**
* https://www.lucidchart.com/pages/es/diagrama-de-clase
* https://msdn.microsoft.com/es-es/library/dd409416.aspx
* https://es.slideshare.net/nedowwhaw/diagrama-de-clases-16208245
* https://prezi.com/mmmyqvhhueym/uml-diagramas-y-ejemplos-en-herramienta-dia/
* https://es.slideshare.net/jpbthames/diagramas-de-clases
* https://users.dcc.uchile.cl/~psalinas/uml/modelo.html
