# Análisis de Datos con IA — Workshop Práctico (Utel Universidad)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IsaacAPM/utel-2026-analisis-de-datos-con-ia/blob/main/taller_introduccion_analisis_datos_ia.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-Introductorio-F7931E?logo=scikit-learn&logoColor=white)

> **Programa:** Facilitador para las Herramientas de IA y Tech Mindset  
> **Institución:** Utel Universidad  
> **Modalidad:** Workshop práctico (*aprender haciendo*)
> **Instructor: Isaac Alejandro Pimentel Morales**

---

## Acerca del Workshop

A diferencia de una clase tradicional centrada únicamente en teoría, este workshop promueve la **participación activa** mediante actividades prácticas, discusiones guiadas y ejercicios en vivo diseñados para aprender haciendo al aplicar directamente los conceptos enseñados.

El espacio forma parte de una formación orientada a desarrollar habilidades prácticas, explorar herramientas de Inteligencia Artificial y adoptar un **Tech Mindset** que impulse la innovación, la resolución de problemas complejos y la mejora en la toma de decisiones basadas en datos.

### Objetivo de aprendizaje
Aplicar técnicas básicas de análisis de datos utilizando herramientas de Inteligencia Artificial para realizar predicciones y analizar tendencias, fortaleciendo la capacidad de uso de la IA en el análisis de datos y la mejora de procesos.

### Temas clave
* Introducción al análisis de datos y la IA
* Técnicas básicas de análisis de datos con IA
* Uso de IA para la predicción y el análisis de tendencias

---

## Contenido práctico de la Notebook

La notebook principal (`taller_introduccion_analisis_datos_ia.ipynb`) está diseñada a nivel **introductorio** y recorre el flujo completo de ciencia de datos (**carga → exploración → limpieza → modelado → evaluación → interpretación**) a través de 4 módulos prácticos con ejercicios en vivo:

| Módulo | Modelo | Aprendizaje | Dataset (Kaggle / Hugging Face) | Limpieza y visualización destacada |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Perceptrón Simple** | Supervisado (Clasificación) | **Iris Species** (`uciml/iris` · `scikit-learn/iris`) | Duplicados, imputación con mediana, `StandardScaler` y **animación de la frontera de decisión** |
| **2** | **Regresión Lineal** | Supervisado (Regresión) | **California Housing** (`camnugent/california-housing-prices` · `gvlassis/california_housing`) | Nulos, filtrado de valores censurados ($\ge \$500\text{k}$), IQR y **animación del Descenso de Gradiente** |
| **3** | **Árboles de Decisión** | Supervisado (Clasificación) | **Palmer Penguins** (`parulpandey/palmer-archipelago-antarctica-penguin-data` · `SIH/palmer-penguins`) | Categorías anómalas, `NaN`, *One-Hot Encoding*, diagrama del árbol y curva de sobreajuste |
| **4** | **Clustering K-Medias** | No supervisado | **Mall Customers** (`vjchoudhary7/customer-segmentation-tutorial-in-python`) | Validación de rangos, escalamiento obligatorio, Método del Codo, Silueta y mapa de segmentos |

---

## Cómo ejecutar el material

### Opción 1: Google Colab (Recomendado — 1 clic)
Haz clic en el siguiente botón para abrir y ejecutar la notebook directamente en tu navegador sin instalar nada:

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IsaacAPM/utel-2026-analisis-de-datos-con-ia/blob/main/taller_introduccion_analisis_datos_ia.ipynb)

> **Nota:** Cada módulo carga su dataset desde repositorios públicos sin necesidad de claves API e incluye un respaldo automático para garantizar que todas las celdas funcionen durante la sesión en vivo.

### Opción 2: Ejecución local
Las dependencias se mantienen deliberadamente ligeras y estándar:

```bash
git clone https://github.com/IsaacAPM/utel-2026-analisis-de-datos-con-ia.git
cd utel-2026-analisis-de-datos-con-ia
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook taller_introduccion_analisis_datos_ia.ipynb
```

---

## Estructura del repositorio

```text
utel-2026-analisis-de-datos-con-ia/
├── README.md                                       # Documentación general del workshop
└── taller_introduccion_analisis_datos_ia.ipynb     # Notebook principal (teoría, animaciones y ejercicios en vivo)
```

---

## Referencias del programa

* DataCamp. (2024, mayo). *Unique ways to use AI in data analytics*. https://www.datacamp.com/es/blog/unique-ways-to-use-ai-in-data-analytics
* Pontia. (2024, mayo). *Análisis de datos con IA*. https://www.pontia.tech/analisis-de-datos-con-ia/
* EdrawSoft. (s.f.). *Trend prediction with AI tools*. https://www.edrawsoft.com/es/ai-tool-tips/trend-prediction.html
