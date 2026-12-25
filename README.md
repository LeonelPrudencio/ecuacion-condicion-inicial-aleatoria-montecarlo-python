# Ecuación diferencial con condición inicial aleatoria: método de Monte Carlo

Implementación en Python de la solución analítica y la aproximación Monte Carlo de una ecuación diferencial ordinaria cuya condición inicial es una variable aleatoria uniforme.

## Problema

Se considera el problema de valores iniciales

$$
X'(t)=\\alpha(\\beta-X(t)), \\qquad X(0)=X_0, \\qquad X_0\\sim U(0,1).
$$

La solución analítica es

$$
X(t)=\\beta+(X_0-\\beta)e^{-\\alpha t}.
$$

A partir de esta expresión se obtienen

\[
\\mathbb{E}[X(t)]=\\beta+\\left(\\frac12-\\beta\\right)e^{-\\alpha t},
\\qquad
\\operatorname{Var}(X(t))=\\frac1{12}e^{-2\\alpha t}.
\]

**Nota conceptual:** la ecuación no contiene un término de difusión o ruido browniano. Por ello, el carácter aleatorio del modelo procede de la condición inicial `X0`, y es más preciso describirlo como una EDO con condición inicial aleatoria, no como una EDE estocástica impulsada por ruido.

## Contenido

- `notebooks/ecuacion_condicion_inicial_aleatoria_montecarlo.ipynb`: desarrollo analítico, verificación simbólica, simulación Monte Carlo y comparación de media y varianza.
- `docs/informe_resolucion_montecarlo.pdf`: informe original de la actividad.

## Tecnologías

- Python 3
- NumPy: generación de muestras y cálculo de estadísticos.
- Matplotlib: visualización de trayectorias y resultados.
- SymPy: verificación simbólica de la solución.

## Parámetros utilizados

| Parámetro | Valor |
|---|---:|
| `alpha` | 2 |
| `beta` | 3 |
| Número de simulaciones | 1000 |
| Intervalo temporal | [0, 5] |
| Puntos temporales | 200 |
| Distribución inicial | Uniforme U(0, 1) |

Se fija una semilla aleatoria para facilitar la reproducibilidad.

## Ejecución

1. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

2. Abrir el notebook con Jupyter o Google Colab.
3. Ejecutar las celdas en orden.

## Alcance y reproducibilidad

El notebook incluido es una reconstrucción organizada a partir del código y las fórmulas visibles en el PDF entregado. No es el archivo fuente original del entorno donde se desarrolló la actividad. Se ha fijado una semilla para que las simulaciones puedan reproducirse y se ha mantenido el modelo matemático y los parámetros reportados.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta `LICENSE`.
