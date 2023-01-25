#### Listado de epicas web

| Identificador  Epica        | Funcionalidad | Descripción    | Tipo de aplicativo | 
|------------------------|--------------|-----------------|-----------------|
| [EP001](EP001) | Compra | La aplicación a desarrollar debe apoyar la labor de compra de productos a fabricantes e importadores. | ***Aplicativo web*** |
| [EP002](EP002)| Ventas | La nueva aplicación debe permitir todo el manejo de la fuerza de ventas. | ***Aplicativo web*** |
| [EP003](EP003)| Bodega y almacenamiento | La aplicación a desarrollar debe permitir conocer la ubicación y cantidad de cada producto que se encuentre en cada una de las bodegas de un país. | ***Aplicación Web*** |
| [EP004](EP004) | Logística y distribución | La aplicación debe controlar toda la preparación, empaque y carga de los productos dentro de los camiones. | ***Aplicación Web*** |


#### Listado de epicas moviles
| Identificador  Epica        | Funcionalidad | Descripción    | Tipo de aplicativo | 
|------------------------|--------------|-----------------|-----------------|
| [EPM001](EPM001) | Ventas | La nueva aplicación debe recordarle a un vendedor las citas diarias pactadas con sus clientes | ***Aplicación Movil*** |
| [EPM002](EPM002)| Logística y distribución | El sistema debe ir notificando a un equipo de entrega dentro del camión (condutor y ayudantes) cuáles clientes debe ir visitando y los productos que debe entregar en dicha parada. | ***Aplicación Movil*** |



#### Requisitos de arquitectura 
| #     | Descripcion | 
|------------------------|------------------------|
| 1| El sistema debe estar en capacidad de consultar la existencia de un producto en bodega en menos de 2 segundos desde la aplicación móvil del vendedo| 
| 2| El sistema debe ser capaz de registrar una orden de pedido de un vendedor, validar que es posible cumplirla y retornar la fecha de envío estimada en menos de 3 segundos| 
| 3| El sistema debe poder escalar para recibir ordenes de pedido y procesarlas efectivamente pasando de 30 ordenes por minuto a 100 ordenes por minuto | 
| 4| El sistema debe estar altamente disponible para consultas y recepción de pedidos, entre las 7 am y las 5 pm de lunes a viernes |
| 5| Un vendedor no puede tener acceso a la información de los clientes, planes de ventas y ventas realizadas de otro vendedor |
| 6|  El sistema debe poder interactuar con entidades financieras para realizar transacciones comerciales de forma segura |
| 8|  El sistema debe garantizar la identidad de los usuarios que ingresan a realizar operaciones críticas |
| 10|  El sistema le debe informar cambios en la ruta a un equipo de entrega, ofreciendo un recálculo de la ruta a seguir en menos de 2 segundos. |
| 11| El Sistema debe garantizar que solo las personas autorizadas pueden tener acceso a los clientes, y a los los productos vendidos a cada uno de ellos, esta información es confidencial |
| 12| El sistema debe estar disponible todas las noches de lunes a viernes para poder realizar los cálculos de las rutas de entrega del día siguiente |
| 13| En caso de fallas en las comunicaciones, la aplicación móvil debe permitir el trabajo fuera de línea. Cuando al comunicación se restablezca se debe enviar y recibir la información que permita actualizar el estado del sistema |
| 14| Se espera un crecimiento en el número de clientes surtidos por CCP en un 15% anua |
| 15| Se espera un crecimiento en el número de productos vendidos por CCP en un 10% anual |
| 16| Se espera un crecimiento del 25% cada año en el número de ordenes de compra puestas por los vendedores |

#### Listado de features