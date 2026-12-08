# Applied Machine Learning · Portafolio

**William Francisco Ospino López** · Estudiante del Máster en Inteligencia Artificial

Colección de proyectos de Machine Learning organizados por paradigma de aprendizaje. Cada proyecto es autocontenido e incluye el cuaderno reproducible, el informe técnico y las figuras que respaldan las conclusiones.

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E?logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Proyectos](https://img.shields.io/badge/proyectos-2-brightgreen)

---

## Índice de proyectos

| # | Paradigma | Proyecto | Técnicas | Métrica clave |
|:--:|---|---|---|---|
| 01 | No supervisado | [Segmentación de clientes mayoristas](01-unsupervised-learning/wholesale-customer-segmentation/) | K-means · Ward · DBSCAN · PCA | ARI 0,894 · silueta 0,245 |

## Prácticas y creación de agentes

Laboratorio de ejercicios y agentes construidos de punta a punta, separado de los proyectos académicos por paradigma.

| Proyecto | Qué es | Stack | Enlace |
|---|---|---|---|
| **med360-agent** · Dr. Medici | Agente de IA con RAG para [Medicamentum360](https://medicamentum360.com), plataforma SaaS de e-learning médico. Responde preguntas sobre la plataforma con una base de conocimiento local (1.525 líneas, 237 chunks) y un LLM como motor principal. Desplegado con Docker + Nginx en Oracle Cloud. Challenge Alura Agente (ONE + Alura Latam). | Python 3.12 · Groq (Llama 3.3 70B) · Gradio · Docker · Nginx · OCI | [Repositorio →](https://github.com/willestingbio/med360-agent) · [Ficha →](00-practicas-y-creacion-de-agentes/med360-agent/) |

## Estructura del repositorio

```text
applied-machine-learning/
├── README.md
├── requirements.txt
├── .gitignore
├── 00-practicas-y-creacion-de-agentes/
│   └── med360-agent/
│       └── README.md
└── 01-unsupervised-learning/
    └── wholesale-customer-segmentation/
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

Los paradigmas se numeran con un prefijo (`01-unsupervised-learning`, `02-supervised-learning`, `03-deep-learning`, …), las prácticas transversales viven en `00-practicas-y-creacion-de-agentes/`, y cada proyecto usa una carpeta `kebab-case` con la misma anatomía: `README.md`, `notebook/`, `report/` y `figures/`.

## Proyecto destacado

### Segmentación de clientes mayoristas

Comparación de **K-means**, **clustering jerárquico aglomerativo** y **DBSCAN** sobre tres geometrías sintéticas (`blobs`, `moons`, `circles`) y sobre el dataset real **Wholesale Customers** de la UCI (n = 440). El objetivo no es declarar un ganador único, sino analizar cómo los supuestos geométricos, el escalado y los valores atípicos condicionan las particiones.

- **Pipeline:** `log1p` + `RobustScaler` sobre las seis categorías de gasto.
- **Solución operativa:** K-means con k = 3 → ARI = 0,894 ± 0,062 (30 submuestras del 80 %), silueta = 0,245.
- **Interpretación:** tres segmentos asociados al canal de distribución (V de Cramér = 0,618): multisectorial de alto gasto, Horeca de frescos/congelados y alimentación seca/droguería.
- **Hallazgo metodológico:** sin `log1p`, K-means colapsa en particiones degeneradas (`[395, 44, 1]`); DBSCAN etiqueta el 36,6 % de la cartera como ruido porque la nube de clientes es un continuo.

[Ver el proyecto completo →](01-unsupervised-learning/wholesale-customer-segmentation/)

## Stack técnico

| Área | Herramientas |
|---|---|
| Lenguaje | Python 3.11+ |
| Análisis de datos | pandas · NumPy |
| Machine Learning | scikit-learn · SciPy |
| Visualización | Matplotlib · Seaborn |
| Agentes y LLMs | Groq · RAG · Gradio |
| Entorno | Jupyter Notebook |
| Control de versiones | Git · GitHub |

## Reproducción

```bash
git clone https://github.com/willestingbio/applied-machine-learning.git
cd applied-machine-learning
python -m venv .venv

# Linux / macOS
source .venv/bin/activate
# Windows
# .venv\Scripts\activate

pip install -r requirements.txt
jupyter notebook
```

Los cuadernos descargan los datos directamente desde su fuente original (UCI), por lo que no se versionan datasets.

## Criterios de calidad

- Cuadernos ejecutados de principio a fin y con salidas visibles.
- Decisiones de preprocesamiento e hiperparámetros justificadas con métricas, no con intuición.
- Informe técnico en PDF para cada proyecto, con discusión de limitaciones.
- Figuras exportadas y referenciadas desde el README del proyecto.

<details>
<summary>English summary</summary>

Applied Machine Learning is a portfolio of reproducible Machine Learning projects organized by learning paradigm. Each project ships a runnable notebook, a technical report and the figures behind its conclusions. The first project compares K-means, agglomerative clustering and DBSCAN on synthetic geometries and the UCI Wholesale Customers dataset, concluding that K-means (k = 3) on `log1p + RobustScaler` is the most stable and actionable segmentation (ARI = 0.894 ± 0.062). A separate lab section collects end-to-end agent builds such as `med360-agent`, a RAG assistant for a medical e-learning platform.

</details>

---

## Autor

**William Francisco Ospino López** · Máster en Inteligencia Artificial  
GitHub: [@willestingbio](https://github.com/willestingbio)
