# Manual de uso de Git en el proyecto

## Cómo empezar

### Clonación del Proyecto

* Abrid Android Studio
* Seleccionad _Check out project from Version Control_
![](http://i.gyazo.com/e246562a2130d3e849c6350d43ae1068.png)
* Seleccionad GitHub
* Introducid contraseña (jamarro por ejemplo)
* Rellenad el formulario que aparece de la siguiente manera:
![](http://i.gyazo.com/bc22d1c86a854d878358e7337bc3ef14.png)

En Parent Directory se pondra solo lo que se tenga que poner
* Presionad el botón Clone
* Abrid el proyecto


## Crear nueva rama

Antes de nada descargad todos los cambios (por si algún otro ha hecho cambios sobre la rama principal) desde remoto a local. En la pestaña VCS de Android Studio hay una opción para activar el uso de Git, activadla.

* Para crear una nueva rama sobre el master VCS->Git->Branches...->New Branch->Introducid vuestro nombre (Primera letra en mayúscula por favor) 
* Hacer click en OK
Para que vuestra rama aparezca en el remoto: 
* Id a VCS->Git->Push 
* En la ventana que aparece marcad la opcion de _Push current branch to alternative branch_ 
![](http://i.gyazo.com/3fb7081fcc65d4b305a4ff49de494c67.png)
* Pulsad Push
Ahora ya tendréis vuestra rama creada y podréis programar ahí y subir vuestros cambios en ella.

[A partir de aquí esta sin acabar]
## Desarrollar

Ahora que estamos en la nueva rama creada, nuestros cambios no afectarán a los de los demás, porque los demás estarán desarrollando sus módulos en sus correspondientes ramas. Es importante que cada día confirméis vuestros cambios y los subáis al servidor remoto para tener "una copia de seguridad". Subir los cambios al servidor remoto no supone confirmar los cambios de vuestra rama a la rama principal, sino subir todos los cambios que habéis hecho en vuestra rama local a la misma rama pero en remoto.

Confirmar los cambios que se han hecho en un determinado momento: Click derecho dentro de la carpeta del proyecto -> Git Commit -> "nombre_de_vuestra_rama". Tened cuidado y que en este nombre de la rama no aparezca el master. Si aparece la rama master quiere decir que no os habéis movido a vuestra rama, y por lo tanto deberéis crearla (si no la habíais creado anteriormente) y moveros a ella con Switch/Checkout. Seleccionar las opciones Set author y Set author date. También es importante que os fijéis en la tabla que aparece abajo y seleccionar todos los ficheros (si no están ya seleccionados previamente) que habéis modificado. IMPORTANTE: Es muy recomendable que no confirméis algo cuando no compila, sólo hacerlo en caso de que os tengáis que iros y tengáis en este momento algo que no compila.
Subir los cambios (todos los commit que habéis hecho) al servidor remoto: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Push -> OK.
Aplicar los cambios a la rama principal

IMPORTANTE: Bajo ningún concepto apliquéis cambios que no compilen, ya que haréis que a los demás desarrolladores tampoco les compile. En este caso no es que sea recomendable, es que NUNCA debéis hacerlo.

Aplicar los cambios a la rama principal: Ir a la sección de solicitudes de combinación de ramas con el master -> New pull request -> Seleccionar base: master y compare: nombre_de_vuestra_rama -> Create pull request -> Create pull request
Moveros a la rama master: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Switch/Checkout -> Seleccionar la branch master
Esperar a que el administrador del proyecto confirme los cambios para la rama principal. Cuando los confirme entonces descargaros los cambios de la rama principal: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Pull.
Eliminad vuestra rama personal que ya está combinada con la principal: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Switch/Checkout -> Click izquierdo en los tres puntitos que aparecen a la derecha del primer campo -> Click izquierdo en heads en el panel de la izquierda -> Click derecho en vuestra rama personal -> Delete branch