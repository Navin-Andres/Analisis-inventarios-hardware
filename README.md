# Analisis de Inventarios Hardware con Power BI

## Causas Principales
Falta de actualización, datos dispersos, ausencia de políticas claras, procesos manuales, porque es común en todas las empresas tiene impacto directo en costos, control de activos y de esta manera es fácil de medir y mejorar con BI.

## Analisis de Datos
Se analizó el inventario de hardware de la empresa usando Excel de la empresa con tablas dinamica, segementadores y graficas.  

Se confirmó las informaciónes Principales a monitorear como:
* Estado del activo (Activo / En reparación / Retirado)
* Responsable (Equipo TI / Usuario Final / Sin asignar)
* Área y Ubicación de los activos
* Tipo y Marca
* Sistema Operativo
* Fechas (Compra, Fin de garantía, Baja)
* Precio Unitario, Cantidad, Costo Total, Depreciación Anual

## Implementación de la solución
Hacemos la importación del archivo del inventario de Excel !([Dataset/Inventario_Hardware_COP.xlsx]) en Power BI, seleccionamos la tabla y daremos en transformar datos. Power Query Transformamos y limpiamos datos como valores nulos y cambiar los valores de los precios unitarios a decimales fijo.


