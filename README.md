# Extreme Value Theory (EVT) en Python  
### Block Maxima (GEV) & Peaks Over Threshold (POT – GPD) aplicados a series financieras

Este repositorio contiene una implementación completa y modular de la **Teoría de Valores Extremos (EVT)** aplicada a series temporales, con ejemplos tanto simulados como reales.  
El objetivo es estudiar el comportamiento de **eventos extremos** —especialmente pérdidas financieras severas— mediante los enfoques:

- **Block Maxima (GEV)**  
- **Peaks Over Threshold (POT – GPD)**  

Estos métodos permiten modelar de manera realista el riesgo de cola, calcular niveles de retorno y estimar pérdidas extremas que distribuciones tradicionales no pueden capturar.

---

## Contenido del repositorio
Script modular con:

- Simulación de series con colas pesadas (t-Student)  
- Cálculo de máximos por bloque  
- Ajuste de distribución **GEV** (Block Maxima)  
- Ajuste de **GPD** (POT) sobre excesos  
- Cálculo de:
  - VaR extremo  
  - Expected Shortfall (ES)  
  - Niveles de retorno  
  - Probabilidades de excedencia  
- Visualización:
  - Histogramas  
  - QQ-Plots  
  - Gráficos de bloques y excesos

Todo está organizado en funciones reutilizables para mayor claridad y mantenimiento.

---

## Enfoques incluidos

### 1. Block Maxima (GEV)

Divide la serie en bloques (por ej., 50 días) y modela el máximo de cada bloque usando la distribución **GEV (Generalized Extreme Value)**.

Permite responder:

- ¿Cuál es la peor pérdida típica por período?
- ¿Cuánto se espera perder “una vez cada T bloques”?
- ¿Existe evidencia de cola pesada (ξ > 0)?

### 2. POT – Peaks Over Threshold (GPD)

Modela los excesos sobre un umbral alto mediante la **Generalized Pareto Distribution (GPD)**.

Permite:

- Estimar colas profundas del lado derecho (pérdidas grandes).
- Calcular probabilidades de eventos más extremos que los observados.
- Extrapolar niveles de pérdida “una vez cada T días”.


### Aplicaciones en Finanzas

EVT es ampliamente usado en:

Cálculo de VaR de cola extrema
* Stress testing
* Gestión de riesgos de mercado
* Seguros y catástrofes
* Análisis de drawdowns severos
* Modelos de pérdida operativa
* Frente a distribuciones normales o t, EVT permite modelar colas más realistas e identificar verdaderos riesgos extremos.
