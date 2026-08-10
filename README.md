# Trabajo Práctico Integrador — Módulo Python

**Maestría en Econometría / Maestría en Economía Aplicada — Universidad Torcuato Di Tella**
Docente: Ian Evangelos Bounos — 2026

## Integrantes

- Macarena Aramburu (MECAP)
- Ataliva Laprovitta (MEC)
- Kevin Rodriguez Cuellar (MECAP)

## Descripción

Este trabajo integra las herramientas vistas a lo largo del módulo de Python: implementación manual de estimadores, simulaciones Monte Carlo y visualización de datos, aplicadas a tres ejercicios independientes de econometría.

### Parte 1 — Robustez ante contaminación de muestras

- **1.1** Comparación de la media y la mediana muestral como estimadores de tendencia central, bajo distintos niveles de contaminación por outliers (0%, 5%, 10%, 20%). Se calcula sesgo y ECM empírico mediante $M=1000$ simulaciones y se identifica a partir de qué nivel de contaminación la mediana domina en ECM.
- **1.2** Comparación de OLS (estimado a mano con la fórmula matricial) y LAD (estimado minimizando la suma de residuos absolutos) como estimadores de $\beta_1$ en un modelo de regresión lineal simple, bajo el mismo esquema de contaminación aplicado al término de error. $M=500$ simulaciones por nivel.

### Parte 2 — Paradoja de Simpson y sesgo por variable omitida

Simulación de un modelo con dos variables confusoras ($Z$ y $W$) que afectan simultáneamente a la variable de interés ($X$) y a la variable dependiente ($Y$), calibrado para que:

- la regresión marginal $Y \sim X$ dé un coeficiente estadísticamente nulo,
- la regresión condicional $Y \sim X + Z$ dé un coeficiente negativo,
- la regresión condicional $Y \sim X + W$ dé un coeficiente positivo,

a pesar de que el efecto causal verdadero de $X$ sobre $Y$ es cero. Se muestra empíricamente, con $M=1000$ simulaciones para distintos tamaños de muestra, que el sesgo por variable omitida no desaparece al aumentar $N$ (solo se reduce su varianza), y se ilustra la paradoja con gráficos y una animación.

### Parte 3 — Análisis empírico con Gapminder

Usando el dataset Gapminder, se analiza el caso de **Honduras**:

- **Pregunta A (Convergencia):** evolución de la brecha de esperanza de vida de Honduras respecto al promedio mundial entre 1952 y 2007.
- **Pregunta B (Atipicidad):** identificación y cuantificación del período de mayor desviación de Honduras respecto al promedio de América, vinculado a hechos históricos (ajuste estructural de los 90, epidemia de VIH/SIDA, Huracán Mitch de 1998).

## Cómo ejecutar el notebook

1. Abrir `Examen_Python.ipynb` en [Google Colab](https://colab.research.google.com).
2. Ejecutar todas las celdas en orden (`Entorno de ejecución → Ejecutar todas`). El notebook corre de principio a fin sin necesidad de modificaciones ni archivos externos (el dataset de Gapminder se descarga automáticamente desde una URL pública).
3. La simulación de la Parte 2 (celda de $M=1000$ simulaciones para 6 tamaños de muestra distintos) tarda aproximadamente 3 minutos en correr.

### Dependencias

Todas las librerías utilizadas (`numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`) vienen preinstaladas en el entorno de Google Colab — no se requiere instalación adicional.

### Reproducibilidad

El notebook usa una semilla fija (`SEED = 43746430`) definida al inicio, reutilizada de forma consistente en todos los bloques de simulación de las Partes 1 y 2. La Parte 3 no requiere semilla, ya que trabaja sobre datos reales.
