<div align="center">

# 🧠 Aprendizaje No Supervisado
### Clustering Jerárquico (20 Newsgroups) · Reconocimiento Facial con Eigenfaces (PCA) · Recomendador de Noticias (NMF)

[![Universidad](https://img.shields.io/badge/UNA%20PUNO-Ingeniería%20de%20Sistemas-003366?style=for-the-badge)](https://portal.unap.edu.pe/)
[![Curso](https://img.shields.io/badge/Curso-Aprendizaje%20de%20Máquina-1E88E5?style=for-the-badge)](#)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

**Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas**  
**Escuela Profesional de Ingeniería de Sistemas — Puno, Perú (2026)**

[🎬 Ver Video Explicativo](https://drive.google.com/drive/folders/1X-7u98Dyeca4gf8FMaKlGIv9C1isGrU9?usp=sharing) ·
[📂 Caso 1: Clustering](./caso_01-Linkage.ipynb) ·
[📂 Caso 2: Eigenfaces](./Caso_02_Eigenfaces_PCA_Olivetti.ipynb) ·
[📂 Caso 3: NMF](./Caso_3_Recomendador_NMF.ipynb)

</div>

---

## 📋 Descripción General

Este repositorio reúne el desarrollo práctico de tres casos de **aprendizaje no supervisado** aplicados a datos de texto e imágenes. Los tres problemas comparten un principio fundamental: **transformar objetos complejos en representaciones numéricas, reducir o reorganizar su dimensionalidad y medir similitud** para descubrir patrones, reconocer identidades o recomendar contenido.

### 🎯 Objetivos

- **Objetivo general:** Aplicar *clustering* jerárquico, Análisis de Componentes Principales (**PCA**) y Factorización de Matrices No Negativas (**NMF**) a tres problemas prácticos, evaluando e interpretando sus resultados.
- **Objetivos específicos:**
  1. Comparar criterios de *linkage* en el dataset **20 Newsgroups** e interpretar la estructura temática obtenida.
  2. Construir un sistema de reconocimiento facial basado en **Eigenfaces (PCA)** y clasificadores clásicos, sin redes neuronales.
  3. Diseñar un recomendador de noticias mediante **NMF** y **similitud de coseno** sobre un catálogo temático.

---

## 🏆 Resumen de Resultados

| Caso | Dataset | Técnica Principal | Resultado Destacado | Notebook |
| :--- | :--- | :--- | :--- | :---: |
| **1. Agrupamiento de textos** | 20 Newsgroups *(2 897 docs)* | `TF-IDF` + `LSA` + Clustering Jerárquico | **Ward** fue el mejor criterio (`V-Measure: 0.3304`, `Pureza: 35.2%`) | [Abrir](./caso_01-Linkage.ipynb) |
| **2. Reconocimiento facial** | Olivetti Faces *(400 imágenes)* | `PCA (Eigenfaces)` + `SVM Lineal` | **99 / 100** rostros de prueba reconocidos (`99.0%` Acc, `99.14%` F1) | [Abrir](./Caso_02_Eigenfaces_PCA_Olivetti.ipynb) |
| **3. Recomendador de noticias** | Catálogo NVIDIA *(30 noticias)* | `TF-IDF` + `NMF (6 temas)` + Coseno | **Precisión@3 de 95.6%** (`86 / 90` recomendaciones en la misma sección) | [Abrir](./Caso_3_Recomendador_NMF.ipynb) |

```mermaid
flowchart LR
    A["📄 Datos Crudos<br/>(Texto e Imágenes)"] --> B["🔢 Representación Numérica<br/>TF-IDF / Vectores de Píxeles"]
    B --> C1["🌳 Caso 1: LSA + Clustering Jerárquico<br/>Ward · Average · Complete · Single"]
    B --> C2["👤 Caso 2: PCA (Eigenfaces)<br/>Compresión + SVM Lineal + DFFS"]
    B --> C3["📰 Caso 3: NMF (X ≈ WH)<br/>6 Temas + Similitud de Coseno"]
    C1 --> D1["V-Measure: 0.3304"]
    C2 --> D2["Accuracy Test: 99.0%"]
    C3 --> D3["Precisión@3: 95.6%"]
```

---

## 📁 Estructura del Repositorio

```text
Actividad 5/
├── caso_01-Linkage.ipynb                    # Caso 1: Clustering jerárquico en 20 Newsgroups
├── Caso_02_Eigenfaces_PCA_Olivetti.ipynb    # Caso 2: Reconocimiento facial con Eigenfaces (PCA)
├── Caso_3_Recomendador_NMF.ipynb            # Caso 3: Sistema recomendador de noticias con NMF
└── README.md                                # Documentación del proyecto
```

---

## 🌳 Caso 1: Clustering Jerárquico en 20 Newsgroups

### ⚙️ Pipeline y Datos
- **Dataset:** `20 Newsgroups` (18 846 mensajes en 20 categorías), limpiado eliminando encabezados, firmas y citas.
- **Muestreo:** Muestra estratificada de 3 000 documentos → **2 897 documentos** con contenido útil.
- **Vectorización y reducción:** `TF-IDF` (5 000 términos) → `LSA` (`TruncatedSVD`, 20 componentes con normalización L2).
- **Agrupamiento:** 4 criterios de *linkage* con $k = 20$ (*ward* con distancia euclídea; *average*, *complete* y *single* con distancia coseno).

### 📊 Comparación de Criterios de *Linkage*

| Linkage | Métrica de Distancia | Silhouette | ARI | V-Measure | Pureza | Grupo Mayor |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ward`** ⭐ | Euclídea | **0.1671** | **0.1905** | **0.3304** | **35.2 %** | **9.5 %** |
| `average` | Coseno | 0.1301 | 0.1634 | 0.3123 | 28.9 % | 21.4 % |
| `complete` | Coseno | 0.0856 | 0.1526 | 0.2821 | 29.4 % | 12.0 % |
| `single` | Coseno | −0.3135 | 0.0000 | 0.0220 | 6.6 % | 98.8 % |

> [!TIP]
> **Hallazgos clave con Ward:**
> - **Grupos equilibrados:** entre 48 y 276 documentos por clúster, evitando el encadenamiento severo de `single` (que concentró 2 863 documentos en un solo grupo).
> - **Temas nítidos:** criptografía (`92.3%`), ventas (`73.8%`), Windows (`56.2%`) y X11 (`53.2%`).
> - **Categorías afines y macro-temas:** agrupó hockey con béisbol (`95.7%`) y religión con ateísmo (`>82%`). Al evaluar en **7 macro-familias**, la pureza asciende de **35.2 % a 61.6 %**.

> [!NOTE]
> **Limitación observada:** Las 20 componentes de LSA explican solo el **5.57 %** de la varianza total (`ARI = 0.19`), por lo que recupera bien la estructura macro-temática pero no separa con precisión las 20 subcategorías finas.

---

## 👤 Caso 2: Reconocimiento de Rostros con Eigenfaces (PCA)

### ⚙️ Pipeline y Formulación
- **Dataset:** `Olivetti Faces` — 400 imágenes en escala de grises de $64 \times 64$ píxeles (40 personas, 10 fotos c/u).
- **División:** Estratificada en **300 imágenes de entrenamiento** y **100 de prueba** (PCA ajustado exclusivamente en entrenamiento para evitar fuga de datos).
- **Proyección y reconstrucción** en el subespacio de las primeras $k$ Eigenfaces:

$$\omega = U_k^{\top}(x - \mu), \qquad \hat{x} = \mu + U_k \omega$$

### 📉 Compresión y Calidad de Reconstrucción (Conjunto de Prueba)

Para retener el **80 %, 90 %, 95 % y 99 %** de la varianza se requieren **26, 61, 108 y 211 Eigenfaces**, respectivamente.

| Componentes ($k$) | Varianza Explicada (%) | Compresión (%) | MSE | PSNR (dB) |
| :---: | :---: | :---: | :---: | :---: |
| `10` | 65.59 % | 99.76 % | 0.00683 | 21.65 |
| `30` | 82.20 % | 99.27 % | 0.00423 | 23.74 |
| `60` | 89.87 % | 98.54 % | 0.00313 | 25.05 |
| `100` | 94.42 % | 97.56 % | 0.00251 | 26.00 |
| `150` | 97.27 % | 96.34 % | 0.00211 | 26.75 |
| `250` | 99.61 % | 93.90 % | 0.00170 | 27.69 |

### 🎯 Comparación de Clasificadores (Validación Cruzada 5-Fold)

| Clasificador | Mejor $k$ | CV 5-Fold (%) | Exactitud Prueba (%) | F1-Score (%) |
| :--- | :---: | :---: | :---: | :---: |
| **SVM Lineal** ⭐ | `200` | **95.33 %** | **99.0 %** | **99.14 %** |
| Regresión Logística | `200` | 94.67 % | 98.0 % | 97.95 % |
| SVM RBF | `80` | 94.33 % | 99.0 % | 99.14 % |
| 1-NN Coseno | `50` | 94.00 % | 93.0 % | 91.31 % |
| 1-NN Euclidiano (clásico) | `150` | 90.67 % | 95.0 % | 94.37 % |

> [!IMPORTANT]
> - **Modelo seleccionado:** **SVM Lineal (`k = 200`)** con `95.33 ± 1.25 %` en validación cruzada y **99 / 100 aciertos** en prueba (el único error fue confundir al sujeto 21 con el 38 en una expresión con ojos cerrados y boca abierta).
> - **Detección fuera de distribución (DFFS):** Con umbral `5.91`, el sistema aceptó un rostro real (`2.52`) y rechazó una imagen de ruido aleatorio (`18.17`).

---

## 📰 Caso 3: Recomendador de Noticias con NMF

### ⚙️ Pipeline y Formulación
- **Dataset:** Catálogo de **30 noticias en español sobre NVIDIA** (publicaciones de 2026, fecha de corte 25 de noviembre), organizadas en 6 secciones: *crisis en la dirección, gestión de equipos, formación, reconocimientos, alianzas y resultados*.
- **Factorización:** Títulos y resúmenes transformados a una matriz `TF-IDF` $X \in \mathbb{R}^{30 \times 106}$, aproximada con **NMF** ($X \approx WH$, 6 temas).
- **Similitud:** Normalización L2 de las filas de $W$ y cálculo de similitud de coseno:

$$\text{sim}(a, b) = \frac{w_a \cdot w_b}{\|w_a\| \, \|w_b\|}$$

### 🏷️ Temas Descubiertos por NMF

| Tema | Palabras con Mayor Peso | Interpretación |
| :---: | :--- | :--- |
| **1** | `directorio`, `huang`, `regreso`, `jensen`, `renuncia`, `presidente` | Crisis en la dirección |
| **2** | `ingresos`, `trimestre`, `fiscal`, `dólares`, `millones`, `año` | Resultados |
| **3** | `alianza`, `acuerdo`, `empresas`, `diseño`, `industrial`, `probar` | Alianzas |
| **4** | `equipo`, `huang`, `reuniones`, `trabajo`, `reunión`, `describió` | Gestión de equipos |
| **5** | `trayectoria`, `ceremonia`, `fundador`, `reconocimiento`, `huang`, `honorario` | Reconocimientos |
| **6** | `formación`, `programa`, `estudiantes`, `prácticas`, `práctica`, `investigación` | Formación |

### 🔍 Ejemplo de Recomendación (Consulta: noticia del 08/11 sobre infidelidad de Jensen Huang)

| Ranking | Fecha | Noticia Recomendada | Similitud |
| :---: | :---: | :--- | :---: |
| **1** | `20/11` | Dos directivos desmienten una carta que exigía el regreso de Huang | **0.9840** |
| **2** | `12/11` | NVIDIA anuncia la renuncia de Jensen Huang | **0.9823** |
| **3** | `23/11` | El directorio de NVIDIA vota por el regreso de Jensen Huang | **0.9738** |

> [!TIP]
> **Capacidad semántica:** Las tres recomendaciones siguen directamente el hilo narrativo de la crisis directiva, mientras que una noticia sobre un premio a Jensen Huang obtiene solo `0.1320` de similitud (compartir el nombre no basta). En todo el catálogo, el sistema alcanzó una **Precisión@3 de 95.6 %** (`86 / 90` aciertos en la misma sección).

---

## 🚀 Instalación y Ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/Renso-Choquepata/modelos-de-clustering-jer-rquico-PCA-y-NMF.git
cd modelos-de-clustering-jer-rquico-PCA-y-NMF
```

### 2. Crear un entorno virtual e instalar dependencias

```bash
python -m venv .venv
# En Windows (PowerShell):
.venv\Scripts\Activate.ps1
# En Linux / macOS:
source .venv/bin/activate

pip install numpy pandas scikit-learn scipy matplotlib seaborn jupyter
```

### 3. Ejecutar los cuadernos

```bash
jupyter notebook
```

> [!NOTE]
> Los datasets **20 Newsgroups** (Caso 1) y **Olivetti Faces** (Caso 2) se descargan automáticamente mediante `scikit-learn` en la primera ejecución. El catálogo del Caso 3 está integrado directamente dentro del cuaderno.

---

## 📌 Conclusiones

- **Clustering Jerárquico:** `ward` fue superior a `average`, `complete` y `single` en todas las métricas evaluadas; los temas especializados se separan con claridad, mientras que las categorías semánticamente afines tienden a fusionarse en macro-temas coherentes.
- **PCA (Eigenfaces):** La proyección en el subespacio de componentes principales logra una compresión superior al 95 % manteniendo suficiente información discriminativa para alcanzar **99 % de exactitud** con un clasificador lineal clásico (`SVM`).
- **NMF:** La factorización no negativa genera temas aditivos e interpretables que permiten recomendar contenido relevante y explicar transparentemente la similitud entre documentos.

---

## 👥 Equipo de Trabajo

| Rol | Nombre |
| :--- | :--- |
| **Docente** | Ing. Fernandez Chambi Mayenka |
| **Estudiante** | Ccapa Mamani Franklyn Antony |
| **Estudiante** | Choquepata Puma Renso Erik |
| **Estudiante** | Gutierrez Arrapi Kevin Diego |
| **Estudiante** | Mamani Zapana Edward |

---

## 📚 Referencias

- Pedregosa, F. et al. (2011). *Scikit-learn: Machine learning in Python*. Journal of Machine Learning Research, 12, 2825–2830.
- Turk, M., & Pentland, A. (1991). *Eigenfaces for recognition*. Journal of Cognitive Neuroscience, 3(1), 71–86.
- Lee, D., & Seung, H. S. (1999). *Learning the parts of objects by non-negative matrix factorization*. Nature, 401, 788–791.
- NVIDIA (2026). *A message to our company*. https://nvidianews.nvidia.com/news/a-message-to-our-company
