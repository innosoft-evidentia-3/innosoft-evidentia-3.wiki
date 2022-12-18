# Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Galván López, Carmen](https://github.com/carmengl00) | 60 | 12 | YY | ZZ | 1 | Integrar un tablero Kanban 
[Gómez Gómez, Miguel Ángel](https://github.com/migueegomez7) | 60 | 12 | YY | ZZ | 1 | Integrar un tablero Kanban 
[Gómez Ramírez, Juan Carlos](https://github.com/juagomram) | 60 | 6 | YY | ZZ | 1 | Implementar un Dashboard para el profesor que le permita ver estadísticas de la instancia sobre los datos generados de esa jornada
[Martínez Martínez, Gonzalo](https://github.com/gonmarmar5) | 60 | 10 | 724 | 2 | 1 | Se propone implementar una herramienta de seguimiento de tiempo estilo Clockify, que permita crear una nueva tarea y empezar a correr el reloj, parar en cualquier momento y generar un informe 
[Parrilla Bascón, Pedro](https://github.com/pedparbas) | 60 | XX | YY | ZZ | 1 | Implementar un File Manager que permita ver todos los archivos de todas las evidencias subidos por un alumno 
[Vázquez Ortiz, Álvaro](https://github.com/alvvazort) | 60 | 13 | 724 | 2 | 1 | Se propone implementar una herramienta de seguimiento de tiempo estilo Clockify, que permita crear una nueva tarea y empezar a correr el reloj, parar en cualquier momento y generar un informe 
**TOTAL** | 360 | 53 | 1448 | 2 | 4 | Descripción breve 

# Resumen ejecutivo

El actual apartado, recogerá los aspectos realizados y los datos más relevantes sobre el proyecto.

El proyecto realizado consiste en realizar incrementos funcionales al proyecto base Evidentia, ofrecido en las opciones de la asignatura (Evolución y Gestión de la Configuración). Este consiste en un sistema diseñado para facilitar el seguimiento y trabajo en las jornadas Innosoft realizadas cada año por los alumnos. Ofreciendo posibilidades de crear instancias para cada jornada, y dentro de cada instancia los usuarios poder realizar evidencias, actas, convocatorias, revisar asistencias a conferencias y más funcionalidades entre todas las posibles que ofrece el sistema. Para la elección de incrementos a desarrollar, se realizó una reunión inicial del equipo en las que se decidieron que incrementos se deseaban realizar.

Después de esa reunión se acordaron distintos incrementos para el sistema, se contempló el caso en el que los integrantes del equipo podrían seleccionar otros incrementos en caso de que fueran necesarios para poder completar con los mínimos que se esperaban por cada integrante. 
Los incrementos resumidamente consisten en:

* Tablero Kanban consiste en la funcionalidad de una creación de un tablero para la asignación de tareas dentro de un mismo comité. Para ello se ha implementado la funcionalidad de la siguiente manera. Un coordinador es el único que puede crear tableros kanban y asignarlos a un comité. Además se podrán crear issues para esos tableros y poder moverlas de columna. El coordinador hace seguimiento de esas tareas, y el alumno al cerrar la issue se convertirá en evidencia automáticamente.

* File Manager consiste en cuatro apartados distintos:
Primeramente, en las secciones de la aplicación donde se detallan las evidencias, los archivos asociados aparecerán agrupados por extensión o tipo de archivo. Segundo, siendo profesor, se podrá ver en la lista de alumnos la cuota de espacio en disco ocupada por alumno. Tercero, como profesor se podrán ver todos los archivos que un alumno tiene adjuntados a sus evidencias y por último, se podrá “verificar” un archivo, liberando el espacio de disco dedicado al mismo.
* Time Tracker es una feature de la aplicación Evidentia que te permite hacer un seguimiento del tiempo que estés empleando en realizar las diferentes tareas relacionadas con InnoSoft. El sistema cuenta con un cronómetro para medir el tiempo que estés trabajando de manera persistente, es decir, si sales de la página y vuelves, este seguirá contando el tiempo. Además se han añadido diversas funcionalidades que facilitan su uso, permite opciones de edición, borrado y la exportación de la lista de tus tareas con diferentes formatos.
* Dashboard del Profesor consiste en una vista dedicada para el profesor, en la cual se le proporcionará estadísticas acerca de varias métricas sobre la instancia en la que se encuentre. Tales métricas serán sobre las jornadas de la instancia creada, medias de evidencias, archivos y horas totales, además de estadísticas sobre cada comité. Todo esto se realiza con la visión de que el profesor pueda tener más información y pueda mejorar,organizar o gestionar aspectos de las jornadas de una manera más óptima y fácil.

