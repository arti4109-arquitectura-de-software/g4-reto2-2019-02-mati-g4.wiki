# Reto 2
# Garantizar que cuando el pos tenga conectividad con el servidor web sincronice los datos de facturación.

###  Descripción 

El POS se encarga de generar una factura ,registrarla y entregar al cliente sea por medio físico o digital, luego de este proceso  la factura se almacena de manera local en el POS y luego es sincronizada al servidor web que se encarga de realizar las respectivas validaciones de los datos de facturación , es almacenada ,se procesa para que tenga la forma del contrato del servicio que permite integrarlo con la Dian y es enviado , luego se envía una petición al servicio de la Dian para validar que la factura por parte del servicio externo haya sido procesado de forma satisfactoria.  


## 1. Disponibilidad 

Se desea que el 100% de las facturas generadas por los POS sean recibidas por el servidor web , el servidor web al recibir los datos de facturación validara la información y siguiente almacenara los datos para continuar con el proceso descrito anteriormente.

En una operación normal el POS y servidor web deben tener la misma información almacenada ,siempre y cuando el POS tenga conexión con el servidor web ,en el caso en que no sea posible tener una conexión con el servidor se debe notificar en la aplicación al momento de abrir caja que no existe comunicación con el servidor para hacer un respectivo seguimiento.

Las estrategias para garantizar la operación normal son las siguientes:

* Almacenar de manera local los datos de facturación que no se hayan sincronizado
* Validar la conexión con el servidor al momento de abrir caja para revisión de los problemas de conexión a nivel físico 
  que puedan estar pasando.

Puede suceder que las facturas lleguen al servidor web pero al momento de validar la información o almacenarla tienen algún problema se notificara al POS, el POS marcara las facturas que tuvieron problemas y almacenaran el tipo de conflicto que tuvieron para luego ,tratar de reenviarla y en caso de que no sea posible hacer un reenvió ,revisar la falla ,ajustarla y volverla a enviar.

Las validaciones contempladas por el servidor web son las siguientes.

1. Que el formato y estructura de los datos de facturación cumplan con lo estipulado.
2. Que exista un numero de facturación que coincida con los asignados al POS.
3. Que no exista una factura repetida.
4. Que los valores de facturación coincidan con  una información congruente a los productos ofrecidos.
5. Que la autenticación sea valida.
6. Que la persona que realizo la factura coincida con los cajeros asignados al POS.

Las estrategias para asegurar de que siempre una factura pueda ser recibida del POS al servidor web son:

* Se genera un canal de comunicación del servidor web al POS ,para enviar cualquier problema al momento de sincronizar una 
  factura.
* Se almacena en el servidor web el problema de facturación , con datos importantes como los datos de facturación ,la 
  fecha de envió, donde hubo el problema  ,que POS genero el inconveniente. 
* Se envía una alerta a los POS si el numero de facturas fallidas en un POS supera las 4 facturas , también si el total de 
  facturas del servidor web sin procesar alcanza un numero de 30 o si hay facturas con mas de dos días sin procesar.     


