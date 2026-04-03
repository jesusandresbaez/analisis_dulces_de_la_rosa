# 🍬 Análisis de Sentimiento — Dulces de la Rosa vs Guandy

**Market Research & Competitive Intelligence · Marzo 2026**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

---

## 📌 Contexto

En marzo de 2026 publiqué un video en TikTok sobre el análisis de Competitive Intelligence de la amenaza que representa Guandy (malvavisco guatemalteco vendido en Walmart) para Dulces de la Rosa. El video alcanzó **1.6 millones de reproducciones** y generó más de **4,700 comentarios**.

Este notebook analiza esos comentarios para extraer inteligencia de mercado real, sin grupos focales, sin encuestas y sin costo.

---

## 🎯 Objetivo del análisis

Extraer insights estratégicos sobre la percepción del consumidor mexicano a partir de los comentarios del video viral, respondiendo preguntas clave:

- ¿Cuál es el sentimiento dominante hacia Dulces de la Rosa?
- ¿Qué temas defiende más el consumidor?
- ¿Cómo evolucionó la conversación a lo largo del tiempo?
- ¿Qué comentarios generaron más engagement?

---

## 📊 Hallazgos principales

| Hallazgo | Dato |
|----------|------|
| Sentimiento positivo hacia De la Rosa | 67.1% de los comentarios |
| Likes en comentarios positivos vs negativos | 41,414 vs 10,635 |
| Tema dominante | Sabor y Calidad (36%, 1,703 comentarios) |
| Pico de conversación | 14 de marzo (día +1 del video) |

---

## 📁 Estructura del repositorio

```
📦 analisis-dulces-de-la-rosa
 ┣ 📓 analisis_dulces_de_la_rosa.ipynb   ← Notebook principal
 ┣ 📄 Reacciones_de_la_Rosa_1.csv        ← Dataset de comentarios
 ┗ 📄 README.md
```

---

## ⚙️ Instalación y uso

### Opción 1 — Google Colab (recomendado)

1. Abre el notebook en Colab haciendo clic aquí: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
2. Sube el archivo `Reacciones_de_la_Rosa_1.csv` desde el panel de archivos (ícono de carpeta → botón de subir)
3. Ejecuta todas las celdas

### Opción 2 — Local con Jupyter

```bash
git clone https://github.com/TU_USUARIO/analisis-dulces-de-la-rosa.git
cd analisis-dulces-de-la-rosa
pip install pandas numpy matplotlib seaborn
jupyter notebook analisis_dulces_de_la_rosa.ipynb
```

---

## 🗂️ Dataset

El archivo `Reacciones_de_la_Rosa_1.csv` contiene los comentarios del video con las siguientes columnas:

| Columna | Descripción |
|---------|-------------|
| `comentario` | Texto del comentario |
| `Likes` | Número de likes del comentario |
| `fecha_comentario` | Fecha de publicación |
| `Sentimiento` | Clasificación: Positivo / Negativo / Nacionalismo / etc. |
| `Tema` | Tema dominante del comentario |

---

## 🛠️ Librerías utilizadas

- `pandas` — manipulación de datos
- `numpy` — cálculos numéricos
- `matplotlib` — visualizaciones
- `seaborn` — gráficas estadísticas

---

## 👤 Autor

**Jesús Andrés Báez**
Business Analyst | Market Research & Competitive Intelligence

- 🔗 [LinkedIn](https://linkedin.com/in/jesus-andres-baez)
- ✍️ [Medium](https://medium.com/@jesus.baez.andres)

---

*Este análisis forma parte de una serie de proyectos de Competitive Intelligence aplicada al mercado mexicano.*
