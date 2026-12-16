# proyecto-domicilios

Análisis de pedidos de domicilios con Python, SQL y Power BI.

## Estructura del proyecto

```
proyecto-domicilios/
├── data/
│   ├── pedidos_limpio.csv
│   ├── clientes.csv
│   └── repartidores.csv
├── notebooks/
├── sql/
├── powerbi/
└── README.md
```

## Datos

| Archivo | Filas | Columnas |
|---|---|---|
| `pedidos_limpio.csv` | 26.457 | id_pedido, fecha_pedido, ciudad, categoria_comercio, id_cliente, id_repartidor, valor_pedido, costo_envio, propina, metodo_pago, estado, tiempo_entrega_min, calificacion |
| `clientes.csv` | 1.200 | id_cliente, ciudad, fecha_registro, es_prime |
| `repartidores.csv` | 180 | id_repartidor, ciudad, vehiculo, fecha_ingreso |

`pedidos` se relaciona con `clientes` por `id_cliente` y con `repartidores` por `id_repartidor`.
