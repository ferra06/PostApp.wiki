### ### Introducción
El trabajo práctico final consta de la realización de un cliente de correo que pueda interactuar con
servidores SMTP y POP3. La aplicación deberá poder administrar cuentas de correo, envíar y
recibir mails; persistiendo información de manrea interna para su acceso fuera de línea.


Requerimientos funcionales

General
La interfaz del usuario debe ser consistente y no deberá tener errores de interacción ni de
visualización de información. El programa deberá ser fácil de usar e intuitivo.

Administración de cuentas.
Al acceder a la interfaz administrativa el usuario podrá dar de alta, modificar y eliminar cuentas de
correo. Los datos a persistir son:
• Nombre: Identificación de la cuenta. Es un dato unívoco, es decir se debe validar que
solamente haya uno con el mismo nombre.
• Dirección: Dirección de la cuenta correo.
• Servicio: Nombre del servicio que provee las funciones de correo, tal como Gmail o Yahoo.
El usuario podrá seleccionarlos mediante una lista desplegable o similar.
• Contraseña: Contraseña de la cuenta de correo. Este dato no es obligatorio.

Recepción de correo.
La aplicación deberá tener una pantalla en donde el usuario podrá disparar la recepción de correo de
las cuentas que están configuradas.
La aplicación deberá persistir interamente de los correos bajados, para su lectura cuando no se
disponga de conectividad.
La falla en el acceso a los datos de una cuenta de correo no debe invalidar el proceso general de
obtención de información y debe mostrarse en pantalla que el servicio ha tenido un error de acceso.
El usuario podrá cuando quiera volver a obtener los correos con el fin de actualizar la información
mostrada.
La intenfaz deberá presentar los correos bajados para que puedan ser leidos de una forma intuitiva
al usuario y deberá mantener el estado de leído/no leído de los correos.

Envío de correo.
El programa deberá ser capaz de enviar correos, mediante una interfaz creada a tal fin. Los correos
enviados deberán formar parte de una carpeta local o repositorio “Enviados” que el usuario podrá
acceder cuando lo necesite en modo fuera de línea. Será bienvenida toda interacción gráfica que le
de información al usuario del progreso de la tarea realizada.
Toda información de error debe ser mostrada al usuario de un forma comprensible.


Requerimientos no funcionales
• El programa deberá tener una interfaz gráfica desarrollada en Swing, integrando los
conocimientos y técnicas adquiridos durante la cátedra. La incorporación de conocimientos
no adquiridos durante la cátedra serán también bienvenidos.
• Para el acceso a fuentes de correo Java SE no provee la funcionalidad de forma estándar, por
ello se debe utilizar librerías externas. Se sugiere utilizar las librerías JavaMail de Oracle
que forman parte de la distribución J2EE.
• Se deberá poder interactuar con los servicios de mail de Gmail yYahoo mediante los
protocolos SMTP y POP3. La configuración particular de estos dos servicios no es necesaria
que posea una interfaz gráfica, puede ser mediante archivos de configuración o incrustada en
el código. Si bien solamente son necesarios esos dos servicios la aplicación deberá estar
preparada para poder incorporar de manera sencilla otros servicios.
• El programa deberá persistir las configuraciones y correos en una base de datos relacional.
Se espera que en un futuro puedan configurarse persistencia en distintos gestores de BBDD
u otras formas de persistencia por lo que el software debe estar preparado para ello.
• El programa deberá estar correctamente comentado y documentado en formato JavaDoc.



