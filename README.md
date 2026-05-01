# NataliaZarate_ParcialPractico

Parcial práctico de `Machine Learning` para detección de fraude bancario con `PySpark` y `Docker`.

**Estudiante:** Natalia Zárate  
**Curso:** Estadística  
**Modelo asignado:** Elastic Net en PySpark

## Descripción

Este repositorio contiene la solución del parcial práctico de detección de fraude bancario. El desarrollo se concentra en un notebook de `Jupyter` ejecutado dentro de `Docker`, donde se realiza:

- carga y revisión de los datos
- análisis descriptivo y EDA
- tratamiento del desbalance de clases
- comparación de tres modelos de clasificación
- análisis de errores en validación
- generación de archivos `submission` para evaluación externa

Los tres modelos evaluados son:

- `Logistic Regression` como línea base
- `Random Forest`
- `Elastic Net` como modelo asignado

## Estructura del repositorio

- `datos/`: archivos `train.csv`, `test.csv` y `sample_submission.csv`
- `docker/`: `Dockerfile` y `docker-compose.yml`
- `notebooks/parcial_NataliaZarate.ipynb`: notebook principal del parcial
- `submission.csv`: archivo principal de predicción para entrega
- `reporte.pdf`: reporte final de máximo una página
- `README.md`: guía de ejecución y contenido del proyecto

## Requisitos

- `Docker Desktop` instalado y en ejecución
- puerto `8888` disponible en la máquina local

## Ejecución con Docker

Desde la raíz del proyecto ejecutar:

```bash
docker compose -f docker/docker-compose.yml up --build
```

Luego abrir en el navegador:

- [http://localhost:8888/lab?token=ml2026](http://localhost:8888/lab?token=ml2026)

## Notebook principal

El archivo central del trabajo es [parcial_NataliaZarate.ipynb](</C:/Users/zarat/Downloads/Parcial_Practico/notebooks/parcial_NataliaZarate.ipynb>).

El flujo esperado es:

1. Abrir el notebook en Jupyter.
2. Verificar la configuración inicial y la semilla del ejercicio.
3. Ejecutar las celdas de arriba hacia abajo.
4. Revisar la comparación de modelos en `validation`.
5. Generar `submission.csv` al final del notebook.

## Resumen metodológico

El notebook fue organizado por módulos para que el análisis sea reproducible y fácil de sustentar:

- configuración e importación de librerías
- creación de la sesión `Spark`
- carga y validación de los datos
- análisis descriptivo y exploratorio
- partición `train` y `validation` con semilla personal
- ajuste de `Logistic Regression`
- ajuste de `Random Forest`
- bitácora de experimentos y ajuste de `Elastic Net`
- comparación final de métricas
- análisis de errores específicos
- generación de predicciones sobre `test`

## Resultados principales en validation

La comparación interna entre modelos se realiza sobre el conjunto de `validation`, ya que `test.csv` no contiene la variable `Class`.

| Modelo | Precision | Recall | F1 | AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.2930 | 0.7797 | 0.4259 | 0.9866 |
| Random Forest | 0.8491 | 0.7627 | 0.8036 | 0.9794 |
| Elastic Net | 0.7885 | 0.6949 | 0.7387 | 0.9884 |

En la ejecución documentada del notebook, `Random Forest` obtuvo el mejor `F1` en `validation`, por lo que quedó como modelo principal provisional para `submission.csv`. `Elastic Net` mejoró de manera importante frente a la primera versión y quedó como una segunda alternativa sólida dentro de la comparación.

## Archivos de salida

La sección final del notebook genera:

- `submission.csv` como archivo principal de entrega
- archivos auxiliares por modelo para comparación externa sobre `test`, si se ejecuta la sección final completa

El archivo `submission.csv` debe conservar exactamente las columnas:

```text
id,Class
```

## Notas importantes

- La semilla usada en las divisiones aleatorias corresponde a los últimos 4 dígitos de la cédula de la estudiante.
- La comparación local de modelos se hace sobre `validation`.
- La calificación del `40%` asociada al `F1-Score` depende de la evaluación externa sobre el conjunto de prueba oculto.
- El notebook incluye la bitácora de experimentos del modelo asignado, la partición con semilla personal y el análisis de errores específicos solicitados en el parcial.

## Solución de problemas

- Si `docker compose` no inicia, verificar que `Docker Desktop` esté abierto y que el motor esté en ejecución.
- Si Jupyter no muestra cambios recientes del notebook, recargar la pestaña y reiniciar el kernel.
- Si una celda final no muestra resultados actualizados, volver a ejecutar desde esa sección o correr todo el notebook desde el inicio.
