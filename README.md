# Laboratorio 2: Visualización de datos - ODD

## 📌 Datos del Equipo

- **Nombre:** ODD (O'Reilly-Driven Decision)
- **Integrantes:**
    - Araujo, Sabrina
    - Ferrazzano, Máximo Agustín
    - Kozak Riehme, Paula
    - Leconte, Santiago
    - Rodríguez Scornik, Matías

## 🎯 Objetivos de la clase

Al finalizar la clase, el resto de los equipos va a poder:

- Distinguir las fluctuaciones observadas de una tendencia subyacente y explicar cuándo conviene mostrar ambas.
- Comparar promedios móviles y otros métodos de suavizado, reconociendo cómo la ventana o los parámetros modifican el resultado.
- Elegir una forma de representar tendencias acorde con los datos y justificar sus escalas, unidades y límites de interpretación.
- Reconocer cuándo un gráfico de tendencias resulta *ugly*, *bad* o *wrong* y explicar cómo corregirlo.

Aplicamos estos criterios a Properati Argentina. Cada registro corresponde a un aviso publicado, por lo que los gráficos describen los precios pedidos en las publicaciones y no los precios de operaciones concretadas.

## Técnica elegida para la actividad

El capítulo 14 de *Fundamentals of Data Visualization* presenta el suavizado, el ajuste de una forma funcional y la separación de la tendencia de otras variaciones. El notebook principal incluye ejemplos breves de LOESS, ajuste lineal y descomposición para explicar esas alternativas.

Para comparar las cuatro versiones de la actividad elegimos el **suavizado mediante medias móviles**. Todas parten de la misma serie de precio promedio por m² agregada por mes. Al cambiar la ventana de la media móvil y la forma de mostrar o calcular la curva, se puede discutir qué información conserva cada gráfico y qué problemas introduce.

## Criterios de visualización

Mostramos cuatro versiones de la misma serie mensual:

| Versión | Qué muestra |
| --- | --- |
| **Ideal** | Comunica el hallazgo con escalas, unidades y contexto adecuados. |
| **Ugly** | Conserva la información, pero presenta problemas estéticos. |
| **Bad** | Dificulta o sesga la interpretación de los datos. |
| **Wrong** | Representa los datos de forma objetivamente incorrecta. |

La comparación se desarrolla en las figuras A–D de `notebooks/demo_ODD.ipynb`. La clave y las justificaciones están al final del notebook para usarlas después de la votación.

## 🗂️ Datos y preparación

El dataset reúne publicaciones de propiedades en venta y alquiler en Argentina. Incluye información como precio, superficie, ubicación y tipo de propiedad, que permite comparar segmentos del mercado inmobiliario y explorar cómo cambian sus valores en el tiempo. Cada registro corresponde a una publicación, por lo que las tendencias que mostremos describirán los avisos disponibles en los datos y no necesariamente todas las operaciones inmobiliarias realizadas.

- **Dataset:** [Properati Argentina Dataset](https://www.kaggle.com/datasets/alejandroczernikier/properati-argentina-dataset), el mismo utilizado en el Lab 1.
- **Preparación:** [notebooks/limpieza_properati.ipynb](notebooks/limpieza_properati.ipynb).
- **Variable:** precio de publicación por m² en USD, calculado como `price / superficie_m2` después de los filtros de fecha, precio y superficie.
- **Archivos generados:** `data/properati_clean.csv` conserva los avisos limpios; `data/properati_agg_mensual.csv` contiene el promedio, la mediana y la cantidad de avisos por mes. La introducción usa el primero y las figuras A–D usan el segundo.

Los CSV se generan localmente y están excluidos de Git por `.gitignore`.

## 📂 Estructura del repositorio

```text
.
├── notebooks/
│   ├── limpieza_properati.ipynb   # Preparación de los datos
│   └── demo_ODD.ipynb             # Explicación y comparación de gráficos
├── data/                          # CSV generados localmente
├── requirements.txt
└── README.md
```

## ▶️ Cómo ejecutar

1. Clonar este repositorio y abrir una terminal en su carpeta.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias con `pip install -r requirements.txt`.
4. Abrir `notebooks/limpieza_properati.ipynb` y ejecutarlo desde la carpeta `notebooks/`. El notebook descarga el dataset con `kagglehub` si hay acceso y credenciales configuradas.
5. Abrir `notebooks/demo_ODD.ipynb` desde esa misma carpeta y ejecutar sus celdas. Los gráficos no están guardados en el repositorio: se generan al correr el notebook.

## 🙌 Referencias

- Wilke, Claus O. (2019). *Fundamentals of Data Visualization: A Primer on Making Informative and Compelling Figures*. O’Reilly Media. [Versión en línea](https://clauswilke.com/dataviz/).
- [Properati Argentina Dataset](https://www.kaggle.com/datasets/alejandroczernikier/properati-argentina-dataset) — Alejandro Czernikier (Kaggle). Versión utilizada pendiente de documentar.
