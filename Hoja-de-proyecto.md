DONE -> Existe un usuario superadmin, que no hace falta que se registre, 
DONE -> Los usuarios que se pueden registrar no son admin hasta que el superadmin les da permisos de admin.
DONE -> Un usuario con permiso de admin, puede dar de alta y asignaturas.
DONE -> Controlar los permisos con un filtro.

MIGUEL -> NUEVO SERVLET

POR HACER (MIGUEL) -> Cuando se da de alta un profesor se le manda una contraseña por correo.
(CRUD DE USUARIOS) -> Hace falta pantalla para controlar los permisos de users, y para dar de alta un usuario (admin,profe,alumno).

(MIGUEL: POR DEFECTO MUESTRA SOLO PLANTILLA, URL: /?accion=dameusuarios&iniciousuarios=*&finusuarios=*
URL: /?accion=relacionarlos&id_alumno=15&ids_asignaturas=*,*,*)
Hace falta pantalla para asociar alumnos y asignaturas, Relacion N-N, se paginaran los alumnos.

(MIGUEL: IGUAL QUE EL ANTEIOR)
Hace falta pantalla para asociar asignaturas y profesores. Relacion N-N

(MIGUEL: CAMBIAR CONTRASEÑA DEL UISUARIO ACTUAL)
Hace falta pantalla para poder cambiar la contraseña de un user, admin o profesor.

(MIGUEL:
SEVLET 1: RECUPERAR CONTRASEÑA (PIDE EMAIL)
URL: /?accion=mandarmail&email=*
(MANDA EMAIL CON ENLACE CODIGO DE ACTIVACION QUE LLEVA AL SERVLET 2)
SERVLET 2: RESTAURA LA NUEVA CONTRASEÑA (muestra vista)
URL: /?accion=restaurar&codigo=*&nuevacontra=*)
Hace falta meter el proceso de poder recuperar la contraseña.

(MIGUEL: MUESTRA ALUMNOS
URL:/?accion=cambiarnota&id_asignatura=*&id_alumno=*&nota=*)
Los profesores ponen notas a los alumnos.

Pantallas de informes.

(PARA UN USUARIO CONECTADO COMO profesor: pasar lista)
Todas las notas de los alumnos de un profesor en todas las asignaturas.

(PARA UN USUARIO CONECTADO COMO profesor: pasar lista)
Todas las notas de las asignaturas de un curso con sus profesores.

(PARA USUARIO CONECTADO COMO ALUMNO: MOSTRAR TODAS SUS NOTAS DIRECTAMENTE (SIN AJAX))
Todas las notas de un alumno en concreto.


Estas tareas son tareas de las asignaturas, y solo tienen un nombre y una fecha de entrega.
En base de datos existirá una tabla TAREAS, con id tarea, id asignatura, nombre y fecha entrega. La creación de las tareas recae en los profesores, los profesores tendrán una pantalla nueva de CRUD de tareas. Por ahora se ha convencido a los profesores que, debido al excaso personal que realiza la aplicación no se va a poder poner nota a las tareas, solo los alumnos subirán si la han acabado o no.
Esto ultimo implica que los alumnos podrán entrar en la aplicacíon, con usuario, contraseña, los de administración tendrán que dar de alta a los alumnos, como hacen con los profesores, y se les mandará por correo su contraseña para entrar. 
Los alumnos al entrar podrán ver las tareas de las asignaturas que tienen y deben decir si la han hecho o no, con un check vale
Los alumnos tendrán dos pantallas, una para ver sus notas en todas las asignaturas en las que estén matriculados y otra para poner el check en las tareas que hayan acabado.
Para el check de tareas hay un tabla de BD que se llama TAREAS_ALUMNOS, con idTarea, idAlumno, hecho (un boolean).