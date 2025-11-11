### Instalación de Odoo 18 usando Docker


1. Creamos en Pycharm un docker compose que define los datos de los servicios que emplearemos. 

Este archivo cuenta con tres servicios: db (una base de datos MySQL), Odoo (la aplicación web) y PgAdmin (una interfaz gráfica para gestionar la base de datos).
Cada servicio es un contenedor y "volumes" (al final) declara oficialmente en el Docker Compose los volúmenes en los que se guardan los datos para que no se pierdan. Definimos la información que necesiten (nombres, contraseñas, puertos...) y ejecutamos en la consola de PyCharm "docker compose up" para levantar los servicios. 

![Imagen](images/1.png)

2. Pero antes, he instalado el plugin "Docker", que permite ejecutar y gestionar contenedores para Odoo, PostgreSQL y PgAdmin directamente desde PyCharm:

![Imagen](images/2.png)

3. Introducimos en el navegador "http://localhost/(puerto_que_hayamos_definido_para_Odoo)".

4. Introducimos la información que nos pide Odoo (definimos un nombre para nuestra base de datos, contraseña, e-mail, idioma y país). Lo cambié después y puse "prueba25" como nombre de la base de datos, carlos@carlos.com como e-mail y otras contraseñas:

![Imagen](images/3.png)


5. Iniciamos sesión en Odoo:

![Imagen](images/4.png)

6. Instalamos módulos básicos (ventas, compra y contactos):

![Imagen](images/5.png)
![Imagen](images/6.png)
![Imagen](images/7.png)

7. Introducimos en el navegador "http://localhost/(puerto_que_hayamos_definido_para_pgAdmin)".

8. Iniciamos sesión e introducimos la información de la base de datos de Odoo.

![Imagen](images/8.png)