# 🌍 Estrategia de Geo-Pricing, Arbitraje Transfronterizo y Elasticidad de Márgenes: Caso BMW (Europa 2026)

Proyecto de **Pricing Analytics, Inteligencia Competitiva y Modelado Financiero** desarrollado en **Python** (`pandas`, `numpy`, `plotly`) y **SQL**, tomando como caso de estudio el catálogo oficial de **BMW** en 2026. A partir de un dataset construido mediante **extracción propia de datos** en 6 mercados europeos (España, Alemania, Francia, Italia, Portugal y Suiza como *benchmark* neutral), el análisis evalúa la **discriminación geográfica de precios (*Geo-Pricing*)**, la **sensibilidad al precio en segmentos de entrada (CAC/Retención)** y el **impacto de costes regulatorios (Normativa Euro 7)** en los márgenes comerciales.

---

## 💡 Conclusiones Clave e Impacto de Negocio (*Key Insights*)

* **Compresión de Márgenes y Riesgo de Conversión (Impacto Euro 7):** El modelado proyecta que los costes fijos regulatorios y de homologación penalizan de forma desproporcionada a los modelos de acceso (*entry-level*) de la gama. En un entorno comercial o de e-commerce, trasladar este sobrecoste fijo al PVP provoca un salto porcentual drástico en el segmento más sensible al precio, erosionando el margen unitario de BMW y frenando la **adquisición y fidelización de nuevos clientes**.
* **Brechas de Arbitraje Geográfico (*Cross-Border Pricing*):** Se identifican asimetrías críticas entre mercados donde el precio máximo llega a **duplicar o triplicar** el precio de origen, evidenciando ventanas de arbitraje transfronterizo y oportunidades de optimización de tarifas regionales (*Localized Pricing*).
* **Sincronización Macroeconómica Global:** Las matrices de correlación muestran una relación lineal cercana a **1 (~1.0)** entre las estructuras de precios de BMW en los distintos países pese a las diferencias fiscales (IVA e impuestos locales), demostrando una política de fijación de precios centralizada (*Global Base Pricing*) sobre la que se aplican ajustes locales.

---

## 🛠️ Arquitectura del Proyecto y Metodología

El flujo de trabajo abarca desde la recolección y calidad del dato en los portales oficiales de BMW hasta el análisis estadístico, SQL y modelado financiero:

* `docs/`: Informes ejecutivos y catálogos detallados en formato PDF.
* `graphics/`: Visualizaciones interactivas y estáticas generadas con `plotly` para soporte a la toma de decisiones.
* `sql/`: Consultas analíticas en SQL ejecutadas sobre el dataset estructurado para segmentación y comparativas multipaís.
* `ANALISIS_BMW_PRECIOS_2026.ipynb`: Cuaderno principal con ingesta propia, limpieza de *strings*, tratamiento estadístico de *outliers* mediante el **método IQR (Rango Intercuartílico)** y simulaciones financieras.

---

## 📊 Análisis Técnico y Visualizaciones Incluidas

1. **Distribución de Precios por Mercado:** Histogramas comparativos para evaluar la concentración de precios base de BMW y su posicionamiento por país.
2. **Segmentación y Detección de *Outliers* (Método IQR):** *Boxplots* para aislar el comportamiento de los modelos *Ultra-Premium* (gamas M y XM) frente al catálogo general (*core catalog*).
3. **Sincronización de Precios Transfronterizos:** Mapas de calor (*Heatmaps*) de correlación para medir la codependencia tarifaria entre mercados europeos.
4. **Simulación Fiscal y Financiación (*Embedded Finance*):** Modelos lineales de impacto de IVA y simulaciones de financiación indexadas a condiciones reales de **BMW Select** (TAE, TIN y cálculo de cuotas mensuales), clave para estrategias de conversión en productos de ticket alto.

---

## 📄 Documentación y Reportes Ejecutivos

* 📊 [Catálogo de Precios BMW 2026 por Mercado (PDF)](docs/bmw_prices_2026.pdf)
* 📑 [Análisis Completo de Impacto Normativa Euro 7 (PDF)](docs/analisis_precios_bmw_euro7.pdf)


## 📊 Análisis Técnico y Visualizaciones Incluidas

A continuación se muestra una selección de las visualizaciones principales generadas en el estudio *(puedes explorar el resto de gráficas en la carpeta [`graphics/`](graphics/))*:

1. **Distribución de Precios por Mercado:** Histogramas comparativos para evaluar la concentración de precios base de BMW y su posicionamiento por país.
   ![Distribución de Precios por Mercado](graphics/output1.png)

2. **Segmentación y Detección de *Outliers* (Método IQR):** *Boxplots* para aislar el comportamiento de los modelos *Ultra-Premium* (gamas M y XM) frente al catálogo general (*core catalog*).
   ![Segmentación y Outliers IQR](graphics/output2.png)

3. **Sincronización de Precios Transfronterizos:** Mapas de calor (*Heatmaps*) de correlación para medir la codependencia tarifaria entre mercados europeos.
   ![Matriz de Correlación de Precios](graphics/output3.png)

4. **Simulación Fiscal y Financiación (*Embedded Finance*):** Modelos lineales de impacto de IVA y simulaciones de financiación indexadas a condiciones reales de **BMW Select** (TAE, TIN y cálculo de cuotas mensuales), clave para estrategias de conversión en productos de ticket alto.
   ![Simulación Fiscal y Financiación](graphics/output4.png)


