# **Aplicación de proveedores para restaurantes**
_Autores: Juan Orlando Cives Espejo, Juan de Egaña Marín, Cristina Lao Navarro y Juan Pardo de Santallana_

## **Descripción del proyecto**
El propósito de esta aplicación es la creación de un sistema que permita gestionar los pedidos que hacen los restaurantes a sus proveedores. De esta forma, los usuarios de la aplicación se podrán dar de alta con dos roles:
* Restaurante: los miembros que se registren con el rol de restaurante, podrán realizar pedidos empleando para ello el catálogo disponible en la aplicación. Una vez realizado el pedido, se podrá editar o incluso eliminar en caso de que no sea correcta la información proporcionada. Asimismo, podrá el usuario restaurante podrá consultar el estado de su pedido, el cual podrá estar sin procesar, en proceso o procesado. También, deberá confirmar que un pedido le ha llegado correctamente, y en caso de no hacerlo, aparecerá una notificación indicando que hay pedidos pendientes de confirmar.

* Proveedor: los miembros que se registren con el rol de proveedores, podrán comprobar todos los pedidos pendientes de los restaurantes, de modo que podrán seleccionar uno de esos pedidos e indicar que que va a procesar, cambiando el estado del pedido a "en proceso". Finalmente, una vez que se haya realizado el pedido, se le indicará al usuario restaurante que tiene pedidos por confirmar, cambiando el estado del pedido a procesado.  

## **Interfaz de usuario: Casos de uso.**

### **Login y registro de usuarios**
La primera interfaz de usuario de la aplicación consiste en el registro o login de los usuarios, según sean nuevos o ya estén registrados. Para el registro, los usuarios deberán proporcionar un nombre, un email una contraseña y el rol correspondiente. El nuevo usuario se registrará en la base de datos y para acceder a su página personal, tendrá que iniciar sesión con su email y contraseña correspondientes. Toda esta lógica se manejará desde una API de usuarios. A modo de ilustración, el diagrama de flujo sería el siguiente:

![image](https://github.com/JuanCivesEspejo/PFinal_PAT/assets/123270221/73eea86b-548e-4faa-9146-318f253790d6)

### **Página principal de restaurantes y proveedores**


