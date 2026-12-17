# Análisis de Churn y Retención Temprana — PowerFit

 Presentación

¡Hola! Soy **Valentino Estevez Nuñez**, analista de datos en formación con enfoque práctico en **limpieza y estandarización de datos (Excel, SQL, Power Query y Python)**, **modelado y visualización en Power BI**, y **control/organización de registros operativos.

Me gusta trabajar sobre datos reales y desprolijos para transformar planillas crudas en información clara, auditable y útil para tomar decisiones. En este proyecto abordo la fuga temprana de socios de **PowerFit**, conectando el diagnóstico técnico (ETL, consultas y métricas DAX) con acciones concretas de retención para el negocio.

* **Ubicación:** Salto, Uruguay
* **Herramientas principales:** Excel · SQL · Power BI (Power Query / DAX) · Python
* **Contacto / Perfil:** `[Agregá aquí tu enlace de LinkedIn, GitHub o correo]`

---

## 📌 1. Contexto del Negocio y Objetivo

Durante el último trimestre, el gimnasio **PowerFit** registró un incremento crítico en su tasa de cancelación, superando el **40 % en los primeros 60 días** posteriores al alta y generando una pérdida proyectada estimada en **USD 2.000** de ingresos recurrentes.

* **Problema de negocio:** Alta rotación temprana de socios nuevos sin un mecanismo preventivo que detecte señales de abandono antes de la baja efectiva.
* **Objetivo principal:** Identificar los patrones operativos, comerciales y de comportamiento que explican la fuga temprana de socios para diseñar un sistema de alerta y retención basado en datos.

---

## 🛠️ 2. Flujo de Trabajo y Preparación de Datos (ETL)

El procesamiento se dividió en tres etapas secuenciales para garantizar trazabilidad, consistencia de tipos y calidad analítica:

### Fase 1: Limpieza y Estandarización (Excel)
* Separación de nombres y apellidos y reordenamiento estructural de columnas.
* Unificación de formatos de fecha (`fecha_alta`, `fecha_baja`) y corrección de errores de tipeo e inconsistencias de mayúsculas/minúsculas.
* Tratamiento de celdas vacías mediante reemplazo estandarizado por `N/A`, ajuste de tipos numéricos/decimales y estructuración como tabla (`powerfit_churn_datos_limpios`).

### Fase 2: Exploración y Validación de Hipótesis (SQL)
* Segmentación y agrupación por franjas horarias, asignación de rutinas, promociones de ingreso y estacionalidad de altas.
* Cálculo de métricas de permanencia (bajas a **30** y **60 días**) y frecuencia de asistencia (`Prom_Visitas_Mes1` y `Prom_Visitas_Mes2`).

### Fase 3: Modelado, DAX y Visualización Ejecutiva (Power BI)
* Depuración final en **Power Query** (eliminación de registros inconsistentes y normalización de tipos de datos), consolidando una base auditada de **1.137 socios** (**577 bajas**, equivalente a una tasa de abandono del **50,75 %**).
* Diseño de tablero ejecutivo en **paleta oscura** con acentos visuales en puntos críticos de fuga y retención.

### Medidas DAX Implementadas

```dax
Total Socios = COUNTROWS('datos limpios')
Total Cancelados = CALCULATE(COUNTROWS('datos limpios'), 'datos limpios'[estado_socio] = "Cancelado")
% Cancelacion = DIVIDE([Total Cancelados], [Total Socios], 0)
Prom Dias Rutina = AVERAGE('datos limpios'[dias_hasta_rutina])
🔍 4. Evaluación de Hipótesis y Hallazgos Clave
1️⃣ Horarios Pico y Saturación — ✅ Validada
Análisis: La franja de 18:00 a 21:00 concentra el mayor volumen de socios y presenta la tasa de cancelación más alta del gimnasio: 56,31 % en la base final (54,91 % en la exploración inicial), frente al 47,18 % del turno mañana (07:00–09:00) y 48,06 % de la tarde (14:00–17:00).

Conclusión: La congestión y los tiempos de espera en hora pico son el principal detonante operativo de abandono.

2️⃣ Asignación de Rutina y Onboarding — ❌ Refutada como factor único
Análisis: Contar con una rutina asignada no reduce por sí sola la tasa de cancelación (52,81 % con rutina frente a 48,59 % sin rutina en el tablero final; distribución cercana al 50/50 en socios activos). Asimismo, la demora promedio hasta la entrega ronda los 10 días tanto en socios activos como en cancelados.

Conclusión: Entregar una planilla inicial sin seguimiento posterior no garantiza retención.

3️⃣ Promoción del Primer Mes — ⚠️ Impacto marginal
Análisis: Quienes ingresaron con descuento promocional en el mes 1 registran una tasa de cancelación levemente superior (51,71 % vs. 50,00 % sin promoción), pero el promedio de asistencia en el mes 2 entre los socios que abandonan es idéntico en ambos grupos (7,5 visitas).

Conclusión: El salto de tarifa del segundo mes no explica por sí solo la fuga; la caída en la frecuencia de asistencia es el verdadero indicador previo a la baja.

4️⃣ Estacionalidad de Verano (Dic–Feb) — ❌ Refutada
Análisis: Los socios dados de alta en verano no muestran mayor abandono temprano; por el contrario, registran tasas inferiores a los 30 días (10,70 % vs. 11,58 % el resto del año) y a los 60 días (24,58 % vs. 27,54 %), con una permanencia promedio mayor (64,8 días vs. 60,1 días). Los picos de cancelación se concentran en noviembre (100 %), octubre (59,26 %) y marzo (58,70 %).

Conclusión: El verano no es el período crítico de fuga; la atención debe enfocarse en los picos estacionales detectados.

💡 5. Recomendaciones Accionables (Sistema de Alerta)
Descomprimir la franja crítica (18:00–21:00): Crear planes o beneficios tarifarios para horarios valle (07:00–09:00 y 14:00–17:00) y optimizar la rotación en sala durante la noche.

Implementar alerta temprana por frecuencia de visitas: Monitorear a los socios cuya asistencia caiga por debajo de 8 visitas mensuales durante los primeros 60 días para activar contacto preventivo de los entrenadores.

Rediseñar el acompañamiento en octubre–noviembre y marzo: Reforzar el seguimiento personalizado en los meses de mayor rotación en lugar de limitarse a la entrega administrativa de una rutina.

📁 6. Archivos del Repositorio
proyecto churn.pbix: Archivo fuente del modelo de datos y tablero en Power BI Desktop.

powerfit_churn_limpio_proyecto1.xlsx: Base de datos depurada y estructurada.

dashboard.png: Vista general del tablero ejecutivo.

README.md: Documentación completa del proyecto, metodología, hallazgos y plan de acción.
