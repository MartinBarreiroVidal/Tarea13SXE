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

No se cuentan ni `HW-007` (Cable de red Cat6) al ser un consumible sin control de stock, ni las licencias `SW-001` y `SW-002` por ser servicios digitales sin existencias físicas.


### Ejercicio 2: Cobros y Pagos

Registramos el cobro parcial de 150,00 € el 20/11/2026 en `F2026-0103`, quedando como parcial con 164,24 € pendientes:
![alt text](<Capturas/Captura de pantalla 2026-12-08 231111.png>)

Lista de facturas emitidas tras registrar los cobros del 31/10/2026 y el parcial de `F2026-0103`:
![alt text](<Capturas/Captura de pantalla 2026-12-08 231245.png>)

Registramos el pago de la factura de alquiler `AL-2026-10` el 31/10/2026 por su importe líquido de 1.122,00 € (descontada la retención del 19 %):
![alt text](<Capturas/Captura de pantalla 2026-12-08 231624.png>)

Lista de facturas recibidas tras pagar las 4 facturas del 31/10/2026 y dejar pendiente `MG-2026-041` (265,00 €):
![alt text](<Capturas/Captura de pantalla 2026-12-08 231830.png>)

### Ejercicio 3: Compra

Creamos y confirmamos el pedido de compra P00001 a Infodistribución Galicia S.A. por 3 unidades de HW-001 (2.323,20 € con IVA), antes de recibir ni facturar:
![alt text](<Capturas/Captura desde 2026-12-09 09-06-28.png>)

Validamos la recepción WH/IN/00001 tras asignar los números de serie HW001-0003, HW001-0004 y HW001-0005 a los tres portátiles recibidos:
![alt text](<Capturas/Captura desde 2026-12-09 09-11-08.png>)

Subimos y confirmamos la factura del proveedor con referencia ID-78105 y fecha 23/11/2026 por 2.323,20 €, y registramos su pago:
![alt text](<Capturas/Captura desde 2026-12-09 09-14-01.png>)

Comprobamos en el pedido de compra P00001 que las columnas Recibido y Facturado marcan ya las 3 unidades:
![alt text](<Capturas/Captura desde 2026-12-09 09-15-35.png>)


### Ejercicio 4: Venta y Rastreabilidad

Validamos la primera entrega parcial WH/OUT/00001 del pedido S00001 (Distribuciones Atlántico S.L.) con 2 unidades de HW-001 (series HW001-0001 y HW001-0002), dejando 1 unidad pendiente:
![alt text](<Capturas/Captura desde 2026-12-09 09-20-43.png>)

Emitimos, confirmamos y cobramos la factura F2026-0107 correspondiente a las 2 primeras unidades entregadas (2.175,58 € con IVA):
![alt text](<Capturas/Captura desde 2026-12-09 09-25-40.png>)

Validamos la segunda entrega WH/OUT/00002 con la unidad restante de HW-001 (número de serie HW001-0003):
![alt text](<Capturas/Captura desde 2026-12-09 09-27-11.png>)

Emitimos, confirmamos y cobramos la factura F2026-0108 por la tercera unidad entregada (1.087,79 € con IVA):
![alt text](<Capturas/Captura desde 2026-12-09 09-28-23.png>)

Consultamos la trazabilidad completa del número de serie HW001-0003 desde su compra a Infodistribución hasta su entrega a Distribuciones Atlántico:
![alt text](<Capturas/Captura desde 2026-12-09 09-29-51.png>)

Comprobamos en el listado de lotes y números de serie que en WH/Stock quedan disponibles únicamente las unidades HW001-0004 y HW001-0005:
![alt text](<Capturas/Captura desde 2026-12-09 09-32-20.png>)

### Ejercicio 5: Traslados

Creamos el traslado interno de 8 unidades de HW-004 desde WH/Stock hacia Tienda Vigo (TIE/Stock) y validamos el primer envío parcial de 5 unidades (WH/INT/00001):
![alt text](<Capturas/Captura desde 2026-12-09 09-44-02.png>)

Validamos el segundo traslado interno (WH/INT/00002) con las 3 unidades restantes de HW-004 hacia TIE/Stock:
![alt text](<Capturas/Captura desde 2026-12-09 09-46-42.png>)

Comprobamos en el informe de ubicaciones que quedan 7 unidades de HW-004 en el Almacén central (WH/Stock) y 8 unidades en Tienda Vigo (TIE/Stock):
![alt text](<Capturas/Captura desde 2026-12-09 09-48-06.png>)

### Ejercicio 6: Variantes

Creamos el producto "Funda para portátil" con el atributo Tamaño y sus dos variantes (FU-001-14 a 24,90 € y FU-001-15 a 27,90 € con suplemento de +3,00 €, ambas con coste 14,50 €):
![alt text](<Capturas/Captura desde 2026-12-09 09-54-21.png>)

Creamos un presupuesto sin confirmar para Academia Castelao S.Coop. con 6 unidades de la variante de 14" y 6 unidades de la de 15" (383,33 € con IVA):
![alt text](<Capturas/Captura desde 2026-12-09 09-57-05.png>)


### Copia final

- **Base de datos exportada:** `odoo_parguela_t13_final.zip` (formato ZIP con almacén de archivos incluido)
- **Fecha de creación:** 09/12/2026
- **Contenido:** Base de datos de ParguelaPlus S.L. con las facturas corregidas de la Tarea 11, cobros y pagos registrados, estructura de dos almacenes (Almacén central y Tienda Vigo), inventario inicial, compra con números de serie, venta con entrega parcial y doble facturación, traslado interno en dos envíos y variantes de producto configuradas.

### Incidencias

| Fecha | Incidencia | Resolución |
| :--- | :--- | :--- |
| 08/12/2026 | Tenía  una base anterior con facturas erróneas y ejercicios de otra versión del enunciado. | Se restauró la base corregida de la Tarea 11 (`odoo_parguela_t11_corregida`) y se rehicieron desde cero todos los ejercicios siguiendo exactamente el enunciado actual de la Tarea 13. |
| 09/12/2026 | Al registrar la devolución del traslado interno inicial de `HW-004` (`WH/INT/00001`), el asistente mostraba cantidad `0,00` por defecto. | Se pulsó el botón "Devolver todo", se validó la devolución de las 8 unidades a `WH/Stock` y se generó el nuevo traslado en dos entregas parciales (`5 + 3`). |

### Declaración de uso de IA

- **Herramienta utilizada:** Gemini.
- **Finalidad:** Consulta puntual de rutas de menús en Odoo 19 (gestión de números de serie, entregas parciales, traslados internos y configurador de variantes) y verificación de cuadre de importes.
