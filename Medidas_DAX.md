# Medidas DAX

## Ventas totales

Suma de Sales, en las unidades monetarias del libro.

```dax
Ventas totales = SUM ( 'Ventas'[Importe venta] )
```

## Utilidad total

Suma de Profit. Se conservan tanto ganancias como pérdidas.

```dax
Utilidad total = SUM ( 'Ventas'[Utilidad] )
```

## Margen de utilidad

Utilidad total dividida entre las ventas del contexto seleccionado.

```dax
Margen de utilidad = DIVIDE ( [Utilidad total], [Ventas totales] )
```

## Ticket promedio

Ventas visibles divididas entre pedidos distintos con líneas visibles.

```dax
Ticket promedio = DIVIDE ( [Ventas totales], [Pedidos distintos] )
```

## Pedidos distintos

Cuenta cada pedido visible una sola vez, aunque incluya varios productos.

```dax
Pedidos distintos = DISTINCTCOUNT ( 'Ventas'[Id pedido] )
```

## Unidades vendidas

Suma de Quantity de las líneas de venta visibles.

```dax
Unidades vendidas = SUM ( 'Ventas'[Cantidad] )
```

## Días promedio al despacho

Promedio de días naturales desde la fecha de pedido hasta el despacho. Cada pedido visible pesa una vez.

```dax
Días promedio al despacho = CALCULATE (
    AVERAGE ( 'Pedidos'[Días al despacho] ),
    CROSSFILTER ( 'Ventas'[Id pedido], 'Pedidos'[Id pedido], BOTH )
)
```

## Devoluciones confirmadas

Pedidos identificados de manera inequívoca en Returns mediante mercado y folio.

```dax
Devoluciones confirmadas = COALESCE (
    CALCULATE (
        [Pedidos distintos],
        KEEPFILTERS ( 'Pedidos'[Estado devolución] = "Confirmada" )
    ),
    0
)
```

## Tasa de devolución confirmada

Proporción de pedidos visibles con devolución identificada de manera única. Excluye folios ambiguos del numerador.

```dax
Tasa de devolución confirmada = DIVIDE ( [Devoluciones confirmadas], [Pedidos distintos] )
```

## Costo de envío total

Suma de Shipping Cost de las líneas visibles.

```dax
Costo de envío total = SUM ( 'Ventas'[Costo envío] )
```

## Líneas de venta

Cantidad de renglones de Orders del contexto seleccionado.

```dax
Líneas de venta = COUNTROWS ( 'Ventas' )
```
