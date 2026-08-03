# Análisis de Ventas y Rentabilidad — Superstore

Proyecto de análisis de datos end-to-end: limpieza y análisis estadístico en Python, y dashboard interactivo en Power BI.

## Objetivo

Analizar el desempeño de ventas de una tienda minorista (retail) para responder: **¿qué factores impactan la rentabilidad del negocio, y qué tan efectiva es la estrategia de descuentos?**

## Fuente de datos

Dataset "Sample_Superstore" — datos de ventas de una tienda minorista en EE.UU. (2014-2017), obtenido de [Kaggle](https://www.kaggle.com/datasets).
Incluye información de pedidos, productos, clientes, ventas, ganancias, descuentos y ubicación geográfica.

## Herramientas utilizadas

- **Python** (Google Colab): `pandas`, `seaborn`, `matplotlib` — limpieza, transformación y análisis exploratorio de datos
- **Power BI**: modelado de datos, medidas DAX, dashboard interactivo

## Proceso

1. **Limpieza de datos**: conversión de tipos de datos, verificación de valores nulos y duplicados, revisión de outliers.
2. **Transformación / Feature Engineering**: creación de columnas como días de envío, margen de ganancia, año/mes de pedido, y categorización de descuento alto.
3. **Análisis exploratorio**: estadística descriptiva por categoría y región, análisis de correlación, identificación de productos más y menos rentables.
4. **Dashboard en Power BI**: reporte interactivo de 4 páginas (Home, Dashboard General, Dashboard de Rentabilidad, Detalle) con medidas DAX personalizadas.

## Insights clave

- **Ventas totales de $2.30M** con una **ganancia total de $286.4K**, resultando en un margen de ganancia general del **~12%**.
- Existe una **correlación negativa (-0.22) entre descuento y ganancia**: a mayor descuento aplicado, menor rentabilidad de la venta.
- Las ventas con **descuento alto (≥20%) representan $1.13M** (casi el 50% de las ventas totales), pero generan una **ganancia neta de -$45K** — es decir, la estrategia de descuentos agresivos está **destruyendo valor** en lugar de generarlo.
- Existen productos específicos con pérdidas consistentes, identificados en el Top 5 de productos menos rentables, que deberían revisarse en cuanto a su política de descuento o precio.

## Vista del Dashboard


![Home](images/home.png)
![General Dashboard](images/general_dashboard.png)
![Profitability Dashboard](images/profitability_dashboard.png)
![General Dashboard](images/details.png)


## Estructura del repositorio

```
superstore-sales-analysis/
├── README.md
├── data/
│   └── Sample_Superstore.xlsx
├── notebooks/
│   └── Proyecto_Superstore.ipynb
├── powerbi/
│   └── Dashboard_Superstore.pbix
└── images/
    └── (capturas del dashboard)
```

## Cómo reproducirlo

1. Clona este repositorio
2. Abre `notebooks/Proyecto_Superstore.ipynb` en Google Colab
3. Sube el archivo de datos (`data/Sample_Superstore.xlsx`) cuando el notebook lo solicite
4. Corre todas las celdas en orden (Runtime → Run All)
5. Abre `powerbi/Superstore_Dashboard.pbix` en Power BI Desktop para explorar el dashboard interactivo

## Autor

[Diego Enrique Cortés Durón] — [www.linkedin.com/in/diego-enrique-cortés-durón-216605237]

