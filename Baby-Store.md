
***

### **Logo del equipo**

![](https://i.imgur.com/nVxACyG.png)

### **Modelo verbal**

La idea inicial del proyecto “Baby Store” parte de los ánimos de crear una tienda virtual de artículos para bebés junto con tips y recomendaciones acerca de aspectos específicos de cuidados, acciones o recomendaciones para el cuidado de los mismos dependiendo de su edad (sea meses o años). Para este proyecto se proyecta tener una tienda totalmente funcional que permita a el vendedor/dueño del negocio ofrecer sus productos en línea con un sistema bien implementado de e-commerce además de un sistema correcto de recomendaciones bien estudiadas acerca del proceso de crecimiento, desarrollo y actividades que debe realizar el bebé en cada momento de su vida hasta una edad específica con el ánimo de satisfacer las necesidades de los compradores y personas que consulten/visiten el sitio web.

### **Diagrama de clases**

![](https://i.imgur.com/gOYAMoW.png)

### **Diagrama de arquitectura**

![](https://i.imgur.com/IfVyuaL.png)

**Nota**: Los colores son solo para diferenciación de las líneas para evitar confusiones a la hora de analizarlo.

***
# Guia de estilo de programación

Para este caso usamos la guia de estilo PSR-12 que ofrece PHP.
[PSR-12 DOCUMENTATION](https://www.php-fig.org/psr/psr-12/)

Ejecutar el codigo:
`composer global require friendsofphp/php-cs-fixer`

# Reglas de programación

En este punto se describirá el estilo de programación que debe tener para la programación de todos los elementos, métodos y demás código dentro del proyecto siguiendo una convención para que sea fácil y entendible el trabajo en el proyecto de todos los miembros.

### 1. Aspectos generales

* Los archivos que contengan código PHP solo deben usar etiquetas como _<?php_ y _<?=_
* Para nombrar las variables usaremos la convención camelCase. Ej: _variableAuxiliar_
* Para nombrar los métodos usaremos la convención camelCase. Ej: _metodoPrueba_
* Para otro tipo de nombres se seguirá la convención camelCase. Ej: _nombreDatos_
* Los links, es decir, rutas de este tipo: `/nombre` debe seguir la convención camelCase
* El nombre de los archivos (sea cual sea) debe seguir la convención camelCase

### 2. Documentación del código

Para el código PHP y su documentación es necesario que se haga de la siguiente forma: en caso de realizar un comentario intente que estos sean comentarios breves y bastantes precisos para explicar el funcionamiento del método y/o variable. Por ejemplo:

`# Método para contar la cantidad de unidades`

`_Código correspondiente del método descrito_`

### 3. Rutas

Para las rutas se debe seguir la convención de realizarlas en una línea para las rutas, además, para seguir el estilo de código se deben realizar las importaciones de los controladores al archivo "web.php" para realizar las rutas de la siguiente manera:

`Route::get('/', [HomeController::class,'main'])->name('mainPage');`

Tener en cuenta la implementación de un campo `name` que sea claro para el uso durante toda el desarrollo, esto para mantener la consistencia y saber con claridad que estamos haciendo en el código.



### 4. Modelos
Para el contenido de los archivos de los modelos se debe seguir lo siguiente:

> * Se deben declarar getters y setters para todas las variables de la clase
> * Los atributos fillable deben abarcar todas las variables del modelo
> * Se debe realizar los campos de relación con otros modelos solo al final de cada código de modelos.
> * Heredar de Models.
> * Nombre siempre en singular (ninguno debe ser plural).

### 5. Migraciones

Para las migraciones se debe hacer el correspondiente uso del comando `php artisan make:migration create_table_name` para generar automáticamente los archivos con sus respectivos nombres, no se tendrá que modificar el nombre a no ser de que la aplicación lo requiera.

### 5. Controladores

> * No realizar ningún llamado a `echo` desde el controlador
> * Se importan solamente las librerías que sean necesarias.
> * Validaciones en modelos

### 5. Vistas

> * Para absolutamente todas las vistas debemos usar archivos blade.php
> * Siempre heredar del layout correspondiente.
> * Nunca usar PHP dentro de las vistas.
> * Para obtención de datos usar siempre Getters de los modelos.
