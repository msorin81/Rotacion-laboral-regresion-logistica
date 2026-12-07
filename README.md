# 👥 Rotación laboral: ¿quién se va de la empresa y por qué?

Modelo de **clasificación** en Python que estima la probabilidad de que un empleado **rote** (deje la empresa), identifica los factores que más influyen y segmenta al personal en niveles de riesgo para orientar acciones de retención de Recursos Humanos.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## 📌 Resultados principales

| | |
|---|---|
| **Datos** | 1.470 empleados · 23 variables (demográficas, laborales y de satisfacción) |
| **Tasa de rotación** | 16,1 % (237 de 1.470): clases desbalanceadas |
| **Mejor modelo** | Regresión logística con `class_weight="balanced"` |
| **ROC-AUC** | 0,829 en validación cruzada · **0,824 en prueba** |
| **Umbral de decisión** | 0,60 (ajustado para equilibrar recall y precisión) |
| **Factor de mayor riesgo** | Hacer **horas extra** multiplica por **≈ 4,7** las chances de rotar |
| **Uso práctico** | En el grupo de **riesgo alto** rota el **49 %**, frente a **4 %** en riesgo bajo |

---

## 🔍 1. ¿Qué variables se asocian con la rotación?

Se aplicaron pruebas de **Mann-Whitney U** (variables numéricas) y **Chi-cuadrado con V de Cramér** (categóricas). Las variables más asociadas son las **horas extra**, el **cargo**, la **experiencia**, el **ingreso mensual**, la **antigüedad**, la **edad** y el **estado civil**.

![Ranking de variables](img/03_ranking_variables.png)

> No resultaron significativas (p > 0,05): educación, género, % de aumento salarial y rendimiento laboral.

---

## 🤖 2. Comparación de modelos

Los cuatro modelos se entrenaron dentro de un `Pipeline` (escalado + one-hot) y se evaluaron con **validación cruzada estratificada de 5 pliegues** sobre el 75 % de los datos, y luego en un conjunto de prueba independiente (25 %).

| Modelo | ROC-AUC (CV) | PR-AUC (CV) | ROC-AUC (prueba) | Recall (prueba) |
|---|:---:|:---:|:---:|:---:|
| **Regresión logística** | **0,829 ± 0,046** | **0,607** | **0,824** | **0,678** |
| Gradient Boosting | 0,807 ± 0,030 | 0,553 | 0,783 | 0,220 |
| Random Forest | 0,795 ± 0,026 | 0,541 | 0,774 | 0,271 |
| Árbol de decisión | 0,694 ± 0,026 | 0,349 | 0,732 | 0,644 |

![Curvas ROC y Precisión-Recall](img/05_curvas_roc_pr.png)

> ⚠️ **La accuracy engaña:** Gradient Boosting logra un 85 % de accuracy, pero solo detecta el 22 % de quienes realmente se van. Con 84 % de empleados que no rotan, un modelo que siempre dijera "no rota" ya acertaría el 84 %. Por eso se priorizaron **ROC-AUC, PR-AUC y recall**.

---

## 🎯 3. Ajuste del umbral de decisión

El umbral por defecto (0,5) genera muchas falsas alarmas porque `class_weight="balanced"` infla las probabilidades de la clase minoritaria. Se evaluaron umbrales por **Youden J (0,63)**, **máximo F1 (0,68)** y **mínimo costo (0,63)**, y se eligió **0,60** como punto de equilibrio.

![Matrices de confusión](img/07_modelo_final_umbral.png)

| Umbral | Detectados (VP) | No detectados (FN) | Falsas alarmas (FP) | Recall | Precisión | F1 | Accuracy |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0,50 | 40 | 19 | 59 | 0,68 | 0,40 | 0,51 | 0,79 |
| **0,60** | **34** | **25** | **35** | **0,58** | **0,49** | **0,53** | **0,84** |

Con 0,60 se reducen las falsas alarmas en un **41 %** (de 59 a 35), a cambio de perder 6 detecciones.

---

## 💡 4. ¿Qué aumenta o reduce el riesgo de rotar?

Coeficientes de la regresión logística (naranja = aumenta el riesgo, verde = lo reduce):

![Coeficientes del modelo](img/08_odds_ratios.png)

| Aumenta el riesgo | Odds ratio | | Reduce el riesgo |
|---|:---:|---|---|
| Hace horas extra | **4,7×** | | No viaja por trabajo |
| Cargo: técnico de laboratorio | 3,6× | | Viaja rara vez |
| Formación en humanidades | 2,7× | | Más años con el mismo jefe |
| Cargo: representante de ventas | 2,5× | | Mayor satisfacción ambiental y laboral |
| Departamento de ventas | 2,4× | | Mayor edad |
| Estado civil: soltero | 2,3× | | Estado civil: divorciado |

La **importancia por permutación** confirma que las **horas extra** son, por amplio margen, la variable de la que más depende el modelo, seguidas del estado civil y los años desde la última promoción.

---

## 🚦 5. Segmentación por nivel de riesgo

Los empleados del conjunto de prueba se clasificaron en tres niveles según su probabilidad de rotar:

| Nivel de riesgo | Empleados | % del total | Rotaron realmente | Tasa real |
|---|:---:|:---:|:---:|:---:|
| 🟢 Bajo | 202 | 55 % | 8 | **4 %** |
| 🟡 Medio | 97 | 26 % | 17 | **18 %** |
| 🔴 Alto | 69 | 19 % | 34 | **49 %** |

![Rotación por nivel de riesgo](img/10_niveles_riesgo.png)

Al enfocar las acciones de retención en el **19 %** de empleados de riesgo alto, RR. HH. llega al **58 %** de quienes efectivamente se van.

---

## 🧭 Recomendaciones

1. **Revisar la carga de horas extra**, el factor de mayor peso en el modelo.
2. **Prestar atención a los cargos de representante de ventas y técnico de laboratorio**, los de mayor riesgo; además, quienes rotan tienen en promedio un ingreso mensual menor.
3. **Crear planes de carrera para empleados jóvenes, solteros y con poca antigüedad.**
4. **Usar la lista de riesgo alto** como herramienta de priorización, no de decisión automática.

**Limitaciones:** asociación no implica causalidad; los costos de error (FN = 5, FP = 1) son supuestos; conviene reentrenar el modelo periódicamente.

---

## 🗂️ Estructura del repositorio

```
├── RotaciónLaboral.ipynb   # Notebook con todo el análisis
├── RotaciónTrabajo.xlsx    # Datos de origen
├── img/                    # Gráficas usadas en este README
├── requirements.txt
└── README.md
```

## ▶️ Cómo ejecutarlo

```bash
git clone https://github.com/msorin81/Rotacion-laboral-regresion-logistica.git
cd Rotacion-laboral-regresion-logistica
pip install -r requirements.txt
jupyter notebook RotaciónLaboral.ipynb
```

---

**Autor:** Oscar Mauricio Montaño · [GitHub](https://github.com/msorin81)
