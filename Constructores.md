Fecha: Miercoles, 11 de Octubre de 2017

Tema: Creación de diagramas de clase en dia-uml

Desarrollo:

# ¿Que son los constructores?

Los constructores de una clase son fragmentos de código que sirven para inicializar un objeto a un estado determinado. Una clase puede carecer de constructor, pero esto no es lo más habitual. Normalmente todas nuestras clases llevarán constructor. En un constructor es frecuente usar un esquema de este tipo:

    public MismoNombreQueLaClase (tipo parámetro1, tipo parámetro2 …, tipo parámetro n ) {
            campo1 = valor o parámetro;
            campo2 = valor o parámetro;
            .
            .
            .
            campo n = valor o parámetro;
     }
***

## Un constructor puede:

  *  Carecer de parámetros: que no sea necesario pasarle un parámetro o varios al objeto para inicializarse. Un constructor sin parámetros se denomina “constructor general”.

 *  Carecer de contenido. Por ejemplo, public Taxi () { } podría ser un constructor, vacío. En general un constructor no estará vacío, pero en algunos casos particulares puede estarlo. Si el constructor carece de contenido los campos se inicializan con valor nulo o, si son tipos definidos en otra clase, como se haya definido en el constructor de la otra clase. Excepto en casos controlados, evitaremos que existan constructores vacíos.

## Características de los Constructores
1. Un constructor, tiene el mismo nombre de la clase a la cual pertenece.
2. No puede ser Heredado.
3. No retorna ningún valor (Ni void), por lo cual no debe especificarse ningún tipo de dato.
4. Debe declararse como public, sólo en casos realmente extraordinarios será de otro tipo.

# Funcionamiento del constructor Java

Cuando se crea un objeto en java se realiza las siguientes operaciones de forma automática:
* Se asigna memoria para el objeto.
* Se inicializa los atributos de estos objetos con los valores predeterminados por el sistema.
* Se llama al constructor de la clase que puede ser uno entre varios.

# Tipos de Constructores

## CONSTRUCTOR POR DEFECTO (NO-ARGS)
Se refiere a que si una clase no declara ningún constructor, Java incorpora un constructor por defecto (denominado constructor no-args) que no recibe ningún argumento y no hace nada.
Ejemplo:Un constructor por defecto, para la clase SSuma quedaría así:public SSuma() {}

![const.](http://3.bp.blogspot.com/-mOFiCDa8z-A/Up4NojyiBOI/AAAAAAAAA5k/Yb2uUb8dRDw/s1600/00.jpg) 
       
## CONSTRUCTOR DE COPIA
Estos constructores sólo tienen un argumento, que es una referencia a un objeto de su misma clase. En general, los constructores copia tienen la siguiente forma para sus prototipos:
tipo_clase::tipo_clase(const tipo_clase &obj);

![n](http://4.bp.blogspot.com/-eEktedc_-aM/Up4QiaaZY2I/AAAAAAAAA6U/-Iu1jVi9k_w/s1600/02.jpg)

## CONSTRUCTOR COMÚN (PERSONALIZADO) 
El constructor común es aquel que recibe parámetros para asignarles valores iníciales a los datos, al crear la instancia, se usa parámetros para inicializar .

## Sobrecarga
Cuando en una clase, se definen un mismo método, con diferente número de parámetros, o bien con el mismo numero de parámetros pero diferenciándose en la definición, en la cual, al menos un parámetro sea de diferente tipo, cuando esto sucede, se dice que el método está sobrecargado.

![m](http://2.bp.blogspot.com/-xaoUpS5uC_s/Up4OhQOZG0I/AAAAAAAAA58/_8tnqtAJ9y4/s1600/01.jpg)

# Concluciones:
* Un constructor no se puede heredar.
* Los constructores no retornan ningun valor.
* Los constructores deben declararse como public, sólo en casos realmente extraordinarios será de otro tipo.



# Recomendaciones:
* El constructor debe llevar el mismo nombre de la clase a la cual pertenece.
* El generar un constructor suprime varias lineas de codigo.



# Bibliografia:
* https://www.aprenderaprogramar.com/index.php?option=com_content&view=article&id=496:como-crear-constructores-con-o-sin-parametros-inicializar-objetos-java-ejercicio-ejemplo-resuelto-cu00639b&catid=68&Itemid=188
* http://programandoenjava.over-blog.es/article-32829724.html.
* http://java-white-box.blogspot.com/2013/12/javaplayer-constructores-en-java-que-es.html.
* https://es.slideshare.net/ByronRuben/constructores-en-java.




