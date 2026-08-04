# 🏦 Banco del Río — Análisis Financiero Semestral

> Proyecto de análisis financiero bancario desarrollado con Python y Tableau. Cubre el período **enero 2023 – junio 2025** e integra indicadores de calidad de cartera, rentabilidad, liquidez y eficiencia operativa.

---

## 📌 Contexto

Este repositorio contiene el análisis completo de los KPIs estratégicos del **Banco del Río**, una entidad financiera argentina con presencia en 10 provincias. El proyecto fue desarrollado en el marco del área de Data Analytics del banco con el objetivo de generar visibilidad ejecutiva sobre la salud financiera de la institución, identificar señales de alerta tempranas y apoyar la toma de decisiones a nivel gerencial.

---

## 📊 Resultados Clave (Junio 2025)

| Indicador | Valor | Meta | Estado |
|---|---|---|---|
| NPL Ratio (Morosidad) | 3,38% | < 3,0% | ⚠️ Por encima |
| ROE | 13,76% | 15,0% | 🔶 En desarrollo |
| ROA | 1,47% | 1,5% | 🔶 Cerca de meta |
| NIM (Margen de Interés Neto) | 5,89% | — | ✅ Sólido |
| LDR (Liquidez) | 84,25% | — | ✅ Estable |
| Ratio de Eficiencia | 45,23% | < 42% | ⚠️ A mejorar |

---

## 🗂️ Estructura del Repositorio

```
banco-del-rio-analisis/
│
├── data/
│   ├── clientes.csv              # Dataset de clientes (500 registros)
│   ├── prestamos.csv             # Cartera de préstamos (528 registros)
│   └── kpis_mensuales.hyper      # Fuente Tableau con KPIs mensuales (30 meses)
│
├── dashboards/
│   ├── DASHBOARD_EJECUTIVO_INTEGRADO__2x3_.png
│   ├── HEATMAP_TIPO_DE_PRÉSTAMO_VS_SEGMENTO.png
│   ├── LOAN-TO-DEPOSIT_VS_RATIO_DE_EFICIENCIA.png
│   └── ROE_Y_ROA_LADO_A_LADO_CON_METAS.png
│
├── reports/
│   └── resumen_ejecutivo_jun2025.md   # Resumen ejecutivo para gerencia
│
└── README.md
```

---

## 🗃️ Descripción de los Datasets

### `clientes.csv` — 500 registros · 10 columnas
Contiene la base de clientes activos e inactivos del banco.

| Columna | Descripción |
|---|---|
| `cliente_id` | Identificador único (`CLI-XXXXX`) |
| `nombre` / `apellido` | Datos del titular |
| `segmento` | Retail · Premium · Private Banking · Corporate |
| `provincia` | 10 provincias de Argentina |
| `fecha_alta` | Fecha de incorporación al banco |
| `edad` | Edad del cliente |
| `ingresos_anuales` | Ingresos declarados en ARS |
| `score_crediticio` | Score interno (0–1000) |
| `estado` | Activo / Inactivo |

---

### `prestamos.csv` — 528 registros · 11 columnas
Detalle de la cartera de financiamientos otorgados.

| Columna | Descripción |
|---|---|
| `prestamo_id` | Identificador único (`PRE-XXXXX`) |
| `cliente_id` | Relación con `clientes.csv` |
| `tipo_prestamo` | Tarjeta de Crédito · Hipotecario · Empresario · Personal · Prendario |
| `monto_original` | Capital otorgado en ARS |
| `tasa_interes` | Tasa nominal anual (formato decimal) |
| `plazo_meses` | Duración del crédito |
| `fecha_desembolso` | Fecha de acreditación |
| `estado` | Vigente · En Mora · Cancelado · Refinanciado · Vencido |
| `dias_mora` | Días de atraso al corte |
| `garantia` | Sin garantía · Inmueble · Vehículo · Aval |
| `monto_mora` | Saldo vencido en ARS |

---

### `kpis_mensuales.hyper` — 30 meses · 20 columnas
Fuente de datos Tableau con series mensuales de KPIs financieros. Cubre activos, préstamos, depósitos, resultados netos, ingresos por intereses y comisiones, ratios de morosidad, rentabilidad, liquidez y eficiencia.

> Para trabajar con este archivo en Python, exportarlo desde Tableau Public como `.csv` o usar la librería [`pantab`](https://pantab.readthedocs.io/).

---

## 📈 Visualizaciones

### Tablero Ejecutivo Semestral (2×3)
Vista integrada de los 6 KPIs principales con evolución mensual: NPL Ratio, ROE, ROA, NIM, LDR y Ratio de Eficiencia.

![Dashboard Ejecutivo](dashboards/DASHBOARD_EJECUTIVO_INTEGRADO__2x3_.png)

---

### Concentración de Crédito: Tipo vs Segmento
Heatmap que cruza los 5 tipos de financiamiento con los 4 segmentos de clientes. Permite identificar dónde se concentra el riesgo crediticio.

![Heatmap](dashboards/HEATMAP_TIPO_DE_PRÉSTAMO_VS_SEGMENTO.png)

> 📍 **Hallazgo clave:** Tarjeta de Crédito + Retail = 60 clientes en mora. Es la combinación de mayor exposición.

---

### LDR vs Ratio de Eficiencia
Evolución superpuesta del índice de liquidez estructural y la eficiencia operativa. Permite detectar si mayor presión de costos coincide con períodos de menor liquidez.

![LDR vs Eficiencia](dashboards/LOAN-TO-DEPOSIT_VS_RATIO_DE_EFICIENCIA.png)

---

### ROE y ROA vs Metas
Comparación mes a mes de la rentabilidad sobre capital y activos, con línea de referencia para las metas institucionales (ROE 15% | ROA 1,5%).

![ROE y ROA](dashboards/ROE_Y_ROA_LADO_A_LADO_CON_METAS.png)

---

## ⚙️ Requisitos

```bash
python >= 3.10
pandas
matplotlib
seaborn
tableau-hyper (opcional, para trabajar el .hyper directamente)
```

Instalación de dependencias:

```bash
pip install pandas matplotlib seaborn
# Opcional:
pip install pantab
```

---

## 🚀 Cómo usar este repositorio

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/banco-del-rio-analisis.git
cd banco-del-rio-analisis

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Explorar los datos
python3 -c "import pandas as pd; print(pd.read_csv('data/clientes.csv').describe())"
```

---

## 📝 Notas

- Los datos son **sintéticos** y fueron generados para fines de análisis interno. No representan información real de clientes.
- El período de análisis va de **enero 2023 a junio 2025** (30 meses, 30 filas de KPIs mensuales).
- Las metas institucionales referenciadas (ROE 15%, ROA 1,5%) corresponden a los objetivos estratégicos definidos para el ejercicio fiscal.

---

## 👤 Autor

**Juani** — Senior Data Analyst · Banco del Río  
Área de Analytics & Business Intelligence · Zona Norte, Buenos Aires

---

*Última actualización: Junio 2025*
