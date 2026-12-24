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

## Implementación de Solución
Hacemos la importación del archivo del inventario de Excel (Inventario_Hardware_COP.xls) en Power BI, Power Query para Limpieza de datos nulos y transformación de valores de Precios Unitario a decimal fijo.

## Visualizacion de Datos por Dashboard

![dashboard_inventario](Imagenes/dashboard_Inventarios.png)

* En la primera pagina de visualización la suma de costo total de 169.627596 millones y graficas de barra suma de 40 cantidad de estado activo y 6 en reparación.
* La suma de costo por área, en la gráfica circular se observa la suma de cantidad de sistemas operativo, se incluye en la barra agrupadas esta, la suma de cantidad por área de la empresa y los tipos que son como los equipos hardware.
* Vemos la suma de cantidad por marca de los equipos activos, de ultimo se coloca una tarjeta de costo total y la segmentación de datos de tipos (Celular, computador, portátil) y la segmentación de Áreas (Dirección, finanzas, logística, marketing).

![precios_responsables](Imagenes/Precios&responsables.png)

* Este es otra graficas como la suma de precio unitario de los equipos comprado, la suma total del responsable en la barra circular y la suma cantidad en la barra apiladas. Tomando otra grafica lineal de suma de cantidad por (años, mes, y tipo) indicando así la estadística de los equipos comprados por ciertas fechas.
* Agregamos una tabla en el reporte como responsable, tipo, estado que esto nos fija las filas de cada responsable de los equipos asignado o sin asignado con el estado de tipo y uso.

## Resultado en la visualización
Se hace los procesos de las gráficas por cada variable de cantidades de equipos, áreas de empresas, marca y modelos de hardware, y los precios totales y unitarios como resultado  por las diferentes graficas nos muestra cada variable precisa para descubrir informaciones útiles y tener la mejor decisión con evidencia tomadas de datos del inventario de hardware como nos muestra en el Área de Marketing mostrando casa suma de equipos de hardware y marcas, el activo del equipo.



![precios_responsables](Imagenes/marketing.png)

