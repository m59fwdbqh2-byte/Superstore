# Global Superstore en Power BI

Proyecto de análisis de 51,290 líneas de venta y 25,754 pedidos. La vista **Administrativos** presenta ventas, utilidad, margen y ticket promedio. La vista **Empleados** permite revisar pedidos, unidades, despachos y devoluciones. Cada vista incluye cinco gráficas.

## Abrir el informe

Descarga [Proyecto_PowerBI.zip](Proyecto_PowerBI.zip) y extrae todo su contenido. Abre **Superstore.pbip** en Power BI Desktop para Windows. Mantén juntas las carpetas Superstore.Report y Superstore.SemanticModel. El modelo incluye los datos. Si deseas actualizar desde los CSV, asigna la ruta absoluta de la carpeta Datos al parámetro CarpetaDatos y actualiza el modelo.

## Reproducir la limpieza

Ejecuta estos comandos desde la carpeta extraída que contiene Superstore.pbip.

```bash
python -m pip install -r requirements.txt
python Limpieza/limpiar_superstore.py
```

El script lee el libro comprimido en Origen y genera siete tablas CSV en Datos. En Limpieza guarda el control de calidad y los folios de devolución ambiguos.

## Documentación

- [Análisis estadístico](ANALISIS_ESTADISTICO.md)
- [Fórmulas de los 11 indicadores](Medidas_DAX.md)
- El control de calidad está dentro del ZIP en Limpieza/Control_de_calidad.csv.
