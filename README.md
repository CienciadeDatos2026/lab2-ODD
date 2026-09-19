# Laboratorio 2: Visualización de datos - ODD

## 📌 Datos del Equipo

- **Nombre:** ODD (O'Reilly-Driven Decision)
- **Integrantes:**
    - Araujo, Sabrina
    - Ferrazzano, Agustín
    - Kozak Riehme, Paula
    - Leconte, Santiago
    - Rodríguez Scornik, Matías

## 🎯 Objetivos de la clase

Al finalizar la clase, el resto de los equipos va a poder:

- Distinguir las fluctuaciones observadas de una tendencia subyacente y explicar cuándo conviene mostrar ambas.
- Comparar promedios móviles y otros métodos de suavizado, reconociendo cómo la ventana o los parámetros modifican el resultado.
- Elegir una forma de representar tendencias acorde con los datos y justificar sus escalas, unidades y límites de interpretación.
- Reconocer cuándo un gráfico de tendencias resulta *ugly*, *bad* o *wrong* y explicar cómo corregirlo.

Aplicaremos estos criterios a Properati Argentina. Antes de graficar, verificaremos qué representa cada registro, cómo se distribuyen las fechas y qué cambios de composición o valores faltantes podrían alterar la lectura de la tendencia. Si derivamos columnas, combinamos fuentes o usamos datos sintéticos, documentaremos su origen y propósito.

## Criterios de visualización

Para cada visualización seleccionada mostraremos cuatro versiones de la misma figura:

| Versión | Qué muestra |
| --- | --- |
| **Ideal** | Comunica el hallazgo con escalas, unidades y contexto adecuados. |
| **Ugly** | Conserva la información, pero presenta problemas estéticos. |
| **Bad** | Dificulta o sesga la interpretación de los datos. |
| **Wrong** | Representa los datos de forma objetivamente incorrecta. |

Explicaremos por qué elegimos cada gráfico, qué se puede interpretar de él y por qué sus otras versiones fallan. Priorizaremos pocas figuras bien justificadas sobre un catálogo de gráficos.

## 🗂️ Datos y preparación

El dataset reúne publicaciones de propiedades en venta y alquiler en Argentina. Incluye información como precio, superficie, ubicación y tipo de propiedad, que permite comparar segmentos del mercado inmobiliario y explorar cómo cambian sus valores en el tiempo. Cada registro corresponde a una publicación, por lo que las tendencias que mostremos describirán los avisos disponibles en los datos y no necesariamente todas las operaciones inmobiliarias realizadas.

- **Dataset:** [Properati Argentina Dataset](https://www.kaggle.com/datasets/alejandroczernikier/properati-argentina-dataset), el mismo utilizado en el Lab 1.
- **Preparación:** [notebooks/limpieza_properati.ipynb](notebooks/limpieza_properati.ipynb).
- **Período, variables elegidas y criterios de limpieza:**

## 📂 Estructura del repositorio

```text
.
├── notebooks/
│   ├── limpieza_properati.ipynb   # Preparación de los datos
│   └── demo_equipo.ipynb          # Análisis y visualizaciones
├── requirements.txt
└── README.md
```

## ▶️ Cómo ejecutar

1. Clonar este repositorio y abrir una terminal en su carpeta.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias con `pip install -r requirements.txt`.
4. Abrir Jupyter y ejecutar primero el notebook de limpieza y luego el principal.

Las instrucciones para obtener los datos y cualquier paso adicional de ejecución se completarán cuando queden definidos en los notebooks.

## 🧩 Hallazgos y decisiones

justificacion de la eleccion de la tecnica

## 🙌 Referencias

- Wilke, Claus O. (2019). *Fundamentals of Data Visualization: A Primer on Making Informative and Compelling Figures*. O’Reilly Media. [Versión en línea](https://clauswilke.com/dataviz/).
- [Properati Argentina Dataset](https://www.kaggle.com/datasets/alejandroczernikier/properati-argentina-dataset) — Alejandro Czernikier (Kaggle). Versión utilizada pendiente de documentar.
