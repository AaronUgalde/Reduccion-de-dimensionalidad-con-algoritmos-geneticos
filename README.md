
# Proyecto: Reducción de Características usando Algoritmos Genéticos
----
**Materia:** Algoritmos Bioinspirados <br>
**Grupo:** 5BM1 <br>
**Profesora:** Valeria Abril Uriarte Arcia <br>

## Descripción del Proyecto

En el campo del aprendizaje automático, la selección de características es un paso crucial para construir modelos eficientes y precisos. Un exceso de características puede llevar a problemas de sobreajuste, aumentar el costo computacional y disminuir el rendimiento del modelo.

Este proyecto aborda dicho problema utilizando un **Algoritmo Genético**, una técnica bioinspirada que simula el proceso de la evolución natural para encontrar soluciones óptimas. El algoritmo evoluciona una población de "individuos", donde cada uno representa un subconjunto de características de un dataset de noticias. La "aptitud" de cada individuo se mide por el rendimiento (F1-Score) de un clasificador KNN entrenado únicamente con ese subconjunto.

A lo largo de las generaciones, los individuos más aptos son seleccionados para reproducirse y mutar, creando nuevas generaciones de soluciones que, progresivamente, mejoran el rendimiento del clasificador.

## Contenido del Repositorio

- `Robles_Guzman_y_Ugalde_Tellez_ProyectoA25.ipynb`: Notebook principal de Jupyter que contiene la implementación completa, el entrenamiento del modelo, la evaluación exhaustiva y la visualización de resultados.
- `dataset_balanceado_final.csv`: El dataset principal utilizado, con 100 características extraídas mediante Doc2Vec.
- `news.csv`, `doc2vec_vectors.csv`: Archivos relacionados con el preprocesamiento de datos.
- Otros archivos `.ipynb` con versiones preliminares.

## Metodología

1.  **Representación**: Cada individuo (cromosoma) es un vector binario donde cada gen representa una característica. `1` significa que la característica está seleccionada.
2.  **Función de Aptitud (Fitness)**: Se entrena un clasificador KNN (`k=5`) con las características del individuo. La aptitud es el **F1-Score (macro)** obtenido, con una pequeña penalización por la cantidad de características para favorecer modelos más simples.
3.  **Ciclo Evolutivo**:
    *   **Población Inicial**: 30 individuos aleatorios.
    *   **Selección**: Selección por **ranking** para elegir a los progenitores.
    *   **Cruce**: Cruzamiento **uniforme** para combinar el material genético.
    *   **Mutación**: Mutación *bit-flip* para mantener la diversidad.
    *   **Elitismo**: El mejor individuo de cada generación sobrevive automáticamente.
    *   El proceso se repite por 100 generaciones.
4.  **Evaluación de Métricas**: El modelo final se evalúa con un conjunto completo de métricas, incluyendo:
    *   Accuracy, Precision (macro, micro, weighted), Recall (macro, micro, weighted) y F1-Score (macro, micro, weighted).
    *   Curva ROC-AUC.
    *   **Matriz de Confusión** para visualizar el desempeño por clase.

## Resultados

El algoritmo genético fue altamente efectivo, reduciendo la dimensionalidad a la mitad y mejorando el rendimiento general. El notebook realiza una comparación detallada entre el modelo con todas las características y el modelo optimizado.

### Resumen Comparativo

| Métrica         | Todas las Caract. | Caract. Seleccionadas | Diferencia |
|-----------------|-------------------|-----------------------|------------|
| Accuracy        | 0.9000            | 0.9500                | +0.0500    |
| F1-Macro        | 0.9007            | **0.9504**            | **+0.0497**|
| Precision-Macro | 0.9052            | 0.9521                | +0.0469    |
| Recall-Macro    | 0.9000            | 0.9500                | +0.0500    |

- **Mejora Clave (F1-Macro)**: **+5.52%**
- **Reducción de Dimensionalidad**: **53.0%** (de 100 a 47 características)

El notebook también genera las **matrices de confusión** y la **gráfica de evolución del F1-Score**, que ilustran visualmente la mejora obtenida.

## Cómo Utilizar

1.  Asegúrate de tener Python y las librerías `numpy`, `pandas`, `scikit-learn`, `matplotlib` y `seaborn`.
2.  Clona este repositorio.
3.  Abre y ejecuta el notebook `Robles_Guzman_y_Ugalde_Tellez_ProyectoA25.ipynb`.

## Autores

- **Robles Guzmán Naomi Isabel**
- **Ugalde Téllez Aaron**

