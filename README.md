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

## Implementación Transformación y Limpieza de Datos. 
Hacemos la importación del archivo del inventario de Excel (Inventario_Hardware_COP.xls) en Power BI, seleccionamos la tabla y daremos en transformar datos. Power Query Transformamos y limpiamos datos como valores nulos y cambiar los valores de los precios unitarios a decimales fijo.

## Visualizacion de Datos por Dashboard
La suma de costo por área, en la gráfica circular se observa la suma de cantidad de sistemas operativo, se incluye en la barra agrupadas esta, la suma de cantidad por área de la empresa y los tipos que son como los equipos hardware.

![dashboard_inventario](Imagenes/DasdboarddeInventarios.png) 
