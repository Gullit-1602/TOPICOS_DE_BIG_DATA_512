# Proyecto 3er Parcial — Taxis y movilidad de fin de semana en NYC (2025)

Leonardo Efrain Jaramillo Reynoso · Matrícula 81729 · Grupo 512

**Dashboard:** [Taxis fin de semana NYC 2025 (Tableau Public)](https://public.tableau.com/app/profile/leonardo.reynoso6225/viz/TaxisfindesemanaNYC2025-JaramilloLeonardo/Dashboardtaxisfindesemana2025)

## Problemática

¿Cómo cambiaron los patrones de los taxis amarillos y verdes de Nueva York en fines de semana durante 2025?

La TLC publica cerca de 45 millones de viajes al año en 24 archivos Parquet mensuales, con registros nulos, duplicados y valores imposibles. Además, comparar totales engaña: un mes tiene unos 22 días laborales y solo unos 8 de fin de semana.

## Solución

- **Databricks:** ingesta de los 24 Parquet y el catálogo de zonas a un volumen de Unity Catalog. Arquitectura medallion en Delta (bronze → silver → gold) con 8 reglas de limpieza, integración con fechas y zonas, y agregados en PySpark y SQL.
- **Tableau Public:** 4 visualizaciones con filtros globales. Muestran la demanda mensual, los viajes promedio por día (laboral vs fin de semana), las horas pico y la duración promedio por servicio.

## Hallazgos

- 44,560,111 viajes válidos: 44.0 M amarillos y 0.55 M verdes.
- El amarillo hace un poco más de viajes por día en fin de semana (122,268 contra 119,897). El verde hace menos (1,262 contra 1,609).
- El cambio principal está en la hora. La madrugada (0–4 h) pasa de 4.4 % a 17.3 % de los viajes en amarillos y de 2.6 % a 9.7 % en verdes. La hora de entrada (7–9 h) cae a la mitad.
- En fin de semana los viajes duran de 1 a 1.5 minutos menos.

## Contenido

- `jaramillo_leonardo_proyecto_taxis_2025.ipynb`: notebook de Databricks con el flujo completo y sus resultados.
- `datos_tableau/`: CSV exportados desde la capa gold que usa el dashboard.

Fuente: [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) (Yellow y Green Taxi 2025).
