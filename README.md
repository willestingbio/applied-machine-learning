<div align="center">
  <img src="assets/banner.svg" alt="Applied Machine Learning · Portafolio de William Francisco Ospino López" width="100%">

  <h3>Datos en bruto, decisiones defendibles.</h3>

  <p>Portafolio de Machine Learning con cuadernos reproducibles, informes técnicos y figuras que explican cada decisión.</p>

  <p>
    <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
    <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E?logo=scikit-learn&logoColor=white">
    <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white">
    <img alt="Abierto a roles de ML e IA" src="https://img.shields.io/badge/abierto_a-roles_ML%2FAI-22C55E">
  </p>

  <p>
    <a href="#proyectos"><b>Proyectos</b></a> ·
    <a href="#stack"><b>Stack</b></a> ·
    <a href="#cómo-ejecutar"><b>Cómo ejecutar</b></a> ·
    <a href="#sobre-mí"><b>Sobre mí</b></a>
  </p>
</div>

---

## Proyectos

### 01 · Segmentación de clientes mayoristas

<a href="01-unsupervised-learning/wholesale-customer-segmentation/">
  <img src="01-unsupervised-learning/wholesale-customer-segmentation/figures/perfiles.png" alt="Perfil mediano de gasto anual por segmento" width="82%">
</a>

**K-means · Jerárquico (Ward) · DBSCAN · PCA** sobre 440 clientes mayoristas de la UCI. El trabajo compara supuestos geométricos, mide estabilidad y traduce los clusters a acciones comerciales.

| ARI | Silueta | Segmentos | Hallazgo |
|:--:|:--:|:--:|:--:|
| **0,894** | **0,245** | **3** | DBSCAN marca el 36,6 % como ruido |

[Leer el caso completo →](01-unsupervised-learning/wholesale-customer-segmentation/)

## Prácticas y creación de agentes

Laboratorio de ejercicios aplicados de punta a punta: agentes, datos e infraestructura, separados de los proyectos académicos por paradigma.

### med360-agent · Dr. Medici

**Agente RAG** para Medicamentum360, una plataforma de e-learning médico. Combina Groq (Llama 3.3 70B) con una base de conocimiento local, con degradación controlada cuando el LLM no responde, y se despliega con Docker + Nginx en Oracle Cloud.

`Python 3.12` · `Groq` · `Gradio` · `Docker` · `Nginx` · `OCI`

[Repositorio](https://github.com/willestingbio/med360-agent) · [Ficha](00-practicas-y-creacion-de-agentes/med360-agent/)

### Airbyte + PokéAPI → PostgreSQL

**Pipeline ETL** de punta a punta: conector propio de PokéAPI con Connector Builder, destino PostgreSQL en Docker, notificaciones a Telegram y 10 incidencias documentadas con causa raíz.

`Airbyte` · `kind` · `Helm` · `Docker` · `PostgreSQL` · `pgAdmin` · `Telegram API`

[Ficha](00-practicas-y-creacion-de-agentes/airbyte-etl-pokeapi/) · [Informe PDF](00-practicas-y-creacion-de-agentes/airbyte-etl-pokeapi/report/informe_airbyte_etl_pokeapi.pdf)

> [!TIP]
> Cada proyecto es autocontenido. Entra en su carpeta y encontrarás su README y los materiales disponibles: cuaderno ejecutado, informe, figuras o documento técnico.

## Stack

**Datos y modelos**  
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)

**Visualización y entorno**  
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

**Agentes, datos e infraestructura**  
![Groq](https://img.shields.io/badge/Groq-F55036)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?logo=gradio&logoColor=white)
![Airbyte](https://img.shields.io/badge/Airbyte-6C3EF4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot-26A5E4?logo=telegram&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?logo=oracle&logoColor=white)

## Estructura del repositorio

```text
applied-machine-learning/
├── README.md
├── requirements.txt
├── .gitignore
├── assets/
│   └── banner.svg
├── 00-practicas-y-creacion-de-agentes/
│   ├── airbyte-etl-pokeapi/
│   │   ├── README.md
│   │   └── report/
│   │       └── informe_airbyte_etl_pokeapi.pdf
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

## Cómo ejecutar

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

## Sobre mí

Estudiante del Máster en Inteligencia Artificial en la Universidad Europea y constructor de sistemas de ML de punta a punta: desde el análisis exploratorio y la validación de modelos hasta el despliegue de agentes con RAG.

- **Foco:** aprendizaje no supervisado, validación de modelos y agentes LLM.
- **Principio:** una métrica sin contexto no es evidencia.
- **GitHub:** [@willestingbio](https://github.com/willestingbio)

<details>
<summary>English summary</summary>

Applied Machine Learning is a portfolio of reproducible Machine Learning projects organized by learning paradigm. Each project ships a runnable notebook, a technical report and the figures behind its conclusions. The first project compares K-means, agglomerative clustering and DBSCAN on synthetic geometries and the UCI Wholesale Customers dataset, concluding that K-means (k = 3) on `log1p + RobustScaler` is the most stable and actionable segmentation (ARI = 0.894 ± 0.062). A separate lab section collects end-to-end builds: `med360-agent`, a RAG assistant for a medical e-learning platform, and an Airbyte ETL practice that syncs a custom PokéAPI connector into PostgreSQL with Telegram webhook notifications.

</details>

---

<div align="center">
  <sub>Última actualización: diciembre de 2026</sub>
</div>
