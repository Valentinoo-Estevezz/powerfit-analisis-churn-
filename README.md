# 🏋️ PowerFit — Análisis de Retención y Abandono de Socios (Churn)

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-Data%20Cleaning-217346?style=flat&logo=microsoftexcel&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Análisis%20Exploratorio-4479A1?style=flat&logo=postgresql&logoColor=white)

![Dashboard PowerFit](dashboard_powerfit.png)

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

🔍 3. Evaluación de Hipótesis y Hallazgos Clave
1️⃣ Horarios Pico y Saturación (✅ Validada)
Análisis: La franja de 18:00 a 21:00 concentra el mayor volumen de socios y presenta la tasa de cancelación más alta del gimnasio: 56,31 % en la base final (54,91 % en exploración inicial), frente al 47,18 % del turno mañana (07:00–09:00) y 48,06 % de la tarde (14:00–17:00).

Conclusión: La congestión y los tiempos de espera en hora pico son el principal detonante operativo de abandono.

2️⃣ Asignación de Rutina y Onboarding (❌ Refutada como factor único)
Análisis: Tener una rutina asignada no reduce por sí sola la tasa de cancelación (52,81 % con rutina frente a 48,59 % sin rutina en el tablero final; distribución ~50/50 en socios activos). Asimismo, la demora promedio hasta la entrega ronda los 10 días tanto en activos como en cancelados.

Conclusión: Entregar una planilla inicial sin seguimiento posterior no garantiza retención.

3️⃣ Promoción del Primer Mes (⚠️ Impacto marginal)
Análisis: Quienes ingresaron con descuento promocional en el mes 1 presentan una tasa de cancelación levemente superior (51,71 % vs. 50,00 % sin promoción), pero el promedio de asistencia en el mes 2 entre los usuarios que abandonan es idéntico en ambos grupos (7,5 visitas).

Conclusión: El salto de tarifa del segundo mes no explica por sí solo la fuga; la caída en la frecuencia de asistencia es el verdadero indicador previo a la baja.

4️⃣ Estacionalidad de Verano Dic–Feb (❌ Refutada)
Análisis: Los socios dados de alta en verano no muestran mayor abandono temprano; por el contrario, registran tasas inferiores a los 30 días (10,70 % vs. 11,58 % el resto del año) y a los 60 días (24,58 % vs. 27,54 %), con una permanencia promedio mayor (64,8 días vs. 60,1 días). Los picos de cancelación se concentran en noviembre (100 %), octubre (59,26 %) y marzo (58,70 %).

💡 4. Recomendaciones Accionables (Sistema de Alerta)
Descomprimir la franja crítica (18:00–21:00): Crear planes o beneficios tarifarios para horarios valle (07:00–09:00 y 14:00–17:00) y optimizar la rotación en sala durante la noche.

Implementar alerta temprana por frecuencia de visitas: Monitorear a los socios cuya asistencia caiga por debajo de 8 visitas mensuales durante los primeros 60 días para activar contacto preventivo de los entrenadores.

Rediseñar el acompañamiento en octubre–noviembre y marzo: Reforzar el seguimiento personalizado en los meses de mayor rotación en lugar de limitarse a la entrega administrativa de una rutina.

📁 5. Archivos del Repositorio
PowerFit_Analisis_Churn.pbix: Archivo fuente del modelo y tablero en Power BI Desktop.

powerfit_churn_datos_limpios.xlsx: Base de datos depurada y estructurada.

dashboard_powerfit.png: Vista general del tablero ejecutivo.
