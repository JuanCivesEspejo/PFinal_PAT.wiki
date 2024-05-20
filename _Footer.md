| Método | Ruta | Descripción | Respuestas           |
|--------|------|-------------|----------------------|
| POST   |    "/api/orders"  | Este método crea una orden de pedido.| CREATED, NOT FOUND, BAD REQUEST|
| GET |   "/api/productos"   | Este método te proporciona una lista con todos los productos | OK |
| GET|    "/api/orders/delivery/{providerEmail}"  |   Este método te proporciona una lista de ordenes por cada proveedores en función de su email   | OK |
|POST|"/api/users"|Este método registra un nuevo usuario.|CREATED, CONFLICT|
|POST|"/api/users/me/session"|Este método inicia sesión para el usuario.|CREATED, UNAUTHORIZED|
|DELETE|"/api/users/me/session"|Este método cierra sesión para el usuario.|NO CONTENT, UNAUTHORIZED|
|GET|"/api/users/me"|Este método devuelve el perfil del usuario.|OK, UNAUTHORIZED|
|PUT|"/api/users/me"|Este método actualiza el perfil del usuario.|OK, UNAUTHORIZED|
|DELETE|"/api/users/me"|Este método elimina el perfil del usuario.|NO CONTENT, UNAUTHORIZED|