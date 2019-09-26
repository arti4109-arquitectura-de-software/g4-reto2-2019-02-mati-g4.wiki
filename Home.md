# Reto 2
# Garantizar que cuando el pos tenga conectividad con el servidor web sincronice los datos de facturación.

###  Descripción 

El POS se encarga de generar una factura ,registrarla y entregar al cliente sea por medio físico o digital, luego de este proceso  la factura se almacena de manera local en el POS y luego es sincronizada al servidor web que se encarga de realizar las respectivas validaciones de los datos de facturación , es almacenada ,se procesa para que tenga la forma del contrato del servicio que permite integrarlo con la Dian y es enviado , luego se envía una petición al servicio de la Dian para validar que la factura por parte del servicio externo haya sido procesado de forma satisfactoria.  

![](https://github.com/arti4109-arquitectura-de-software/g4-reto2-2019-02-mati-g4/blob/master/imagenes/Diagrama%20de%20flujo%20.png)

### Estilo de arquitectura 

La solución en general maneja una comunicación cliente servidor ,donde el cliente es el POS y el servidor web corresponde al otro componente.

![](https://github.com/arti4109-arquitectura-de-software/g4-reto2-2019-02-mati-g4/blob/master/imagenes/Diagrama%20de%20despliegue%20base.png)

Para la aplicación del servidor web se usa una arquitectura en capas,para la capa general se usa un PACE el cual en su capa de aplicación se implementa un TIER 3.

![](https://github.com/arti4109-arquitectura-de-software/g4-reto2-2019-02-mati-g4/blob/master/imagenes/Arquitectura%20en%20capaz.PNG)

Para la arquitectura del pos se basa en un estilo por componentes.

![](https://github.com/arti4109-arquitectura-de-software/g4-reto2-2019-02-mati-g4/blob/master/imagenes/Diagrama%20de%20componentes%20del%20modelo%20funcional%20cliente.png)

## 1. Disponibilidad 

Se desea que el 100% de las facturas generadas por los POS sean recibidas por el servidor web , el servidor web al recibir los datos de facturación validara la información y siguiente almacenara los datos para continuar con el proceso descrito anteriormente.

En una operación normal el POS y servidor web deben tener la misma información almacenada ,siempre y cuando el POS tenga conexión con el servidor web ,en el caso en que no sea posible tener una conexión con el servidor se debe notificar en la aplicación al momento de abrir caja que no existe comunicación con el servidor para hacer un respectivo seguimiento.

Las estrategias para garantizar la operación normal son las siguientes:

* Almacenar de manera local los datos de facturación que no se hayan sincronizado
* Validar la conexión con el servidor al momento de iniciar un turno para revisión de los problemas de conexión a nivel 
  físico que puedan estar pasando.

Puede suceder que las facturas lleguen al servidor web pero al momento de validar la información o almacenarla tienen algún problema se notificara al POS, el POS marcara las facturas que tuvieron problemas y almacenaran el tipo de conflicto que tuvieron para luego ,tratar de reenviarla y en caso de que no sea posible hacer un reenvió ,revisar la falla ,ajustarla y volverla a enviar.

Las estrategias para asegurar de que siempre una factura pueda ser recibida del POS al servidor web son:

* Se genera un canal de comunicación del servidor web al POS ,para enviar cualquier problema al momento de sincronizar una 
  factura.
* Se almacena en el servidor web el problema de facturación , con datos importantes como los datos de facturación ,la 
  fecha de envió, donde hubo el problema  ,que POS genero el inconveniente. 
* Se envía una alerta a los POS si el numero de facturas fallidas en un POS supera las 4 facturas , también si el total de 
  facturas del servidor web sin procesar alcanza un numero de 30 o si hay facturas con mas de dos días sin procesar.

### Experimento 
 
    El punto de sensibilidad que se desea revisar es en el lado del cliente la generación de alertas si esta enviando 
    alguna alerta en el caso de las reglas estipuladas en la estrategia y que estas contemplen todos los casos de 
    disponibilidad. 

### Resultados.
  El sistema alerta de manera satisfactoria los casos planteados en la estrategia , pero la estrategia no es suficiente 
  para cumplir con el ASR de disponibilidad al 100% ya que si se hace una limpieza en cache del navegador la información 
  de facturación no es posible validarla , ademas si los módulos encargados de realizar la validación y generación de 
 alarmas caen no son posible recuperar en su totalidad.

## 2.Integridad

  Se desea que todos los datos de facturación almacenados en el servidor web luego de sincronizar con el POS cumplan con 
  unas validaciones del sistema y de  negocio.

 Las validaciones del sistema ha tener en cuenta son las siguientes.
 
 * Que la información provenga de rutas conocidas
 * Validar que no exista una suplantación en estas rutas
 * Que la información no se haya modificado en el momento de transportarse
 * Que la información cumpla con el contrato estipulado
 * Que no se denieguen servicios

  Las estrategias para cumplir con las validaciones del sistema son.

 1. Establecer comunicación por medio de protocolo https.
 2. Tener un listado de las ips de los POS y denegar cualquier solicitud hecha desde una ip que no corresponda.
 3. Tener un hasing para validar si el POS que envió los datos de facturación no sea suplantado.
 4. El contrato con lleva validaciones como , tipo de datos ,longitud de los datos ,que la petición no admita peticiones 
    que tenga campos adicionales a los estipulados.
 5. Guarda la trazabilidad generada por la peticiones.
 6. Guardar un log de eventos con los fallos.

 Las validaciones de negocio son las siguientes.
 
 * Que el formato y estructura de los datos de facturación cumplan con lo estipulado.
 * Que exista un numero de facturación que coincida con los asignados al POS.
 * Que no exista una factura repetida.
 * Que los valores de facturación coincidan con  una información congruente a los productos ofrecidos.
 * Que la autenticación sea valida.
 * Que la persona que realizo la factura coincida con los cajeros asignados al POS.
 * Denegar peticiones si quien las envía genera mas de 10 fallas.
 
 Las estrategias para cumplir con las validaciones de negocio.
 
 1.Se genera un canal de comunicación del servidor web al POS ,para enviar cualquier problema al momento de sincronizar 
 una factura.
 2.Se almacena en el servidor web el problema de facturación , con datos importantes como los datos de facturación ,la 
  fecha de envió, donde hubo el problema,que POS genero el inconveniente. 
 3.Se envía una alerta a los POS si el numero de facturas fallidas en un POS supera las 4 facturas , también si el total 
   de facturas del servidor web sin procesar alcanza un numero de 30 o si hay facturas con mas de dos días sin procesar.
 4. Tener un listado de los productos y los valores ,para validar que los datos ingresados sean de manera congruente.
 5. Asignar a los POS números de factura fijos.

### Experimento

 Se plantea un punto de sensibilidad en el websocket que esta entre POS y el servidor web ,generando cada uno de los casos 
 en el que el sistema genera algún fallo.

### Resultado

 Se logra cumplir con el 100% de validaciones previstas para garantizar la integridad de los datos ,y se logra visualizar 
 cualquier tipo de inconveniente para dar solución y garantizar que en menos de 10 minutos se conoce si se tiene un ataque  
 de integridad.




  

  


