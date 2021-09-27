### Funcionalidades interesantes

1. **Generación de PDF de la compra:** en este caso hemos implementado un pequeño código el cual genera un PDF de los productos que se encuentran en el carrito de compras (con aplicación futura para generar la factura total). El código de esta funcionalidad se encuentra en el archivo "CartController.php" y empieza en la linea 49 hasta la linea 71 del código. Además se hace uso de un archivo "pdf.blade.php" donde se encuentra el contenido que va ser impreso en el DPF.

2. **Ordenar productos por orden alfabético:** se ha implementado una forma de filtro (uno de los varios que tenemos pensados para el desarrollo final) que es el ordenamiento de los productos por orden alfabético. Este código se encuentra en el archivo "ProductsController.php" y empieza en la linea 55 hasta la linea 60 en un método llamado "orderByName".

3. **Buscador de productos por nombre:** se ha implementado una forma de filtrar los productos que es usando un pequeño buscador donde es ingresado el nombre de un producto y este realiza la búsqueda para desplegarlo en pantalla al momento de encontrarlo. El código de esta funcionalidad empieza en la linea 46 hasta la linea 53 en el metodo "user" donde son desplegados los productos al usuario.

4. **Paginación de los productos:** para evitar el problema de tener todos los productos en una misma página lo cual hace un poco compleja la interacción se ha implementado un método de paginación donde, debido al diseño, de momento se despliegan de a 2 productos. Este código se encuentra específicamente en la línea 50 dentro del método "user" donde se despliegan los productos y además en la línea 57 en el método encargado de ordenarlos por su nombre alfabéticamente.
