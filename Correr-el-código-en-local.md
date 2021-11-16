Para correr el código en local (no usando el servidor web) primero que nada debemos iniciar una nueva base de datos (usando XAMP o WAMP) llamada **babystore** y debemos encender los respectivos servicios, luego, debemos ejecutar los siguientes comandos:

`composer install`
`php artisan migrate --seed`
`php artisan storage:link`

A partir de este punto la aplicación estará corriendo perfectamente. Recordar que el --seed crea automáticamente un usuario administrador con credenciales: `admin@gmail.com` y con contraseña `1234`.

**A TENER EN CUENTA**

Recordar modificar el archivo .env con las credenciales del acceso a la base de datos, de lo contrario no funcionará/