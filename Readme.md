## Tarea 13 SXE - El Ciclo de Gestión - Martín Barreiro

### Ejercicio 1: Estructura y Existencias

Configuramos el almacén "Tienda Vigo" (TIE) con su dirección de entrega y marcando que se reabastezca desde el Almacén central:
![alt text](<Capturas/Captura desde 2026-12-03 10-02-13.png>)


Ambos almacenes bien configurados:
![alt text](<Capturas/Captura desde 2026-12-03 10-03-58.png>)

Producto Portátil Pro 14" con  Política de facturación: Cantidades entregadas y Rastrear inventario: Por número de serie único:
![alt text](<Capturas/Captura desde 2026-12-03 10-09-57.png>)

Inventario físico configurado:
![alt text](<Capturas/Captura desde 2026-12-03 10-20-40.png>)

### Ejercicio 2: Cobros y Pagos

Registramos el cobro parcial de 150,00 € con fecha 20/11/2026 en la factura F2026-0103 ("Ferretería O Castro"), quedando marcada como parcial con un importe adeudado de 725,58 €:
![alt text](<Capturas/Captura desde 2026-12-03 10-27-31.png>)


Comprobamos en la vista lista de facturas emitidas que las 3 facturas cobradas el 31/10/2026 muestran adeudado 0,00 €, F2026-0103 figura como parcial y F2026-0105 y F2026-0106 quedan pendientes:
![alt text](<Capturas/Captura desde 2026-12-03 10-32-12.png>)

Registramos el pago de la factura ALQ-2026-10 ("Inmobiliaria Bouzas S.L.") con fecha 31/10/2026 por el importe líquido tras descontar la retención del 19 % de IRPF (918,00 €):
![alt text](<Capturas/Captura desde 2026-12-03 10-36-44.png>)

Comprobamos en la vista lista de facturas recibidas que las 4 facturas pagadas muestran adeudado 0,00 € y la factura 2026/089 de Marta Gómez Fernández queda pendiente por 265,00 €:
![alt text](<Capturas/Captura desde 2026-12-03 10-38-35.png>)

### Ejercicio 3: Compra

Asignamos los números de serie a los productos:
![alt text](<Capturas/Captura desde 2026-12-03 10-46-21.png>)

Validamos la recepción WH/IN/00001 del pedido P00001 tras asignar los 2 números de serie de HW-001 (HW001-0003 y HW001-0004) y los 3 números de serie de HW-002 (HW002-0005, HW002-0006 y HW002-0007):
![alt text](<Capturas/Captura desde 2026-12-03 10-48-59.png>)

Registramos y confirmamos la factura de proveedor ID-78105 con fecha 04/11/2026 vinculada al pedido P00001 por un total de 3.859,90 €, dejándola pendiente de pago:
![alt text](<Capturas/Captura desde 2026-12-03 10-51-47.png>)

Comprobamos en el listado de lotes y números de serie que las nuevas unidades recibidas figuran en el Almacén central (WH/Stock) junto con las del inventario inicial:
![alt text](<Capturas/Captura desde 2026-12-03 10-54-23.png>)

### Ejercicio 4: Venta y Rastreabilidad

Validamos la entrega WH/OUT/00001 del pedido S00001 asignando los números de serie HW001-0001 y HW001-0002 a los dos portátiles entregados a Clínica Dental Miramar S.L.:
![alt text](<Capturas/Captura desde 2026-12-03 11-14-15.png>)

Emitimos y confirmamos la factura F2026-0107 con fecha 06/11/2026 por un total de 2.429,44 €, dejándola pendiente de cobro:
![alt text](<Capturas/Captura desde 2026-12-03 11-16-25.png>)

Registramos la devolución de una unidad de HW-001 (número de serie HW001-0002) mediante el albarán WH/IN/00003 en estado Hecho:
![alt text](<Capturas/Captura desde 2026-12-03 11-25-49.png>)

Emitimos y confirmamos la factura rectificativa con fecha 10/11/2026 por la unidad devuelta de HW-001 (1.087,79 € con IVA):
![alt text](<Capturas/Captura desde 2026-12-03 11-29-04.png>)

### Ejercicio 5: Traslados

Creamos las 3 reglas de reabastecimiento automático para Tienda Vigo (TIE/Stock) fijando los stocks mínimos y máximos de HW-002 (1–3), HW-004 (3–8) y HW-006 (1–3):
![alt text](<Capturas/Captura desde 2026-12-03 11-33-33.png>)

Validamos los traslados desde el Almacén central hacia Tienda Vigo, seleccionando 3 números de serie concretos de HW-002 (HW002-0001, HW002-0002 y HW002-0003):
![alt text](<Capturas/Captura desde 2026-12-03 11-38-36.png>)

Comprobamos en el informe de stock filtrado por el almacén Tienda Vigo que ya figuran disponibles las cantidades máximas (3 de HW-002, 8 de HW-004 y 3 de HW-006):
![alt text](<Capturas/Captura desde 2026-12-03 12-41-23.png>)

### Ejercicio 6: Variantes

Creamos el producto "Memoria USB 64 GB corporativa" (HW-008) a 12,00 € con el atributo Color y sus tres variantes (Azul, Negro y Blanco):
![alt text](<Capturas/Captura desde 2026-12-03 12-47-59.png>)


Configuramos la tarifa "Clientes fidelizados" aplicando un 10 % de descuento general sobre todos los productos:
![alt text](<Capturas/Captura desde 2026-12-03 12-51-50.png>)

Creamos el presupuesto S00002 para "Distribuciones Atlántico S.L." aplicando la tarifa "Clientes fidelizados" (10 %) sobre las variantes Azul y Negro de HW-008, HW-005 y el servicio SV-001, añadiendo además un 5 % de descuento adicional en este último (dejándolo en estado presupuesto sin confirmar):
![alt text](<Capturas/Captura desde 2026-12-03 12-59-50.png>)


### Incidencias y resoluciones

- Fecha: 03/12/2026
- Incidencia: Al crear las reglas de reposición en Tienda Vigo (TIE/Stock), el planificador generó inicialmente una solicitud de compra al estar marcada la opción "Comprar para reabastecer" en el almacén.
- Resolución: Se canceló y eliminó dicha solicitud de compra, se desmarcó "Comprar para reabastecer" dejando únicamente el suministro desde el Almacén central, y se lanzaron las órdenes de entrega y recepción interna correctamente.

- Fecha: 03/12/2026
- Incidencia: En la línea de servicio SV-001 del presupuesto S00002, al introducir manualmente el descuento adicional del 5 % se sobrescribió el descuento del 10 % de la tarifa "Clientes fidelizados".
- Resolución: Se ajustó el precio unitario de tarifa a 36,00 €/hora (40,00 € menos el 10 %) manteniendo el 5 % de descuento adicional en la línea.

### Declaración de uso de IA

- Herramienta utilizada: Gemini.
- Finalidad: Consulta de rutas de menús en Odoo 19 (gestión de números de serie, devoluciones, listas de precios y reglas de abastecimiento entre almacenes) y revisión de importes.
- Supervisión: Todas las operaciones en Odoo, capturas de pantalla y comprobaciones de stock y facturación han sido ejecutadas y verificadas manualmente.
