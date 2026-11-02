# NovaRetail+ Data Project

Correlational analysis of NovaRetail+ customer behaviour and annual revenue, for the close of 2024.

## Question
What customer behaviour factors are most strongly associated with annual revenue? This is an exploratory, correlational analysis. Correlation is not causation.

## Dataset
`novaretail_comportamiento_clientes_2024.csv` — 15,000 rows, 12 columns, no nulls in the exploration. Columns include age, income level, visits per month, purchases per month, targeted advertising spend, satisfaction (1–5), premium membership (0/1), churn (0/1), device type, region, and annual revenue.

Region counts shown: North 4,395; West 3,810; South 3,726; East 3,069.

## Tools
Python, Pandas, NumPy, Seaborn, Matplotlib, SciPy, Jupyter Notebook.

## What I did
Load and explore the data, check categorical distributions, build heatmaps and scatter plots, and test associations with Pearson and Spearman correlations, point-biserial correlation for binary variables, and Cramér's V for categorical pairs.

## Key findings — computed outputs
Correlation with annual revenue:

| Variable | Pearson | Spearman |
|---|---:|---:|
| Purchases per month | 0.97 | 0.97 |
| Visits per month | 0.34 | 0.32 |
| Targeted advertising spend | 0.20 | 0.18 |
| Income level | 0.02 | 0.03 |

- Premium membership vs annual revenue, point-biserial: 0.09.
- Cramér's V: device type vs region 0.01; device type vs premium membership 0.02; region vs premium membership 0.01 — low association between those categorical variables.
- Finding 1: customers with more purchases tend to generate higher revenue. Business implication: strategies to encourage purchase frequency, for example promotions or loyalty programmes. This does not prove that increasing purchases causes higher income.
- Finding 2: higher platform interaction (visits) is associated with higher revenue. Business implication: campaigns to encourage recurring visits, for example personalised notifications or dynamic content. Visits alone cannot be said to generate income.

## Limitations and next steps
- Correlation is not causation.
- Some variables may be influenced by external factors not in the dataset.
- Results depend only on the available data.
- Next steps: further segmentation by region and device type, predictive models for annual revenue, and controlled experiments to evaluate possible causal relationships.

## How to run
Open the `.ipynb` in Jupyter or Colab and run all cells.

---

## Versión en español

# Proyecto de Datos NovaRetail+

Análisis correlacional del comportamiento de los clientes de NovaRetail+ y del ingreso anual, para el cierre de 2024.

## Pregunta
¿Qué factores de comportamiento de los clientes están más fuertemente asociados con el ingreso anual? Este es un análisis exploratorio y correlacional. La correlación no es causalidad.

## Conjunto de datos
`novaretail_comportamiento_clientes_2024.csv` — 15,000 filas, 12 columnas, sin valores nulos en la exploración. Las columnas incluyen edad, nivel de ingreso, visitas por mes, compras por mes, gasto en publicidad dirigida, satisfacción (1–5), membresía premium (0/1), baja (0/1), tipo de dispositivo, región e ingreso anual.

Recuentos por región mostrados: Norte 4,395; Oeste 3,810; Sur 3,726; Este 3,069.

## Herramientas
Python, Pandas, NumPy, Seaborn, Matplotlib, SciPy, Jupyter Notebook.

## Qué hice
Cargar y explorar los datos, verificar las distribuciones categóricas, construir mapas de calor y gráficos de dispersión, y probar asociaciones con correlaciones de Pearson y Spearman, correlación punto-biserial para variables binarias y V de Cramér para pares categóricos.

## Hallazgos clave — resultados calculados
Correlación con el ingreso anual:

| Variable | Pearson | Spearman |
|---|---:|---:|
| Compras por mes | 0.97 | 0.97 |
| Visitas por mes | 0.34 | 0.32 |
| Gasto en publicidad dirigida | 0.20 | 0.18 |
| Nivel de ingreso | 0.02 | 0.03 |

- Membresía premium frente al ingreso anual, punto-biserial: 0.09.
- V de Cramér: tipo de dispositivo frente a región 0.01; tipo de dispositivo frente a membresía premium 0.02; región frente a membresía premium 0.01 — baja asociación entre esas variables categóricas.
- Hallazgo 1: los clientes con más compras tienden a generar mayores ingresos. Implicación empresarial: estrategias para fomentar la frecuencia de compra, por ejemplo promociones o programas de fidelización. Esto no demuestra que aumentar las compras cause mayores ingresos.
- Hallazgo 2: una mayor interacción con la plataforma (visitas) está asociada con mayores ingresos. Implicación empresarial: campañas para fomentar visitas recurrentes, por ejemplo notificaciones personalizadas o contenido dinámico. No se puede afirmar que las visitas por sí solas generen ingresos.

## Limitaciones y próximos pasos
- La correlación no es causalidad.
- Algunas variables pueden estar influidas por factores externos no incluidos en el conjunto de datos.
- Los resultados dependen únicamente de los datos disponibles.
- Próximos pasos: mayor segmentación por región y tipo de dispositivo, modelos predictivos para el ingreso anual y experimentos controlados para evaluar posibles relaciones causales.

## Cómo ejecutar
Abrir el `.ipynb` en Jupyter o Colab y ejecutar todas las celdas.
