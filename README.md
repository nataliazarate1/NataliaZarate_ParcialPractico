# Detección de fraude bancario con PySpark y Docker

Proyecto de machine learning orientado a detectar transacciones bancarias fraudulentas usando PySpark en un entorno reproducible con Docker.

## Resumen ejecutivo

El objetivo es construir y comparar modelos de clasificación para identificar transacciones potencialmente fraudulentas en un problema con fuerte desbalance de clases. El flujo incluye análisis exploratorio, preparación de datos, entrenamiento de modelos, comparación de métricas y generación de predicciones para un conjunto de prueba.

## Modelos evaluados

- Regresión logística como línea base
- Random Forest
- Elastic Net en PySpark

## Resultados principales

Evaluación interna sobre el conjunto de validación:

| Modelo | Precision | Recall | F1 | AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.2930 | 0.7797 | 0.4259 | 0.9866 |
| Random Forest | 0.8491 | 0.7627 | 0.8036 | 0.9794 |
| Elastic Net | 0.7885 | 0.6949 | 0.7387 | 0.9884 |

El modelo Random Forest obtuvo el mejor F1 en validación, mientras que Elastic Net logró un AUC competitivo y se mantuvo como una alternativa interpretable dentro del análisis.

## Metodología

1. Carga y validación inicial de los datos.
2. Análisis exploratorio para revisar distribución de variables y desbalance de clases.
3. Partición de entrenamiento y validación.
4. Entrenamiento de modelos con PySpark MLlib.
5. Comparación mediante precision, recall, F1 y AUC.
6. Análisis de errores y generación de archivo de predicción.

## Estructura del repositorio

```text
.
├── datos/
│   ├── train.csv
│   ├── test.csv
│   └── sample_submission.csv
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── notebooks/
│   └── parcial_NataliaZarate.ipynb
├── reporte.pdf
├── submission.csv
├── .gitattributes
├── .gitignore
└── README.md
```

## Herramientas utilizadas

- Python
- PySpark
- Spark MLlib
- Docker
- JupyterLab
- scikit-learn
- pandas
- matplotlib
- seaborn

## Ejecución con Docker

Desde la raíz del proyecto:

```bash
docker compose -f docker/docker-compose.yml up --build
```

Luego abrir JupyterLab en:

```text
http://localhost:8888/lab?token=ml2026
```

Ejecutar el notebook principal:

```text
notebooks/parcial_NataliaZarate.ipynb
```

## Datos

Los archivos principales de datos están en `datos/` y se administran con Git LFS debido a su tamaño. Para reproducir el flujo completo se requieren:

- `datos/train.csv`
- `datos/test.csv`
- `datos/sample_submission.csv`

## Valor del proyecto

Este proyecto muestra un flujo completo de machine learning para riesgo/fraude: preparación de datos, modelamiento en PySpark, manejo de clases desbalanceadas, comparación de métricas y generación de predicciones reproducibles en Docker.
