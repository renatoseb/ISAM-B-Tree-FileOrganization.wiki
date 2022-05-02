# Introducción
Esta es la Wiki diseñada para el Proyecto 1 del curso [CS2702] Base de datos II de la Universidad de Ingeniería y Tecnología. El profesor encargado del curso es Heider Sanchez Enriquez y los alumnos que desarrollaron el proyecto son Gonzalo Alfaro Caso, Renato Rodríguez, Pedro Domínguez y Eduardo Arróspide.

# Objetivo
El objetivo de este proyecto es aplicar los conocimientos formados durante las primeras cinco semanas de clase mediante la implementación de dos técnicas de organización de archivos con las principales operaciones de inserción, eliminación, búsqueda y búsqueda por rango. Además se realizará una comparación entre ambas técnicas y un simulador de transacciones concurrentes con hilos.

# Descripción de los datos
Para asegurar la funcionalidad del proyecto y realizar las comparaciones se recopilaron datos de la página web **XXX**. Los datos están relacionados a speedruns de diferentes videojuegos y los campos utilizados fueron los predefinidos, id, name, genres, platforms, runs y releaseDate. Se tiene un total de **XXX** de datos almacenados en un archivo csv que es posteriormente parseado para poder manejarlo con las diferentes técnicas implementadas.


# Resultados esperados
Los resultados que se esperan estan basados en la teoría vista en clases. El Indexed Sequential Access Method (ISAM) es una estructura de almacenamiento ideal para datos estáticos, donde no sea necesario un cambio constante dentro de los campos, ya que la data se maneja en forma de records con tamaño fijo que se encuentran parcialmente ordenados. Asimismo esta técnica es más eficáz que el B+ Tree con respecto a la cantidad de veces que es necesario acceder a la memoria secundaria, ya que mantiene un índice pequeño que puede ser mantenido en memoria principal. Otra ventaja que tiene ISAM es que puede ser utilizada en tablas de datos pequeñas, en cambio B+ Tree necesita de un mínimo para ser funcional. Sin embargo, la estructura B+ Tree es mejor que ISAM cuando se tratan con datos que incrementan en grandes cantidades y muy rápidamente, además de ser más eficaz para las búsquedas de rango y sorting. En la estructura B+ Tree, los nodos internos son índices que ayudarán para un acceso más eficiente a la información, almacenada en los nodos hoja que además se encuentran conectados del mismo modo que una Linked List.  

Es por todo esto que en los experimentos que se harán se espera tener una mucho mayor cantidad de accesos a la memoria secundaria por parte de la estructura B+ Tree con respecto a la implementación de ISAM.