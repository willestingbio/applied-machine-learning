<div align="center">
  <img src="figures/perfiles.png" alt="Perfil mediano de gasto anual por segmento" width="88%">

  <h1>Segmentación de clientes mayoristas</h1>

  <p><b>Clustering no supervisado sobre Wholesale Customers (UCI 292)</b><br>
  K-means · Jerárquico aglomerativo · DBSCAN · PCA · Validación interna y estabilidad</p>

  <p>
    <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
    <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E?logo=scikit-learn&logoColor=white">
    <img alt="Dataset UCI 292" src="https://img.shields.io/badge/dataset-UCI%20292-8A2BE2">
  </p>

  <p>
    <a href="../../README.md">← Portafolio</a> ·
    <a href="notebook/clustering_wholesale_customers.ipynb">Cuaderno</a> ·
    <a href="report/informe_clustering_wholesale.pdf">Informe técnico</a>
  </p>
</div>

---

> [!IMPORTANT]
> **K-means (k = 3)** sobre `log1p + RobustScaler` es la segmentación más estable y accionable: separa tres perfiles de compra con **ARI = 0,894 ± 0,062** en 30 submuestras. DBSCAN no es adecuado aquí: para evitar colapsar en un solo grupo, descarta el **36,6 %** de la cartera como ruido.

| ARI | Silueta | Segmentos | Ruido DBSCAN |
|:--:|:--:|:--:|:--:|
| **0,894 ± 0,062** | **0,245** | **3** | **36,6 %** |

## Resumen

Se comparan tres familias de aprendizaje no supervisado —**K-means** (partición), **clustering jerárquico aglomerativo** y **DBSCAN** (densidad)— sobre tres geometrías sintéticas (`blobs`, `moons`, `circles`) y sobre el conjunto real *Wholesale Customers* de la UCI (n = 440). El objetivo no es declarar un único algoritmo ganador, sino analizar cómo los supuestos geométricos, el escalado y los valores atípicos condicionan las particiones.

En los datos reales, donde la nube de clientes forma un continuo sin cavidades vacías pronunciadas, **K-means con k = 3** sobre datos transformados con `log1p` y `RobustScaler` ofrece una partición operativa útil y estable (**ARI = 0,894 ± 0,062**, silueta 0,245) en tres segmentos asociados al canal de distribución (**V = 0,618**). DBSCAN resulta inadecuado al etiquetar el **36,6 %** de la cartera como ruido para evitar el colapso en un único grupo.

### Hallazgos en 30 segundos

- **El escalado manda:** sin `log1p`, K-means colapsa en `[395, 44, 1]` (ARI ≤ 0,077).
- **La métrica no es la decisión:** `complete` logra la mejor silueta (0,292) con grupos degenerados `[398, 37, 5]`.
- **Densidad ≠ continuo:** DBSCAN funciona en `moons`/`circles`, pero no en la nube continua de clientes.

## Objetivo

Justificar, con evidencia cuantitativa, qué noción de similitud y qué algoritmo producen una segmentación defendible de clientes mayoristas, y documentar en qué escenarios cada familia de clustering falla.

## Dataset

| Atributo | Detalle |
|---|---|
| Fuente | [UCI Machine Learning Repository, ID 292](https://archive.ics.uci.edu/dataset/292/wholesale+customers) |
| Referencia | Cardoso (2013) · DOI 10.24432/C5030X |
| Observaciones | 440 clientes mayoristas |
| Variables de gasto | `Fresh`, `Milk`, `Grocery`, `Frozen`, `Detergents_Paper`, `Delicassen` (anuales, u.m.) |
| Variables reservadas | `Channel` (1: Horeca, 2: Retail) y `Region` (1–3), usadas solo en interpretación post-hoc |
| Calidad | Sin valores ausentes ni duplicados; fuerte asimetría positiva (2,56 – 11,15) |

## Metodología

### Preprocesamiento

1. **`log1p`** para comprimir la asimetría monetaria extrema.
2. **`RobustScaler`** (mediana e IQR) para limitar la influencia de grandes cuentas atípicas legítimas.
3. Pipeline congelado: `X_proc ∈ R^(440×6)`.

La Tabla de sensibilidad del informe muestra por qué el `log1p` es indispensable: sin él, K-means (k = 3) colapsa en particiones degeneradas `[395, 44, 1]` con ARI ≤ 0,077.

### Algoritmos comparados

| Familia | Configuración | Supuesto |
|---|---|---|
| K-means | k-means++, `n_init=20`, semilla 42 | Grupos convexos y compactos |
| Jerárquico | Ward y complete, k = 3 | Estructura multiescala |
| DBSCAN | ε = 0,70, `min_samples=5` | Conectividad por densidad |

### Validación

- **Interna:** silueta, Davies-Bouldin y Calinski-Harabasz (en DBSCAN, excluyendo ruido).
- **Externa/acuerdo:** ARI y NMI entre soluciones y frente a `Channel`.
- **Estabilidad:** 30 submuestreos del 80 % en los métodos de partición completa.

## Resultados

### Comparación global (n = 440)

| Algoritmo | Hiperparámetros | Tamaños | % Ruido | Silueta | Davies-Bouldin | Calinski-H. |
|---|---|---:|---:|---:|---:|---:|
| **K-means** | k = 3, `n_init=20` | [209, 151, 80] | 0,0 % | 0,245 | 1,320 | 138,2 |
| Jerárquico | Ward, k = 3 | [265, 126, 49] | 0,0 % | 0,243 | 1,392 | 112,8 |
| Jerárquico | Complete, k = 3 | [398, 37, 5] | 0,0 % | 0,292 | 1,342 | 41,1 |
| DBSCAN | ε = 0,70, min_samples = 5 | [260, 12, 7] | 36,6 % | 0,311\* | 0,791\* | 31,7\* |

\* Calculadas solo sobre el 63,4 % de puntos no etiquetados como ruido; no son directamente comparables.

### Estabilidad (30 submuestras del 80 %)

| Método | ARI | NMI |
|---|---:|---:|
| **K-means (k = 3)** | **0,894 ± 0,062** | **0,857** |
| Ward (k = 3) | 0,530 ± 0,213 | — |
| Complete (k = 3) | 0,369 ± 0,275 | — |

### Interpretación de negocio (K-means, k = 3)

| Segmento | n | Channel 1 / 2 | Gasto total mediano | Acción comercial |
|---|---:|---:|---:|---|
| 0 · Multisectorial de alto gasto | 151 | 59 / 92 | 40 429 | Acuerdos marco por volumen |
| 1 · Horeca de frescos y congelados | 209 | 205 / 4 | 18 219 | Rutas frecuentes de fresco y congelado |
| 2 · Alimentación seca y droguería | 80 | 34 / 46 | 24 466 | Promociones cruzadas de secos y limpieza |

Asociación post-hoc con las variables reservadas: **Channel** χ² = 168,1, p < 0,001, **V = 0,618**; **Region** V = 0,072, p = 0,334 (no significativa).

## Figuras

| | |
|---|---|
| ![EDA](figures/eda_boxplots.png) | ![Geometrías sintéticas](figures/sintetico_3x3.png) |
| Distribución de las seis categorías en escala original y tras `log1p`. | K-means, Ward y DBSCAN sobre blobs, moons y circles. |
| ![Codo y silueta](figures/codo_silueta.png) | ![k-distance](figures/kdistance.png) |
| Inercia (codo) y silueta para k = 2…10. | Curva k-distance (k = 5) y corte ε = 0,70. |
| ![Dendrograma](figures/dendrograma.png) | ![PCA](figures/pca_paneles.png) |
| Dendrograma Ward (últimas 30 fusiones), corte en altura 18. | Proyección PCA 2D de las tres soluciones (69,1 % de varianza). |

![Perfiles de gasto por cluster](figures/perfiles.png)

*Perfil mediano de gasto anual por cluster: número en unidades originales y color según `log2(mediana / mediana global)`.*

## Conclusiones

- **K-means (k = 3) + `log1p` + `RobustScaler`** es la solución más equilibrada y estable para este dataset.
- Las métricas internas basadas en distancias premian particiones convexas y pueden favorecer soluciones degeneradas (como `complete`, con silueta alta pero grupos de 5 clientes).
- DBSCAN funciona cuando hay geometrías no esféricas y ruido real (`moons`, `circles`), pero falla ante densidades variables o continuos sin valles vacíos; HDBSCAN es la extensión natural.

## Limitaciones

- La silueta moderada (0,245) refleja un continuo, no grupos mal separados necesariamente.
- La proyección PCA 2D retiene el 69,1 % de la varianza: sirve para visualizar, no para decidir.
- `Channel` y `Region` son variables interpretativas, no etiquetas reales de validación.

## Estructura del proyecto

```text
wholesale-customer-segmentation/
├── README.md
├── notebook/
│   └── clustering_wholesale_customers.ipynb
├── report/
│   └── informe_clustering_wholesale.pdf
└── figures/
    ├── eda_boxplots.png
    ├── sintetico_3x3.png
    ├── codo_silueta.png
    ├── dendrograma.png
    ├── kdistance.png
    ├── pca_paneles.png
    └── perfiles.png
```

## Reproducción

```bash
pip install -r ../../requirements.txt
jupyter notebook notebook/clustering_wholesale_customers.ipynb
```

El cuaderno descarga el CSV directamente desde la UCI; no se requieren datos locales.

## Referencias

- Cardoso, M. (2013). *Wholesale customers*. UCI Machine Learning Repository. DOI 10.24432/C5030X.
- Ester, M., Kriegel, H.-P., Sander, J. y Xu, X. (1996). A density-based algorithm for discovering clusters in large spatial databases with noise. *KDD-96*.
- Hubert, L. y Arabie, P. (1985). Comparing partitions. *Journal of Classification*, 2(1), 193–218.
- Rousseeuw, P. J. (1987). Silhouettes: a graphical aid to the interpretation and validation of cluster analysis. *Journal of Computational and Applied Mathematics*, 20, 53–65.
- Ward, J. H. (1963). Hierarchical grouping to optimize an objective function. *JASA*, 58(301), 236–244.
- Campello, R. J. G. B., Moulavi, D. y Sander, J. (2013). Density-based clustering based on hierarchical density estimates. *PAKDD 2013*.

## Autor

**William Francisco Ospino López** · Máster en Inteligencia Artificial  
Asignatura: Machine Learning (UA3 · Actividad 1) · Diciembre 2026  
GitHub: [@willestingbio](https://github.com/willestingbio)
