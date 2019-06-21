# Configuración del módulo de facturación
Aqui se asume que ya se tiene experiencia en Odoo o al menos conoce las funcionalidades básicas de Odoo.

1. Configurar la compañía con toda la información para no tener problemas con Hacienda.
    * Debe subir el p12 del ambiente correspondiente tener a la mano: usuario, contraseña y pin del mismo.
    * Crear la secuencia para cada tipo de "Mensaje Receptor" configurándolos como un consecutivo de 10 digitos sin prefijo ni sufijo

2. Revisar que los impuestos son los que necesita y le funcionan para su operación.

3. Configurar los diarios y secuencias
3.1 Diario de ventas
    * Configurar la secuencia de facturación con un consecutivo de 10 digitos sin prefijo ni sufijo
    * Habilitar la secuencia para Notas Crédito y configurarla de la misma forma
    * Habilitar la secuencia para Facturas de Exportación si las necesita y configurar la secuencia de la misma forma
3.2 Diario de compras
    * Habilitar y configurar la secuencia de facturas de compras (utilizada para los de régimen simplificado)

4. Configurar el servidor de envío de correo.

5. Revisar si la plantilla de la factura le funciona y personalizarla si es necesario

6. Revisar la plantilla del correo que se envía.

7. Habilitar las unidades de medida en la configuración de facturación.

8. Crear los productos indicando su unidad de medida. 

9. Registrar los proveedores
    * Crearle las configuraciones de importación de cada proveedor.

10. Registrar clientes.