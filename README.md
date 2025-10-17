# Modelado de Clustering para Clasificación de Especies Animales

Este proyecto aplica técnicas de **clustering no supervisado** para agrupar especies animales a partir de un conjunto de características binarias y ordinales. El objetivo es identificar patrones en los datos que permitan distinguir grupos biológicamente coherentes (como mamíferos, aves, peces, etc.) sin usar las etiquetas originales durante el entrenamiento.

## 🧠 Enfoque de Modelado

Se evaluaron dos algoritmos de clustering:

- **KMeans**
- **Agglomerative Clustering**

Para cada algoritmo se analizaron distintas configuraciones de los datos:

1. **Conjunto completo** (`X_scaled_all`)
2. **Sin la variable `hair_yes`** (`X_scaled_drop_hair`)
3. **Sin las variables `hair_yes` y `eggs_yes`** (`X_scaled_drop_hair_eggs`)

Además, se aplicó **Análisis de Componentes Principales (PCA)** para reducir la dimensionalidad y mitigar la multicolinealidad observada entre variables como `hair_yes`, `milk_yes` y `eggs_yes`.

## 🔍 Selección del Modelo Final

Tras comparar los resultados mediante:

- **Método del codo** (inercia)
- **Análisis de silueta** (Silhouette Score)

Se determinó que la mejor configuración es:

- **Datos**: conjunto completo escalado (`X_scaled_all`)
- **Reducción de dimensionalidad**: PCA con **4 componentes** (explica ~73% de la varianza)
- **Algoritmo**: **KMeans**
- **Número de clusters**: **4**
- **Silhouette Score**: **0.55** (el más alto entre todas las combinaciones probadas)

## 📊 Interpretación de los Componentes Principales

Los 4 componentes de PCA fueron interpretados biológicamente:

| Componente | Variables con mayor carga | Interpretación |
|-----------|----------------------------|----------------|
| **PC1**   | `milk_yes`, `hair_yes` (+), `eggs_yes` (–) | **Mamíferos** |
| **PC2**   | `fins_yes` (+), `breathes_yes`, `legs` (–) | **Peces** |
| **PC3**   | `feathers_yes`, `airborne` (+) | **Aves** |
| **PC4**   | `domestic_yes` (+), `predator_yes` (–) | **Especies domésticas vs. depredadoras** |

## 🏷️ Caracterización de los Clusters
