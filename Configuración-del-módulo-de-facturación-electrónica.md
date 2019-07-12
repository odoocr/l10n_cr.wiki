# Configuración del módulo de facturación  
Aqui se asume que ya se tiene experiencia en Odoo o al menos conoce las funcionalidades básicas de Odoo.  

1. Configurar la compañía con toda la información para no tener problemas con Hacienda.  
    * Debe subir el p12 del ambiente correspondiente, tener a la mano: usuario, contraseña y pin del mismo.  
    * Crear la secuencia para cada tipo de "Mensaje Receptor" configurándolos como un consecutivo de 10 digitos sin prefijo ni sufijo y las secuencias para las "facturas electrónicas de compras".  

2. Configurar el servidor de envío de correo.

3. Configurar en facturación:  
3.1 Configurar los impuestos por defecto en IVA  
3.2 Habilitar multidivisas  
3.3 Habilitar las Unidades de Medida  
3.4 Seleccionar la cuenta por defecto para asignar al momento de cargar un XML de factura de proveedor manualmente e indicar si quiere cargar las líneas de la factura o no.  
3.5 Configurar los plazo de pago indicándole a cada uno la condición de venta  
3.6 Configuramos las cuentas a cada impuesto de acuerdo a la reglamentación del IVA.  
 
4. Configurar los diarios y secuencias  
4.1 Diario de ventas  
    * Configurar en la pestaña de "Facturación electrónica" cada secuencia requerida.  

5. Crear clientes  
5.1 Configurar "Plazos de pago" y "métodos de pago"  
5.2 Crear "Cliente de Contado" (TE)  

6. Crear productos  
6.1 Indicar el tipo de producto correcto  
6.2 Indicar la unidad de medida correcta  
6.3 Indicar el impuesto respectivo de compra y de venta (IVA)  
6.4 Indicar las cuentas contables de ingresos y gastos  

7. Exoneraciones  
7.1 Indicar en el cliente que es exonerado y rellenar la información correspondiente en la pestaña de exoneración.  
7.2 Las exoneraciones se crean como un impuesto, marcando la casilla que indica que es exoneración. Eso habilita una pestaña donde se ingresan los datos respectivos de la misma.  
7.3 Manualmente: debe eliminar el impuesto en la línea del producto y poner el impuesto de exoneración  
7.4 Automáticamente:  
7.4.1 Crear la "Posición Fiscal", asignarla al cliente.  

8. Registrar los proveedores  
8.1 Al momento de registrar el proveedor es importante incluir toda la información  
8.1.3 Si es de "Régimen Simplificado" debe incluirse la actividad económica.

Continuará...

