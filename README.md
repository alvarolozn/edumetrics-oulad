# EduMetrics — Student Retention & Engagement Analytics

Análisis de retención, participación y rendimiento estudiantil usando el dataset público **OULAD** (*Open University Learning Analytics Dataset*, licencia CC BY 4.0).

## Stack actual
- **Base de datos:** PostgreSQL (Supabase Free Tier)
- **Cliente SQL:** DBeaver Community
- **ETL (en progreso):** Python + Pandas

## Estado del proyecto
- [x] Diseño y creación del esquema `oulad_raw` (6 tablas relacionales en PostgreSQL)
- [x] Carga de los 6 CSV base (`courses`, `assessments`, `vle`, `student_info`, `student_registration`, `student_assessment`)
- [ ] ETL en Python para agregar `studentVle.csv` (>10M filas) a nivel semanal
- [ ] Limpieza y consultas analíticas SQL
- [ ] Dashboard / API



posiblemente se agregue un frontend con el fin de visualizar los datos de la mejor forma 

## Datos
Los archivos CSV originales no se incluyen en este repositorio por tamaño. Descárgalos desde [UCI Machine Learning Repository — OULAD](https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset) y colócalos en `data/`.
