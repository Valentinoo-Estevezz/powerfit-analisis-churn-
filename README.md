# 🏋️ PowerFit — Análisis de Retención y Abandono de Socios (Churn)

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-Data%20Cleaning-217346?style=flat&logo=microsoftexcel&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Análisis%20Exploratorio-4479A1?style=flat&logo=postgresql&logoColor=white)

![Dashboard PowerFit](dashboard.png)

## 📌 1. Contexto del Negocio y Objetivo
Durante el último trimestre, el gimnasio **PowerFit** registró un incremento crítico en su tasa de cancelación, superando el **40 % en los primeros 60 días** posteriores al alta y generando una pérdida proyectada estimada en **USD 2.000 de ingresos recurrentes**.

**Objetivo:** Identificar los patrones operativos, comerciales y de comportamiento que explican la fuga temprana de socios para diseñar un sistema de alerta y retención basado en datos.

---

## 🛠️ 2. Flujo de Trabajo y Preparación de Datos (ETL)

### Fase 1: Limpieza y Estandarización en Excel
* Separación de nombres y apellidos y reordenamiento estructural de columnas.
* Unificación de formatos de fecha (`fecha_alta`, `fecha_baja`) y corrección de errores de tipeo e inconsistencias de mayúsculas/minúsculas.
* Tratamiento de celdas vacías (reemplazo estandarizado por `N/A`), ajuste de tipos numéricos/decimales y estructuración en formato de tabla (`powerfit_churn_datos_limpios`).

### Fase 2: Exploración y Validación de Hipótesis (SQL)
* Segmentación y agrupación por franjas horarias, asignación de rutinas, promociones de ingreso y estacionalidad de altas.
* Cálculo de métricas de permanencia (bajas a 30 y 60 días) y frecuencia de asistencia (`Prom_Visitas_Mes1` y `Prom_Visitas_Mes2`).

### Fase 3: Modelado, DAX y Visualización Ejecutiva (Power BI)
* Depuración final en **Power Query** (eliminación de registros inconsistentes y normalización de tipos), consolidando una base auditada de **1.137 socios** (577 bajas; **50,75 % de tasa de abandono**).
* Diseño de tablero ejecutivo en paleta oscura con acentos visuales en puntos críticos.

#### Medidas DAX Implementadas
```dax
Total Socios = COUNTROWS('datos limpios')

Total Cancelados = CALCULATE(COUNTROWS('datos limpios'), 'datos limpios'[estado_socio] = "Cancelado")

% Cancelacion = DIVIDE([Total Cancelados], [Total Socios], 0)

Prom Dias Rutina = AVERAGE('datos limpios'[dias_hasta_rutina])
