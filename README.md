[README.md](https://github.com/user-attachments/files/28520123/README.md)
# Rossmo CBA

Plugin de QGIS para **perfilamiento geográfico criminal** mediante el algoritmo **Criminal Geographic Targeting (CGT)** de Kim Rossmo. Genera una superficie de probabilidad para estimar el área de residencia u operaciones de un ofensor serial. Desarrollado para la Licenciatura en Seguridad de la UNVM.

---

## ¿Qué hace este plugin?

El modelo de Rossmo parte de la hipótesis de que los delincuentes seriales operan en función de su espacio de actividad cotidiano: hay una zona de confort cercana al hogar donde no delinquen (para evitar ser reconocidos) y una zona de caza más alejada donde concentran sus delitos. A partir de la distribución espacial de los crímenes conocidos, el algoritmo CGT calcula una superficie de probabilidad que indica dónde es más probable que resida o opere el ofensor.

**Resultados del análisis:**

- **Capa raster de probabilidad** — superficie coloreada de 0 a 100 que indica la probabilidad relativa de que el anchor point se encuentre en cada zona
- **Anchor point estimado** — punto de máxima probabilidad con coordenadas precisas (lat/lon)
- **CGT Hit Score** — porcentaje del área de caza que debe buscarse para incluir al anchor point real (métrica de evaluación del modelo)
- **Informe del análisis** — texto completo con todos los parámetros y métricas

---

## Instalación

### 1. Instalar el plugin en QGIS

1. Descargar el `.zip` de este repositorio
2. En QGIS: **Complementos → Administrar e instalar complementos → Instalar desde ZIP**
3. Seleccionar el archivo descargado

### 2. Instalar dependencias Python

Abrir la **Consola Python de QGIS** (`Complementos → Consola Python`) y ejecutar:

```python
import subprocess, sys
subprocess.run([
    sys.executable, "-m", "pip", "install",
    "geopandas>=0.14.0", "pandas>=2.0.0", "numpy>=1.24.0",
    "pyproj>=3.5.0", "shapely>=2.0.0", "matplotlib>=3.7.0",
    "--user"
])
```

---

## Uso

### Fuentes de datos compatibles

- **Capa de puntos QGIS** — cualquier capa vectorial de puntos del proyecto activo
- **Datos DPAD** — compatible con las columnas estándar del sistema de la Policía de Córdoba
- Mínimo requerido: **3 sitios de crimen** del mismo ofensor o serie

### Parámetros del modelo

| Parámetro | Descripción | Valor típico |
|-----------|-------------|--------------|
| **B** (buffer) | Radio de la zona de confort en metros — área cercana al hogar donde el ofensor evita actuar | 300–800 m |
| **f** (exponente exterior) | Decaimiento de probabilidad con la distancia fuera del buffer | 1.0–2.0 |
| **g** (exponente interior) | Decaimiento dentro del buffer | 1.0–2.0 |
| **k** (coeficiente) | Factor de calibración global | 1.0 |
| **Paso de grilla** | Resolución espacial del raster de salida | 50–200 m |

> **Referencia para B:** Rossmo sugiere como punto de partida la distancia promedio entre crímenes dividida por 2. El plugin calcula esta referencia automáticamente.

### Evaluación del modelo (CGT Hit Score)

Si se conoce el anchor point real del ofensor (por ejemplo, en casos resueltos para validación), el plugin calcula el **CGT Hit Score**: el porcentaje del área de caza que habría que recorrer, priorizando por probabilidad, hasta encontrar al ofensor.

| CGT Hit Score | Interpretación |
|---------------|----------------|
| ≤ 5% | Excelente — el modelo reduce la búsqueda al mínimo |
| 5–15% | Bueno |
| 15–30% | Moderado — considerar ajustar parámetros |
| > 30% | Limitado — revisar parámetros o cantidad de crímenes |

---

## Fórmula CGT

$$P(i,j) = k \sum_{n=1}^{C} \left[ \frac{\varphi_{ij}}{(|X_i - x_n| + |Y_j - y_n|)^f} + \frac{(1-\varphi_{ij}) \cdot B^{g-f}}{(2B - |X_i - x_n| - |Y_j - y_n|)^g} \right]$$

Donde:
- $\varphi_{ij} = 1$ si la distancia Manhattan al crimen supera $B$ (fuera del buffer)
- $\varphi_{ij} = 0$ dentro del buffer (zona de confort)
- $B$ = radio del buffer
- $f, g$ = exponentes de decaimiento
- $C$ = cantidad de crímenes conocidos

La distancia utilizada es **Manhattan** (taxicab), que aproxima mejor el desplazamiento real en entornos urbanos. La proyección para el cálculo de distancias es **POSGAR 2007 / Argentina faja 3 (EPSG:5345)**.

**Referencias:**
- Rossmo, D.K. (2000). *Geographic Profiling*. CRC Press.
- Suárez-Meaney et al. (2017). Predictibilidad locacional y perfilamiento geográfico en el homicidio serial con gvSIG. *Revista Mapping*, 26(182), 52–63.

---

## Requisitos

- QGIS ≥ 3.22
- Python ≥ 3.9
- Dependencias: `geopandas`, `pandas`, `numpy`, `pyproj`, `shapely`, `matplotlib`

---

## Contexto académico

| | |
|---|---|
| **Institución** | Universidad Nacional de Villa María (UNVM) |
| **Carrera** | Licenciatura en Seguridad |
| **Asignatura** | Nuevas Tecnologías Aplicadas a la Gestión de la Seguridad |
| **Cátedra** | Cátedra Nuevas Tecnologías Aplicadas a la Gestión de la Seguridad — UNVM |

---

## Plugins relacionados

- [Crime Analyst CBA](../crime_analyst_cba) — exploración y filtrado de datos del DPAD
- [Near Repeat CBA](../near_repeat_cba) — análisis de victimización cercana y repetida (Knox test)
