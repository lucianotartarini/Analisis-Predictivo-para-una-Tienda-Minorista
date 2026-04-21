# 📊 Análisis Predictivo para una Tienda Minorista

Modelo predictivo de ventas desarrollado en Python para ayudar a una tienda minorista a tomar decisiones basadas en datos sobre inventario, personal y marketing.

---

## 🎯 Objetivo

Pronosticar el total de ventas del próximo mes utilizando datos históricos diarios, comparando distintos algoritmos de Machine Learning para encontrar el modelo con mejor desempeño.

---

## 📁 Estructura del proyecto

```
├── Análisis_Predictivo_para_una_Tienda_Minorista.ipynb
├── Ventas.csv
└── README.md
```

---

## 🔄 Pipeline del proyecto

1. **Preparación de datos** — Carga del dataset, conversión de fechas y normalización con `MinMaxScaler`
2. **EDA** — Análisis de distribución de ventas, impacto de días festivos, promociones y día de la semana
3. **Selección de modelo** — Comparación de tres algoritmos: Regresión Lineal, Árbol de Decisión y Random Forest
4. **Entrenamiento y evaluación** — Entrenamiento con 80/20 split, visualización de predicciones vs valores reales
5. **Conclusiones y recomendaciones** — Insights de negocio accionables para la tienda

---

## 🛠️ Tecnologías utilizadas

- **Python 3**
- **pandas** — Manipulación y análisis de datos
- **NumPy** — Operaciones numéricas
- **scikit-learn** — Modelos de ML y preprocesamiento
- **Matplotlib / Seaborn** — Visualizaciones

---

## 📈 Modelos comparados

| Modelo | Tipo |
|---|---|
| Regresión Lineal | Baseline, interpretable |
| Árbol de Decisión | No lineal, explícito |
| Random Forest | Ensemble, mayor robustez |

---

## 💡 Principales hallazgos

- Los días festivos y las promociones muestran impacto significativo en el volumen de ventas
- El modelo de Regresión Lineal captura bien la tendencia general de ventas
- Se identificaron patrones por día de la semana útiles para planificación de personal

## 📌 Recomendaciones de negocio derivadas

- **Inventario**: Anticipar stock adicional en fechas festivas
- **Personal**: Ajustar turnos según día de la semana, no solo por promociones
- **Marketing**: Concentrar campañas en los períodos de mayor demanda detectados

---

## 🚀 Cómo ejecutar

1. Clonar el repositorio
2. Instalar dependencias:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```
3. Abrir el notebook:
```bash
jupyter notebook Análisis_Predictivo_para_una_Tienda_Minorista.ipynb
```

---

## 👤 Autor

Proyecto desarrollado como parte de la formación en Data Science y Machine Learning con Python.
