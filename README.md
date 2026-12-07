# Proyecto-Final-Siniestros-Viales
Proyecto final de Elementos de Aprendizaje de Máquina y Big Data (UPSO). Análisis descriptivo de siniestros viales en CABA (2019–2025), zonificación con K-means y modelos de clasificación para estimar el riesgo de lesiones graves o mortales

# Siniestros viales en la Ciudad de Buenos Aires (2019–2025)

Proyecto final de la materia **Elementos de Aprendizaje de Máquina y Big Data** – Universidad Provincial del Sudoeste (UPSO).

**Grupo 15:** Pistan Liliana, Almazan Alejandro y Monleón Lucrecia.

## Objetivo
Analizar los siniestros viales registrados en la Ciudad Autónoma de Buenos Aires entre 2019 y 2025 para entender cuándo y dónde ocurren, quiénes son las víctimas más afectadas y qué factores aumentan el riesgo de sufrir lesiones graves o mortales.

## Datos
Dataset abierto **«Siniestros viales»** del portal Buenos Aires Data (Gobierno de la Ciudad):
- `siniestros_viales_hechos.csv`: una fila por siniestro (65.818 registros).
- `siniestros_viales_victimas.csv`: una fila por víctima (75.197 registros).

Ambos archivos se unen por `id_siniestro`. El notebook los descarga automáticamente desde el portal.

## Qué se hizo
1. **Limpieza y preprocesamiento:** unificación de categorías, controles de calidad y análisis de valores faltantes.
2. **Análisis descriptivo:** evolución anual, patrones por día y hora, comunas, tipo de vía, modo de desplazamiento, edad y sexo.
3. **Aprendizaje no supervisado:** K-means sobre las coordenadas para dividir la ciudad en 6 zonas y comparar su densidad de siniestros y su gravedad.
4. **Aprendizaje supervisado:** Regresión Logística, Árbol de Decisión y KNN para predecir si una víctima resulta grave o mortal, con validación cruzada agrupada por siniestro y ajuste de hiperparámetros con GridSearchCV.

## Resultados principales
- La gravedad aumenta en la madrugada, en autopistas y en peatones, motociclistas y personas mayores de 75 años.
- El centro de la ciudad concentra la mayor densidad de siniestros (520,6 por km²), pero con menor proporción de casos graves.
- El mejor modelo fue la **Regresión Logística**, con un **AUC de 0,700** en el conjunto de test.

## Archivos
- `Proyecto_Final_Pistan_Almazan_Monleon.ipynb`: notebook completo y reproducible.
- `Proyecto_Final_Pistan_Almazan_Monleon.pdf`: informe final.

## Cómo ejecutarlo
Abrir el notebook en Google Colab y ejecutar **Entorno de ejecución → Ejecutar todo**.

**Herramientas:** Python, pandas, NumPy, matplotlib, seaborn, SciPy y scikit-learn.
