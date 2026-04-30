#Explicación cuadratura gaussiana:

Este método consiste en tomar una intregal cualquiera y convertirla en una serie numérica de la siguiente manera: 

$$\int_{a}^{b}dxf(x)\approx \sum_{k=1}^{N}w_{k}f(x_{k})$$

Donde se tiene que $w_{k}$ es el peso y $x_{k}$ es el punto de muestreo.

Cada peso se obtiene de la siguiente ecuación:

$$w_{k}=\left[ \frac{2}{1-x^2} \left( \frac{dP_{N}}{dx} \right)^{-2} \right]_{x=x_{k}}$$

Con $x_{k}$ los ceros de los Polinomios de Legendre ($P_{N}$) de orden N.


Los puntos de muestreo no son equidistantes, lo que dos da una mayor cantidad de grados de libertad para la misma discretización de N, lo que nos aporta una mayor información de la función en estos puntos. 

Con N puntos, la cuadratura gaussiana se vuelve exacta para un polinomio de grado 2N-1
