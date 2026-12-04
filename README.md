# Predicción de accidente cerebrovascular (ACV) con datos de un hospital público

Proyecto final. **Modelo nuevo: RUSBoost. Métrica nueva: MCC (coeficiente de correlación de Matthews).**

## Contenido del repositorio
| Archivo / carpeta | Descripción |
|---|---|
| `Proyecto_ACV.ipynb` | Notebook completo y **ya ejecutado** (preprocesamiento, EDA, desbalance, 4 algoritmos, optimización, evaluación, importancia de variables, modelos reducidos, costos, conclusiones, referencias) en inglés dado el contenido del curso. |
| `Informe_Proyecto_ACV.docx` | Informe rápido en inglés |
| `Presentacion_ACV.pptx` | Presentación de 10 minutos en inglés |
| `PublicHospitalDataset.csv` | Base de datos original (codificación cp1252) |
| `figures/` | Figuras generadas por el notebook |
| `results/` | Tablas de métricas, costos y `resultados.json` |
| `requirements.txt` | Dependencias |

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook Examen2_Proyecto_ACV_MDVL.ipynb     # Run All (~6 minutos)
```

El CSV debe estar en la misma carpeta que el notebook. Se lee con `encoding='cp1252'`.
Versiones con las que se ejecutó: Python 3, numpy 2.5.4, pandas 3.0.6, scipy 1.18.1, scikit-learn 1.9.1, matplotlib 3.11.2, seaborn 0.13.2. Semilla global = 42 (resultados reproducibles).

## Nota técnica

El notebook usa solo numpy, pandas, scipy, scikit-learn, matplotlib y seaborn. El remuestreo (ROS, RUS, SMOTE), el modelo RUSBoost y la optimización bayesiana (proceso gaussiano + Mejora Esperada) están implementados en el propio notebook. Si `imbalanced-learn` está instalado, una celda opcional compara la implementación propia de RUSBoost contra `RUSBoostClassifier`.

## Resumen de resultados

- 5 102 pacientes tras la limpieza; 247 con ACV (4.8 %).
- Estrategia contra el desbalance elegida (test de Friedman + Wilcoxon-Holm): Random Under-Sampling.
- Mejor algoritmo por MCC en validación: RUSBoost (MCC val 0.275, prueba 0.258), sin diferencia estadística clara con la regresión logística.
- Variables más importantes: age, bmi, smoking. Con solo ellas el desempeño es casi igual (RUSBoost: MCC prueba 0.285).
