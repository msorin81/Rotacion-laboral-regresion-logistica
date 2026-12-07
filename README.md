# Rotación laboral: análisis exploratorio y modelos de clasificación

Proyecto de ciencia de datos en Python que busca predecir qué empleados tienen mayor probabilidad de **rotar** (dejar la empresa), a partir de variables demográficas, laborales y de satisfacción.

## Contenido

| Archivo | Descripción |
|---|---|
| `RotaciónLaboral.ipynb` | Notebook con todo el análisis |
| `RotaciónTrabajo.xlsx` | Datos de origen (un empleado por fila; variable objetivo `Rotacion`: Si/No) |

## Etapas del análisis

1. **Carga y limpieza:** se elimina la fila de totales, se renombran las columnas y se convierte la variable objetivo a binaria (1 = rota, 0 = permanece).
2. **Análisis exploratorio:** estadísticas descriptivas, distribuciones, correlaciones y detección de multicolinealidad.
3. **Preprocesamiento:** `ColumnTransformer` con `StandardScaler` para las variables numéricas y `OneHotEncoder` para las categóricas, dentro de un `Pipeline`.
4. **Modelos:** regresión logística, árbol de decisión, random forest y gradient boosting, evaluados con validación cruzada estratificada.
5. **Evaluación:** matrices de confusión, métricas (accuracy, precision, recall, F1) y ajuste del umbral de decisión.
6. **Interpretación:** coeficientes de la regresión logística e importancia por permutación.
7. **Aplicación:** lista de los empleados con mayor probabilidad de rotar, para Recursos Humanos.

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook RotaciónLaboral.ipynb
```

## Tecnologías

Python · pandas · NumPy · matplotlib · seaborn · SciPy · scikit-learn
