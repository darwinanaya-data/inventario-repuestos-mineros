# Inventario de repuestos en minería: ¿comprar más o comprar mejor?

Modelo en Python que responde una pregunta: para que los equipos no se queden parados por falta de un repuesto, ¿conviene comprar más de todo o repartir mejor la misma plata?

**Caso de estudio propio con datos simulados.** Los supuestos son míos y no representan a ninguna empresa.

## Resultado

| Forma de comprar | Inventario promedio | Espera por repuestos críticos | Entrega inmediata, críticos |
|---|---|---|---|
| Hoy: 30 días de respaldo para todo | 1,49 M USD | base | 95,7 % |
| Comprar más: 60 días para todo | 1,96 M USD | -46 % | 97,8 % |
| **Comprar mejor: según criticidad** | **1,46 M USD** | **-66 %** | **97,4 %** |
| Comprar mejor, con más respaldo | 1,79 M USD | -89 % | 99,1 % |
| Solo proveedores cumplidos | 1,50 M USD | -21 % | 96,3 % |
| Comprar mejor y proveedores cumplidos | 1,44 M USD | -69 % | 97,6 % |

El costo: con *Comprar mejor*, la entrega inmediata del total baja de 98,9 % a 95,9 %, porque espera más lo que no para equipos.

## Qué incluye

- 240 repuestos, 20 proveedores y tres bodegas, simulados día por día durante tres años.
- Punto de pedido, inventario de seguridad, lote económico, cobertura, rotación y clasificación ABC.
- OTIF por proveedor y plazo pactado frente al real.
- Lista de qué pedir hoy, con lo crítico primero, y repuestos sin movimiento en más de 180 días.
- 200 repeticiones por escenario, con el mismo consumo para todos e intervalos de confianza del 95 %.
- Cuatro archivos CSV para construir el tablero.

## Cómo ejecutarlo

Abre `inventario_repuestos.ipynb` en Google Colab y ejecuta todas las celdas. No hay que instalar nada.

## Límites

No incluye el costo de un equipo parado, descuentos por volumen, traslados entre bodegas, compras urgentes ni reparación de componentes. Para una operación real se debe calibrar con sus registros.

**Autor:** Darwin Anaya Acosta
