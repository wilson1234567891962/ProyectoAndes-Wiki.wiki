### Documento
[Hoja de trabajo con objetivos, restricciones,  requisitos de calidad](https://uniandes-my.sharepoint.com/:f:/g/personal/w_gonzalezg_uniandes_edu_co/ErwXe1t2VJRMrpcbA4k5RMwBGa1vJw3C4sIqAt3S0O_t4Q?e=nXOCSH)


## Historia de backlog de arquitectura

| Nro           | Como  | Cuando | Dado que | Quiero | Para | Esto debe suceder (Disponibilidad)  |
|----|-------------| ------ | ---- | --------| ----- | ---- |
| BA001 | Usuario | cuando le de click para  poder consultar los productos que se encuentra en las bodegas  | El sistema debe responder con normalidad la información | Ver los productos que se encuentran disponibles | Conocer los productos disponibles en cada bodega | Esto debe responder maximo al minuto |
| BA002 | Usuario | cuando le de click para  ver la localización los productos  | El sistema debe responder con normalidad la información | ver  la ubicación de los productos en las bodegas | Mostrar la ubicación del producto | Esto debe responder maximo al minuto |
| BA003 | Usuario | cuando le de click para  poder consultar los productos perecederos  | El sistema debe responder con normalidad la información | ver la fecha de caducidad de los productos | Conocer la caducidad de los productos | Esto debe responder maximo al minuto |
| BA004 | Aplicativo | cuando un producto este pronto a vencerse | El sistema debe  enviar la alerta | Recibir una notificacion con el producto que se va caducar  | Conocer la caducidad de los productos | Esto debe suceder el 99.93% de las veces |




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

