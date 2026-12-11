# Investigación de Operaciones (IO)

Se reúnen notebooks y ejercicios de Investigación de Operaciones. En cada notebook se presentan el código, las gráficas y una explicación paso a paso del método y de los resultados.

## Notebooks disponibles

### Tutorial de NetworkX

Se resuelven tres problemas de redes con NetworkX. En cada caso se construye la red a partir de los datos del enunciado, se calcula la solución y se representa gráficamente.

Se explica cada comando al utilizarlo y se incluyen las imágenes del enunciado junto con las comprobaciones de los resultados.

- [Ver el notebook en GitHub](notebooks/TutorialNetworkx.ipynb).
- [Abrir el notebook en Google Colab](https://colab.research.google.com/github/Mar9718/Investigacion-de-operaciones/blob/main/notebooks/TutorialNetworkx.ipynb).

En el primer inciso se obtiene un árbol de expansión mínima para conectar todos los nodos con el menor costo total. En el segundo se encuentran las rutas más cortas del nodo 1 al nodo 7. En el tercero se calcula el flujo máximo con Edmonds–Karp. Se comprueba que el flujo respete las capacidades de los arcos y que, en cada nodo intermedio, el flujo de entrada sea igual al de salida. La optimalidad se verifica al comparar el flujo con la capacidad de un corte mínimo. También se muestran distintas distribuciones del flujo que alcanzan el mismo valor.

### Cadenas absorbentes en un laberinto y un tablero (Tarea 5)

Se resuelven dos ejercicios mediante simulación. Para cada uno se presentan el enunciado, la figura, el código, la comparación con la solución analítica y la interpretación de los resultados.

En el laberinto se elige una puerta al azar en cada paso hasta llegar a la comida o a la descarga. Como en el enunciado se deja abierto el compartimento inicial, se calculan las probabilidades desde los estados 0 a 6 y se destaca el caso que parte de 0. En el tablero se parte de la casilla 1, se aplican las escaleras y las serpientes sin añadir tiradas y se termina al alcanzar o rebasar la casilla 20. También se explica cómo cambia el resultado al exigir la llegada exacta.

Se simulan un millón de trayectorias completas por caso con la semilla `20261102`. Se comparan las estimaciones con los valores analíticos y se calcula el error estándar de Monte Carlo. Para el promedio de tiradas se presenta además un intervalo de confianza aproximado del 95 %.

- [Ver el notebook en GitHub](notebooks/IO_Tarea5_Cadenas_absorbentes_simulacion.ipynb).
- [Abrir el notebook en Google Colab](https://colab.research.google.com/github/Mar9718/Investigacion-de-operaciones/blob/main/notebooks/IO_Tarea5_Cadenas_absorbentes_simulacion.ipynb).
- [Ver el enunciado original](materiales/Tarea5_Cadenas_absorbentes/enunciado_original.png).

Al partir del estado 0 del laberinto se obtiene una probabilidad simulada de **0.499697**, frente al valor exacto de **0.5**. En el tablero, al terminar en la casilla 20 o después de ella, se obtiene un promedio de **6.894569 tiradas** por simulación, frente al valor analítico de **6.898346651**.

### Política de inventario de LubeCar (tercer parcial)

Se resuelve el ejemplo 11.2-2 de la séptima edición de Taha con SymPy y `scipy.optimize`. Se compara el costo diario con y sin descuento para determinar cuánto aceite pedir y cuándo colocar el siguiente pedido.

Con los datos de la solución de Taha, conviene **pedir 1000 galones cuando queden 375**. El costo mínimo es de **482.50 dólares por día**. Las gráficas muestran el salto de precio al alcanzar el descuento y el nivel de inventario durante dos ciclos.

- [Ver el notebook en GitHub](notebooks/IO_Tercer_Parcial_LubeCar.ipynb).
- [Abrir el notebook en Google Colab](https://colab.research.google.com/github/Mar9718/Investigacion-de-operaciones/blob/main/notebooks/IO_Tercer_Parcial_LubeCar.ipynb).

## Ejecución de los notebooks

Los notebooks se pueden abrir en Google Colab mediante los enlaces de cada ejercicio o en Jupyter con Python 3. Las celdas se ejecutan en orden, desde la primera hasta la última.

Para los ejercicios de redes se utilizan **NetworkX** y **Matplotlib**. Si se requiere instalarlos, se ejecuta la siguiente celda.

```python
%pip install networkx matplotlib
```

Para la simulación de cadenas absorbentes se utilizan **NumPy** y **Numba**.

```python
%pip install numpy numba
```

Para el ejercicio de inventarios se usan SymPy, SciPy, NumPy, pandas y Matplotlib.

```python
%pip install sympy scipy numpy pandas matplotlib
```

Antes de repetir una ejecución completa, se reinicia el kernel y se ejecutan todas las celdas en orden. Las figuras de los enunciados se incluyen en los notebooks correspondientes.

## Sobre los ejercicios

En los ejercicios de redes se utilizan los datos del enunciado. Para el árbol de expansión mínima se considera una red sin dirección. En los problemas de rutas más cortas y flujo máximo se conserva la dirección de los arcos.

Al dibujar las redes se fija la semilla para conservar la posición de los nodos entre ejecuciones. Los costos y las capacidades de los arcos se toman del enunciado.

En la simulación de cadenas absorbentes se fija la semilla para reproducir los recorridos. Cada trayectoria se sigue hasta la absorción. Las probabilidades y los promedios se estiman por Monte Carlo y están sujetos a variación muestral.
