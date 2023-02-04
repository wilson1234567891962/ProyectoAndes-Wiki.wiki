### Documento
[Hoja de trabajo con objetivos, restricciones,  requisitos de calidad](https://uniandes-my.sharepoint.com/:f:/g/personal/w_gonzalezg_uniandes_edu_co/ErwXe1t2VJRMrpcbA4k5RMwBGa1vJw3C4sIqAt3S0O_t4Q?e=nXOCSH)


## Historia de backlog de arquitectura

| Nro           | Como                    | Cuando | Dado que | Quiero | Para | Esto debe suceder (Disponibilidad)  |
|-------------------------|-------------| -------------| --------------------| -------------------| -----------| ---------|





| Identificador           | BA001                    | 
|-------------------------|--------------------------------| 
| Nombre                  | La aplicación debe permitir consultar por localizacion y cantidad de cada producto que se encuentre en cada una de las bodegas de un país            | 
| Descripción             | Cuando el  usuario le de click para  poder consultar los productos que se encuentra en las bodegas quiero poder traer la información en menos de un minuto.    | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Traer la información de los productos en menos de 1 minuto  | 
|  |  * La información debe viajar cifrada con TSL   | 


| Identificador           | BA002                    | 
|-------------------------|--------------------------------| 
| Nombre                  | La aplicación debe permitir consultar por localizacion y cantidad de cada producto que se encuentre en cada una de las bodegas de un país            | 
| Descripción             | Cuando el  usuario le de click para  poder ver la localización los productos debe visualizarse en menos de un minuto   | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Traer la información de los productos en menos de 1 minuto  | 
|  |  * La información debe viajar cifrada con TSL   | 

| Identificador           | BA003                    | 
|-------------------------|--------------------------------| 
| Nombre                  | La aplicación debe permitir consultar los productos perecederos con sus fechas de caducidad           | 
| Descripción             | Cuando el  usuario le de click para  poder consultar los productos perecederos con sus fechas de caducidad debe visualizarse la información en menos de 1 minuto.   | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Traer la información de los productos en menos de 1 minuto  | 
|  |  * La información debe viajar cifrada con TSL   | 
|  |  * Se debe garantizar que los productos consultados este autorizado por el usuario, es decir se debe garantizar la confidencialidad de la informacion   | 


| Identificador           | BA004                    | 
|-------------------------|--------------------------------| 
| Nombre                  | La aplicación debe generar alarmas y notificaciones en aquellos productos que están próximos a vencerse.         | 
| Descripción             | Como usuario quiero que cuando un producto este proximo a vencerse  recibir un recordatorio un correo electrónico dos dias antes de vencerse el producto     | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Recibir un correo electrónico con la información  del producto  | 
|  |  * Se debe recibir un correo valido del dominio xxxx@gmail.com   | 
|  |  * Se debe garantizar que cuando se va consultar el producto se solicite autenticación para garantizar la confidencialidad de los datos   | 

| Identificador           | BA005                    | 
|-------------------------|--------------------------------| 
| Nombre                  | La aplicación debe permitir consultar productos por bodega y consultar productos por categoria.         | 
| Descripción             | Como usuario le doy click para consultar los productos por bodega y categoria quiero ver la información en menos de 1 minuto.     | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Recibir un correo electrónico con la información  del producto  | 
|  |  * Se debe recibir un correo valido del dominio xxxx@gmail.com   | 
|  |  * Se debe garantizar que cuando se va consultar el producto se solicite autenticación para garantizar la confidencialidad de los datos   | 

| Identificador           | BA006                    | 
|-------------------------|--------------------------------| 
| Nombre                  | El sistema debe generar las guías de entrega para cada camión (Guia de entrega)        | 
| Descripción             | Como usuario cuando le doy click para consultar las guías de entrega de cada camión debo poder consultar la información en menos de 1 minuto.     | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Se debe pedir estar autenticado en el sistema para poder consultar la información del camion para poder garantizar la confidencialidad  | 
|  |  * La información debe viajar con protocolo seguro (https)   | 
|  |  * La información debe viajar con un tsl  | 


| Identificador           | BA007                    | 
|-------------------------|--------------------------------| 
| Nombre                  | La aplicación debe permitir consultar el inventarios de productos     | 
| Descripción             | Como usuario cuando le doy click para  consultar el inventarios de productos  debe responder en menos de 1 minuto.   | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Se debe estar autenticado en el sistema para poder visualizar la información adicional   | 
|  |  * La información debe viajar con protocolo seguro (https)   | 
|  |  * La información debe viajar con un tsl  | 

| Identificador           | BA008                    | 
|-------------------------|--------------------------------| 
| Nombre                  | La aplicación debe permitir crear las ordenes de compra para los clientes de un vendedor.     | 
| Descripción             | Como usuario cuando le doy click  para crear las ordenes de compra para los clientes de un vendedor debe responder la interfaz en menos de 1 minuto.  | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Se debe estar autenticado en el sistema para poder crear las ordenes   | 
|  |  * La información debe viajar con protocolo seguro (https)   | 
|  |  * La información debe viajar con un tsl  | 


| Identificador           | BA009                    | 
|-------------------------|--------------------------------| 
| Nombre                  | La aplicación debe recordarle al vendedor sus citas diarias pactadas con sus clientes     | 
| Descripción             | Como usuario quiero poder visualizar las citas diarias pactadas con los clientes  en la celular | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Se debe visualizar un push notification en el celular.   | 
|  |  * Debo ver un detalle resumido de la cita   | 
|  |  * La información visualizada en el push notification se debe garantizar que corresponda al vendedor.  | 


| Identificador           | BA010                    | 
|-------------------------|--------------------------------| 
| Nombre                  | El aplicativo debe permitir documentar el resultado de la visita y toda aquella información que pueda servir para mejorar las ventas con un cliente     | 
| Descripción             | Como usuario quiero poder  documentar el resultado de la visita e enviar la información en menos de 1 minuto al sistema | 
| Criterios de aceptación | Como criterio de aceptación para esta historia debe cumplirse lo siguiente:  | 
|  |  * Se debe enviar la información de manera segura a traves de un protocolo seguro.    | 
|  |  * Se debe tener TSL  en la comunicación.   | 
|  |  * Se debe estar autenticado en el sistema para poder enviar la documentación de la visita. | 

