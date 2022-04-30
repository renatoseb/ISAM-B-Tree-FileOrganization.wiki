Para el desarrollo del proyecto se utilizó el lenguaje de programación C++ y la librería Qt para la creación de interfaces. Las técnicas de organización que se implementaron fueron Indexed Sequential Access Method (ISAM) y B+ Tree, a continuación se explicarán los conceptos de estas y como fueron desarrolladas.

# Técnicas aplicadas
## Indexed Sequential Access Method (ISAM)
ISAM es una técnica de organización de archivos creada por IBM con la intención de disminuir el tiempo de acceso a la data. La data es manejada en forma de records de tamaño fijo y usualmente es mantenida de manera ordenada o parcialmente ordenada dentro de los archivos. Esta técnica está basada en la utilización de indices, los cuales almacenan punteros a los diferentes records existentes y pueden ser implementados de multiples formas, sin embargo en todos los casos se deben mantener ordenados con respecto a un campo elegido de la data. La caracteristica principal de ISAM es que mantiene un indice de un tamaño lo suficientemente pequeño como para poder ser utilizado en la memoria principal y realizar operaciones mucho más efectivas.

La implementación que se dió en este proyecto fue la de un ISAM con indice sparse. Los indices sparse tienen la particularidad de mantener una tupla de [key, dirección] por cada bucket o page de la data, de esta forma para acceder a un registro se debe buscar este dentro de la página respectiva. Esta manera de implementar permite un acceso medianamente rápido, ya que las busquedas se realizan mediante un binary search dentro del indice y de manera secuencial dentro de la página de datos. Sin embargo la cantidad de espacio que ocupa el indice en la memoria principal es lo suficientemente pequeño como para caber en un buffer de memoria, a comparación de una implementación de indice denso donde el indice mantiene un tamaño mucho mayor.

## Funciones principales
### Insert
![image](https://user-images.githubusercontent.com/23323891/166123514-2dd9955c-9e06-4348-9cc2-eac804d3519f.png)
Para la inserción de datos primero se debe realizar una busqueda en el indice del key perteneciente al record que se quiere añadir. Después de asignarle una Page y cargarla a la memoria principal se hacen dos verificaciones. Si la página está llena se debe verificar que el indice no esté lleno, si no está lleno se partirá la página de datos por la mitad y se agregará al indice, en caso el indice esté lleno se tendrá que crear una nueva página y crear un overflow al momento de insertar el registro. En caso la página no esté llena solo se tendrá que agregar el registro de manera ordenada a la página.

### Delete
En el caso del Delete, se debe buscar la página de datos con respecto a una key. Luego de encontrar la página se hace una busqueda secuencial dentro de la página para encontrar el registro específico, si es encontrado se borrará el registro de manera lógica dentro de la estructura del page almacenada en la memoria principal y finalmente se sobreescribirá el bloque de data en el archivo físico. En caso no se encuentre el registro el programa mostrará una exception que dirá "Key value not found".

### Search
La busqueda de records se implementó como se ha estado mencionando anteriormente. Primero se realiza una busqueda binaria dentro del indice que está cargado en la memoria principal para encontrar el Page o Bucket correspondiente a la key del record que se está buscando. Luego con la página ya subida a la memoria principal se realiza una busqueda secuencial para encontrar el registro. De no ser encontrado se mostrará una exception que dirá "Key value not found".

### Search in range
Este tipo de busqueda es un poco más compleja a la de una busqueda singular. Tiene como entradas dos keys, una para mostrar el inicio y ota el final del rango que se está solicitando. El primer paso es conseguir las posiciones de las entradas en el indice de la página perteneciente a las key de entrada. Como segundo paso, dentro de un bucle, se buscan todos los records que coinsidan con el rango de keys que se solicitan y se almacenan en un vector que eventualmente es utilizado como output.

## B+ Tree


## Funciones Principales
### Insert


### Delete


# Simulación de transacciones

