# Detección de fallos industriales con One-Class SVM · dataset SECOM

Muestra del Trabajo Fin de Máster **«Enfoques de preprocesamiento de datos para la detección de fallos industriales utilizando Máquinas de Soporte Vectorial»**.

| | |
|---|---|
| **Máster** | Máster Universitario en Ingeniería Matemática y Computación (UNIR) |
| **Autores** | Daniel Ciruelo Sanz · Aritz Olabarriaga Santamaria |
| **Director** | Dr. José Manuel Bernal de Lázaro (IPRJ/UERJ, Brasil) |
| **Fecha** | Julio de 2025 |

## El problema

En la fabricación de semiconductores, cientos de sensores monitorizan cada pieza. Detectar a tiempo las piezas defectuosas a partir de esas señales es difícil por dos motivos:

- **Alta dimensionalidad:** 590 sensores, muchos redundantes, constantes o con valores faltantes.
- **Fuerte desbalanceo:** solo un 6,6 % de las piezas son defectuosas (104 de 1567).

El TFM estudia cómo distintos enfoques de **preprocesamiento y reducción de dimensionalidad** influyen en la detección de fallos con **Máquinas de Soporte Vectorial**, desde dos planteamientos:

- **SVM:** clasificación supervisada entre piezas correctas y defectuosas.
- **One-Class SVM:** detección de anomalías; el modelo aprende solo de las piezas correctas y marca como fallo lo que se aleja de ellas.

## Pipeline del TFM

```mermaid
flowchart LR
    A["Dataset SECOM<br/>590 sensores"] --> B["Pretratamiento<br/>duplicadas · constantes · nulos"]
    B --> C["Filtrado de variables<br/>correlación · multicolinealidad"]
    C --> D1["Kernel PCA"]
    C --> D2["Kernel FDA"]
    C --> D3["Selección de variables"]
    D1 & D2 & D3 --> E1["SVM"]
    D1 & D2 & D3 --> E2["One-Class SVM"]

    classDef incluido fill:#d4edda,stroke:#28a745,color:#155724
    class B,C,D1,E2 incluido
```

*En verde, las partes incluidas en este repositorio.*

En todos los casos se usa una división **cronológica** train/test (80/20) y validación cruzada estratificada con *pipelines* completos, para evitar fuga de información durante la búsqueda de hiperparámetros.

## Contenido del repositorio

Este repositorio contiene **una selección** del trabajo, correspondiente a mi parte del proyecto:

| Fichero | Descripción | ¿Ejecutable? |
|---|---|---|
| [`secom_01_pretratamiento.ipynb`](secom_01_pretratamiento.ipynb) | División train/test y eliminación de variables duplicadas, constantes y con más de un 40 % de nulos (con análisis de importancia MDI/MDA) | ✅ Sí |
| [`secom_02_ocsvm_kpca.ipynb`](secom_02_ocsvm_kpca.ipynb) | Kernel PCA + One-Class SVM con tres variantes de filtrado de variables y optimización de hiperparámetros (Random Search + Grid Search) | ❌ Se muestra con sus salidas originales |
| [`docs/TFM_portada_resumen_indice.pdf`](docs/TFM_portada_resumen_indice.pdf) | Portada, resumen y índice de la memoria | — |
| [`input_file/`](input_file/) | Dataset SECOM | — |

El notebook de KPCA depende de funciones auxiliares y de una versión anterior del pretratamiento que no se incluyen; por eso se muestra con las salidas de la ejecución original del TFM.

## Resultados

### Conclusiones del TFM

- **SECOM es un problema muy difícil:** además del desbalanceo y la alta dimensionalidad, la correlación entre los sensores y la variable objetivo es muy baja, y no se dispone de información del proceso que permita aplicar conocimiento experto. **Ninguna configuración alcanza la robustez necesaria para usarse en un sistema real.**
- **SVM supera a One-Class SVM** en todos los pipelines estudiados.
- Optimizar solo el F1 produce modelos con un recall muy variable. Como trabajo futuro se propone fijar un recall mínimo u optimizar métricas como F2.

### KPCA + One-Class SVM (incluido en este repositorio)

| Variante | Variables | F1 (validación cruzada) | Recall (test) | F1 (test) |
|---|---|---|---|---|
| Sin filtrado adicional | 448 | 0,181 | 0,417 | 0,071 |
| Filtrado por correlación | 94 | 0,185 | 0,583 | 0,101 |
| Correlación + multicolinealidad | 34 | 0,184 | 0,250 | 0,034 |

El filtrado por correlación da el mejor resultado de esta combinación: detecta 7 de los 12 fallos del conjunto de test, aunque con una precisión muy baja. En línea con las conclusiones del TFM, One-Class SVM queda por debajo de SVM: aprender solo de las piezas correctas no basta para separar los fallos cuando los sensores apenas se relacionan con ellos.

## Cómo ejecutarlo

```bash
conda env create -f environment.yml
conda activate tfm-secom
```

Después, abre `secom_01_pretratamiento.ipynb` en Jupyter o VS Code y ejecuta todas las celdas.

## Dataset

**SECOM** — McCann, M. y Johnston, A. (2008). *UCI Machine Learning Repository*. https://doi.org/10.24432/C54305 · Licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Tecnologías

Python · pandas · NumPy · scikit-learn · imbalanced-learn · Jupyter
