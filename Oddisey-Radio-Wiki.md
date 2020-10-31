# Bienvenido a la wiki de Oddisey Radio!

![RM](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.freepik.es%2Fvector-premium%2Freproductor-musica-pulso_3828393.htm&psig=AOvVaw0EJi7THDYBDROK8mzPMXle&ust=1604187300234000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCMCvgca93ewCFQAAAAAdAAAAABAD)

## Acerca de este proyecto:

Odissey Radio es una aplicación para visualizar metadata y reproducir canciones. Es una aplicación de escritorio
que consume un dataset de canciones.

## Planificación y Administración del Proyecto

Para la planificación y administración del proyecto se utiliza la herramienta de Azure DevOps, en ella se pueden vizualizar
los siguientes elementos:

* Lista de features e historias de usuario identificados de la especificación

* Distribución de historias de usuario por criticalidad

* Plan de iteraciones

* Descomposición de cada user story en tareas.

* Asignación de tareas a cada miembro del equipo.

> Para acceder al proyecto en Azure utilice este enlace: [Oddisey Radio - Azure DevOps](https://dev.azure.com/valentinaa0055/Oddisey%20Radio/_sprints/backlog/Oddisey%20Radio%20Team/Oddisey%20Radio/Sprint%201)

## Diagrama de clases

## Estructuras de datos desarrolladas
No se desarrollaron estructuras de datos, pero se utilizaron herramientas de c++ para guardar datos. Se utilizó principalmente <vector>, este para guardar varios tipos de datos. Una lista de canciones y una de artistas.

## Algoritmos desarrollados
En esta sección se encontrará con una breve descripción de los algoritmos desarrollados para el proyecto.

**readCSV():** Este algoritmo es el encargado de leer el csv en el programa, pero además tiene ciertas funciones esenciales, entre ellas se debe poder determinar en que línea del CSV esta, ya que para este algoritmo solo es importante el id de la canción y el nombre del artista. Si se encuentra en la primera columna se guarda el id de la canción en una variable auxiliar, y esta se pasa como parametro a la método **searchArtist()** junto con el nombre del artista cuando se encuentra en la segunda columna.

**searchArtist():** En este algoritmo se insertan los artistas de la metadata en una lista, aquí se válida la existencia de un primer objeto en la lista, si la lista se encuentra vacia se inserta el primer artista, si no se encuentra vacía, se verifica la existencia de el artista del parametro en la lista ya existente. Si el artista ya existe en la lista, no se inserta un nuevo artista, solo se relaciona el id de la canción de parametro al artista mediante una lista que este posee de canciones. Si es un nuevo artista se inserta este a la lista y se le relaciona su id de canción.


