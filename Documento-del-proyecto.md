# Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Galván López, Carmen](https://github.com/carmengl00) | 60 | 12 | 744 | 6 | 1 | Integrar un tablero Kanban 
[Gómez Gómez, Miguel Ángel](https://github.com/migueegomez7) | 60 | 12 | 744 | 6 | 1 | Integrar un tablero Kanban 
[Gómez Ramírez, Juan Carlos](https://github.com/juagomram) | 60 | 6 | 491 | 5 | 1 | Implementar un Dashboard para el profesor que le permita ver estadísticas de la instancia sobre los datos generados de esa jornada
[Martínez Martínez, Gonzalo](https://github.com/gonmarmar5) | 60 | 10 | 724 | 6 | 1 | Se propone implementar una herramienta de seguimiento de tiempo estilo Clockify, que permita crear una nueva tarea y empezar a correr el reloj, parar en cualquier momento y generar un informe 
[Parrilla Bascón, Pedro](https://github.com/pedparbas) | 60 | 9 | 488 | 5 | 1 | Implementar un File Manager que permita ver todos los archivos de todas las evidencias subidos por un alumno. Permitir a un profesor verificar las pruebas de las evidencias para liberar cuota de disco ocupada por el alumno.
[Vázquez Ortiz, Álvaro](https://github.com/alvvazort) | 60 | 13 | 724 | 6 | 1 | Se propone implementar una herramienta de seguimiento de tiempo estilo Clockify, que permita crear una nueva tarea y empezar a correr el reloj, parar en cualquier momento y generar un informe 
**TOTAL** | 360 | 62 | 3895 | 30 | 4 |  

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
* Horas: número de horas empleadas en el proyecto
* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto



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

# Descripción del sistema

A continuación se explicará el sistema desarrollado. Desde un punto de vista arquitectónico seguimos el patrón que estaba definido en el proyecto principal, el patrón Modelo Vista Controlador (MVC), lo cual ha tenido varias ventajas. En primer lugar al ser un proyecto tan grande ya hecho al que enfrentarnos, y no tener conocimiento suficiente sobre el lenguaje, utilizar este patrón que ya conocemos muy bien nos ha ayudado a ubicarnos en el proyecto. En segundo lugar, permite separar la lógica de la aplicación de la interfaz gráfica, lo que facilita el desarrollo y la depuración del código. En tercer lugar, permite reutilizar los componentes ya existentes. Y por último, permite a varios desarrolladores trabajar en diferentes componentes al mismo tiempo sin entrar en conflicto. Todo esto nos permite desarrollar de manera más eficiente y trabajar en el proyecto de manera más colaborativa.

Nuestro incremento ha consistido en:
* Tablero Kanban:
Esta funcionalidad ha consistido en la implementación de una herramienta de gestión de proyectos para visualizar y controlar el flujo de trabajo, basado en el método Kanban. Se compone de columnas en las que podemos representar tareas según sus diferentes estados o fases del proceso. Por ejemplo, una tarea puede comenzar en una columna “Por hacer” y desplazarse a una columna “En progreso” cuando se comience a trabajar en ella. Una vez completada se desplaza a una columna “Completado”. Este tablero permite a los miembros del equipo ver en tiempo real el progreso de las tareas asignadas a los alumnos y ver posibles retrasos del proyecto. También permite ajustar el ritmo del trabajo y asegurarse de que todas las tareas importantes se completarán a tiempo. Además, permitirá a los miembros de un equipo colaborar de manera más eficiente y evitar la sobrecarga de trabajo.
A la hora de elaborar esta funcionalidad la hemos ido implementando de la siguiente manera. Únicamente el coordinador puede crear tableros kanban, definiendo su título y su comité asignado, por lo que solo a él le aparecerá el botón de “Crear Tablero Kanban”. El coordinador podrá hacer seguimiento de esas tareas. Se puede ver un listado de esos tableros pudiendo ver su “id”, su título, la fecha de creación y el comité al que ha sido asignado. Una vez clicamos en cualquier tablero se nos mostrará una vista de las columnas de ese tablero, pudiendo ver las issues pertenecientes al mismo categorizadas por columnas. Además en la misma vista podemos ver el botón de “Crear nueva tarea”, donde podemos crear nuevas issues pertenecientes al tablero que estamos viendo, definiendo título, descripción, horas estimadas de esa issue, y una lista de alumnos asignadas a esa issue.
Todos los tableros kanban se pueden eliminar, eliminando a su vez todas las issues creadas para el mismo.
Todas estas funcionalidades del incremento están creadas desde el mismo controlador “KanbanController”, para facilitar el acceso a todos los datos y mantener el código eficientemente. Se definen ahí los siguientes métodos utilizados para Kanban:: view(), list(), create(), new(), remove_kanban(). Y los siguientes utilizados para issue: create_issue() y new_issue().

* File Manager:
Primero, las vistas donde se pueden ver los detalles de la evidencia, los archivos aparecerán separados por tipo, es decir, extensión. Esto se ha hecho editando el controlador “EvidenceController.php” en el cual se añadió un proceso en el que se recolectaban las evidencia, y para esa evidencia revisaba todos los “type” existentes y los guardaba en un array. Posteriormente se enviaba a la vista “view.blade.php” la cual mediante un for enseñaba el nombre del tipo de archivo, y dentro de este apartado mostrará los archivos los cuales file->type que fueran igual al type mostrado en el for.
Segundo, tenemos la funcionalidad que calcula y muestra en la vista del listado de alumnos para un profesor la cantidad de espacio de disco ocupado por cada uno de ellos. Esto se ha implementado de la siguiente manera: 
En “ManagementController.php” se ha añadido a la función que da acceso a la vista de “user_list.blade.php” (el listado de usuarios) una función que  realiza el cálculo de la cuota de espacio ocupada por los archivos adjuntos del alumno de forma que se recorren todos los archivos de todas las evidencias de cada alumno, y se van sumando sobre un “contador” (individual para cada alumno) que luego se añade a un diccionario que asocia al “id” del usuario, su cuota. En la vista se ha añadido una columna nueva a la tabla que ya había, donde se muestra la cuota de espacio en forma de link que enlaza con la vista del “user_filemanager.blade.php”.
Tercero, tenemos la nueva vista que implica el “File Manager” requerido como tal. Esta es una nueva vista que lista cada archivo asociado a las evidencias de un alumno en forma de tabla donde se muestran datos de la evidencia que contiene al archivo así como los datos del mismo, añadiendo un botón para descargarlo y otro para “verificarlo”. También se hace uso de la función anterior, mostrando la cuota de espacio. La función en “ManagementController.php” es muy similar a las demás funciones que hay donde se recogen las evidencias del alumno en concreto y la cuota ocupada y se le envían a la vista.
Por último está la verificación de los archivos. La verificación consiste en el borrado del archivo por parte de un profesor para que deje de ocupar espacio en el disco. Para que quede constancia de que el alumno subió un archivo a una evidencia, se ha creado una nueva tabla (“VerifiedProofs”) donde se almacenan los datos del archivo asociado a la evidencia. Cuando se pulsa el botón de verificar archivo, en “ManagementController.php” se va a crear una entrada en la tabla de VerifiedProofs donde se almacenan los datos previamente mencionados en este caso del archivo que está siendo verificado y se procede al borrado del mismo, redirigiendo a la misma vista del filemanager con los datos actualizados.

* Dashboard profesor:
El código de esta funcionalidad se genera con la intención de poder mostrarle al profesor que lo necesite una vista que contenga la suficientes estadísticas útiles acerca de las jornadas en la instancia que se encuentre para sacar las conclusiones necesarias en función de estas estadísticas.
Para implementar esta funcionalidad únicamente se ha desarrollado un controlador para esta vista, “LectureDashboardController.php” , en la cual se calculan y envían a la vista todos los datos que queremos mostrar a través de “view()” hacia la vista creada “dashboard/view.blade.php”.
Para calcular estos datos, optamos por dos opciones, los cálculos más livianos o generales con pocas líneas dejarlos en la función view(), y los cálculos más extensos se procede a externalizarlos en funciones dentro del controlador.
Para sacar los datos generales, se hace uso de las funciones en modelos tales como  “User”, “Role”, “Meeting”, “Comittee” y “Secretary”. La mayoría de estos datos se calcularán en funciones externas ya que hace falta filtrar para tomar lso valores que queremos. Un ejemplo de esto es getTotalUsers(). Este hace uso del Modelo de User y con un User::All() tomar todos los usuarios que posteriormente seran filtrados segun si tienen o no el rol de ‘Lecture’ el cual es profesor y los añade a un array llamado “$total_users_filtered”.
Este proceso se produce con casi todos los cálculos de este controlador y su resultado es contenido en variables dentro de la función view() una vez se invocan. Posteriormente estos son enviados a la vista donde serán mostrados al usuario. 

* Time Tracker:
Para la realización de esta issue en primer lugar se creó en la base de datos la tabla tasks, la cual consta de los siguientes atributos:
1. ID: Clave primaria que identifica a la tarea

2. Title: Título de la tarea

3. Description: Descripción que detalla que en que se está trabajando con esta tarea

4. Hours: Horas empleadas realizando la tarea

5. User id: Usuario que la realiza

6. Committee Id: Comité asociado a la tarea 

7. Start date: Fecha en la que se ha comenzado la tarea

8. End date: Fecha del momento en el que se ha terminado de realizar la tarea

Esta entidad “tasks” es la que contendría en un futuro toda la información relativa a una tarea. Posteriormente se creó la vista “list.blade.php” en la carpeta “resources/views/task” que mostraría toda la información relativa a la creación de una tarea, que estaría compuesto por el título y descripción de la tarea a crear y un cronómetro que marca el tiempo transcurrido. Además esta vista incluiría en un futuro el listado de las tareas creadas por el usuario y su exportación en los formatos csv, xlsx y pdf, en el que, para el funcionamiento de estas exportaciones, se creó el archivo “MyTaskExport.php”. El listado de tareas permite acceder, mediante un click sobre una tarea específica, a una vista detallada (“view.blade.php”) de la tarea seleccionada donde se permite al usuario mediante dos botones editar todos los atributos relevantes de la tarea y su borrado. 
Se creó el archivo “edit.blade.php”, el cual consistía en una vista que permitía al usuario editar la tarea. En este formulario de edición, se comprueban las restricciones antes de realizar las modificaciones, entre ellas, se comprueba que la fecha fin de la tarea no es anterior a la fecha inicio, se restringe que el título o la descripción no esté en blanco, y se calcula la duración de la tarea en base a la fecha inicio y la fecha fin.
Para tanto la creación, como la edición, borrado y listado de las tareas fue necesario la creación del archivo “TaskController.php” el cual, mediante distintas funciones, permitiría el correcto funcionamiento y comprobación de las funcionalidades anteriormente descritas.
Mientras se desarrollaba el modelo y las funcionalidades se fueron realizando diferentes test (test/Feature/TaskTest.php) que permitieron que no se cometiesen errores durante el desarrollo y comprobar el correcto funcionamiento del mismo.

# Visión global del proceso de desarrollo

Para seguir el proceso de desarrollo seguido durante la realización de este proyecto, se expondrá como se ha seguido el procedimiento general para cada uno de los incrementos realizados. 

Antes de comenzar a implementar se realizó una reunión para decidir las issues que se iban a realizar, sacadas de https://github.com/drorganvidez/evidentia/issues, y al elegirlas, optamos por realizar 3 y dejar otras 3 por si algún miembro del equipo no llegaba a los requisitos mínimos del desarrollo del proyecto.

Ante la funcionalidad a implementar, se realiza una reunión entre todos los integrantes para entender las necesidades y complejidad de la tarea. Una vez se han tomado la información necesaria se decide quien o quienes serán los encargados de realizar el incremento.

Se decidió subdividir al equipo de desarrollo en grupos de dos y cada grupo eligió una de las tareas de las propuestas en el repositorio de código de github de evidentia para implementarla como incremento.

Una vez asignadas las tareas, las cuáles están asignadas por parejas, se pasó a la fase de implementación, en la cual cada pareja debería crear, a partir de la rama master su propia rama para el incremento que incorporara, en este caso deberá seguir el patrón <nombre de el incremento>#<número de issue>  para poder diferenciarla del resto de incrementos.

Ya que se tenía la tarea asignada y la rama creada, la pareja asignada a esa tarea clonó esta rama y comenzó a desarrollar el incremento en su propio IDE elegido. Una vez realizado los suficientes avances y siendo estos funcionales se realizaron commits, los cuales generaría uno de los integrantes de la pareja. En este caso los commits deberían seguir un formato específico para poder comprender que se realizaba en este commit. En este caso los commits empezaran con el tipo de commit que era:

* feat: en caso de ser funcionalidades nuevas.

* style: en caso de reestructuración de código.

* refact: en caso de refactorización de código.

* test: en caso de añadir código.

* fix: en caso de corrección de un error.

Tras ese inicio se especificará en el menor número de palabras posible que era lo que realiza el commit.

Durante la fase de implementación, cuando algún grupo de dos se encontró con algún problema o incidencia y necesitó ayuda, lo comunicó al resto del equipo de desarrollo e inició el proceso de gestión de incidencias si era pertinente.

La gestión de incidencias ha jugado un papel importante en el desarrollo, ya que ha permitido formalizar y dejar constancia de los inconvenientes que han ido surgiendo.
Se ha usado un tablero en GitHub donde se han ido subiendo las incidencias y cada una de ellas contenía los pasos reproducidos por quien encontró la incidencia para llegar a ella, la respuesta esperada y la obtenida realmente, y las versiones pertinentes de los diferentes entornos involucrados.
También se han usado etiquetas que proporcionan información extra de un vistazo (urgent, non-urgent, won’t fix, need help,etc) y se puede determinar con más facilidad el alcance y el impacto.
 
Con respecto a las pruebas de cada funcionalidad, cada pareja ha desarrollado las pruebas de su incremento asignado. Todas al final del desarrollo de la misma. Tras comprobar el correcto funcionamiento de estas, se hizo commit y push sobre el repositorio. Cuando se terminó, los revisores dan su aprobación de las pruebas y se realizó el merge, dando por terminada la issue.

# Entorno de desarrollo

El entorno de desarrollo que hemos usado depende del miembro del equipo, la mayoría de los miembros trabajaron con Docker desde Windows 10, sin embargo, también algunos miembros hicieron uso de Docker desde Ubuntu 20.04 LTS.

Para la instalación de Evidentia en nuestra máquina en Windows hemos clonado el repositorio con el comando “git clone https://github.com/drorganvidez/evidentia.git evidentia” y realizamos la instalación manual de Laradock.
Para la instalación manual primeramente tuvimos que descargar Docker y crearnos una cuenta, una vez con Docker instalado, se comenzó con la instalación mediante los comandos “cd laradock“ y ”cp env.example .env”, posteriormente se accedió al espacio de trabajo con los comandos “docker exec laradock_workspace_1 rm -f composer.lock” y ”docker exec laradock_workspace_1 composer install” con esto podríamos actualizamos el composer. Por último tendríamos que inicializar la base de datos, para ello ejecutamos el comando “docker exec laradock_workspace_1 php artisan evidentia:start docker” y la instanciamos “docker exec laradock_workspace_1 php artisan evidentia:instance”. Para el correcto funcionamiento habría que generar una nueva key ”docker exec laradock_workspace_1 php artisan key:generate” y actualizar la caché “docker exec laradock_workspace_1 php artisan config:cache”.

Una vez ejecutados la serie de comandos mencionada los miembros del equipo pudieron desplegar en docker evidentia para su posterior modificación. Para comprobar que todo se ejecutó con éxito accedimos al http://localhost/ en nuestro navegador.

Por otra parte, para la instalación de Evidentia en nuestra máquina de Ubuntu se siguieron los siguientes pasos. 
Primero, se creó una carpeta en el equipo y se clonó en ella el repositorio original de Evidentia de David. 
Luego, se siguieron los pasos de la la wiki del repositorio de David: 2. Despliegue en local usando Docker [https://github.com/drorganvidez/evidentia/wiki/2.-Despliegue-en-local-usando-Docker](https://github.com/drorganvidez/evidentia/wiki/2.-Despliegue-en-local-usando-Docker) 

En la sección 3.2 y 3.3 vienen explicados detalladamente los pasos a seguir para instalar todo lo necesario para trabajar en el desarrollo de Evidentia en local.

Una vez seguidos todos los pasos, hubo que consultar un número considerable de veces el apartado 4. Problemas Típicos para resolver todos los errores y conflictos que se encontraron.

Una vez desplegado Evidentia (versión original de David), lo único que hubo que hacer fue sustituir los archivos “git” que hacían referencia a la versión de David para poder usar esa configuración con nuestro fork Innosoft-evidentia-3.

Así, todos los miembros del equipo de desarrollo fueron capaces de desplegar Evidentia.

# Ejercicio de propuesta de cambio

El cambio que proponemos consiste en añadir un nuevo estado de una evidencia que correspondería con la aceptación de las evidencias por parte del tutor asignado de la asignatura, de tal forma que el alumno pueda visualizar de manera gráfica si el profesor acepta las evidencias subidas. Para realizar el cambio que proponemos habría que añadir un estado más en el apartado “Estado” de la sección “Mis Evidencias” y añadiendo un botón para que el profesor pueda cambiar el estado, así como, añadir alguna nota a la evidencia en caso de ser necesario.

Para la realización de este cambio, se crearía una issue que explicase el cambio que se va a realizar, sería necesario la creación de una rama con nombre “estado-profesor#número issue”. Se realizaría el código en esa rama, subiéndolo con git add y git commit -m “(Descripción del commit utilizando la plantilla de nuestra política de commits)”. Por último, cuando la issue se haya completado, se moverá en el tablero kanban del proyecto a por validar, se creará una pull request hacia master y se asignará un revisor. Cuando el revisor verifique que la tarea se ha completado correctamente, se aceptará la pull request y el cambio estará implementado en master.

# Conclusiones y trabajo futuro

En conclusión, podemos destacar varios aspectos del desarrollo del trabajo. Entra la dificultad de tomar un proyecto ya desarrollado, sin conocer su estructura inicialmente ni el lenguaje en profundidad. Nos habría gustado alguna práctica relacionada con nuestro proyecto, ya que están enfocadas a Decide. El trabajo ha sido muy llamativo al pensar que nuestras funcionalidades podrían estar potencialmente en la aplicación principal, que se usa para la asignatura, lo cual ha sido un incentivo para el trabajo.

