# Problema a resolver:
En este caso, contamos con el problema de resolver la siguiente integral:

$$\int_{0}^{\pi} \sin(x^2)\,dx$$

Que si lo observamos de una manera analítica es imposible de resolver. Por lo tanto, utilizaremos el método de cuadratura gaussiana para la resolución de la integral.
#Explicación cuadratura gaussiana:

Este método consiste en tomar una intregal cualquiera y convertirla en una serie numérica de la siguiente manera: 

$$\int_{a}^{b}dxf(x)\approx \sum_{k=1}^{N}w_{k}f(x_{k})$$

Donde se tiene que $w_{k}$ es el peso y $x_{k}$ es el punto de muestreo.

Cada peso se obtiene de la siguiente ecuación:

$$w_{k}=\left[ \frac{2}{1-x^2} \left( \frac{dP_{N}}{dx} \right)^{-2} \right]_{x=x_{k}}$$

Con $x_{k}$ los ceros de los Polinomios de Legendre ($P_{N}$) de orden N.


Los puntos de muestreo no son equidistantes, lo que dos da una mayor cantidad de grados de libertad para la misma discretización de N, lo que nos aporta una mayor información de la función en estos puntos. 

Con N puntos, la cuadratura gaussiana se vuelve exacta para un polinomio de grado 2N-1
#Ejecución del código:
Para la genereación del valor de la integral meidante el método de cuadratura gaussiana se deben de seguir los siguientes pasos:

1. Generar y definir mediante variables los pesos (w) y los puntos de muestreo (x) para N, mediante polinomios de Legendre, llamando de la función gaussxw(N) de la siguiente manera:
x,w=gaussxw(N)
2. Recalcular y guardar en nuevas variables los pesos y los punto de muestreo para los nuevos límites de integración. Esto mediante la función gaussxwab(a,b,x,w) donde a es el límite inferior, b el límite superior y x y w los puntos de muestreo y los pesos ya definidos en el paso anterior de la siguiente manera:
Rx,Rw=gaussxwab(a,b,x,w)
3.  Calcular el valor de la integral mediante la suma de los productos de la evaluación de la función (func) en el punto de muestreo reescalado y el peso reescalado. Esto se realiza de la siguiente manera:
I=np.sum(func(Rx)*Rw)

def gaussxw(N):
    
    """Calcula los puntos y pesos para la cuadratura de gauss.

    Args:
        N(int): Número de subregiones de integración.  

    Returns:
        x (array): Puntos de muestreo.
        w (array): Pesos.

    Ejemplo:
        x,w=gaussxw(2)    
    """
    return x, w

def gaussxwab(a, b, x, w):
        
    """Reescala los puntos de muestreo y los pesos a los nuevos límites de integración.
    
    Args:
        a (float): Límite inferior.
        b (float): Límite superior.
        x (array): Puntos de muestreo.
        w (array): Pesos.

    Returns:
        Rx (array): Puntos de muestreo reescalados.
        Rw (array): Pesos reescalados.

    Ejemplo: 
        Rx,Rw=gaussxwab(0,2,x,w)
    """
    return 0.5 * (b - a) * x + 0.5 * (b + a), 0.5 * (b - a) * w 
    
def func(VarInd):
    
    """Devuelve el valor de la función en un punto.

    Args:
        VarInd (float): Punto en el cual se evalúa la función.
    
    Returns:
        I(float): Valor de la función evaluada en un punto.
    Ejemplo:
        I=func(0)
    """
    return np.sin(VarInd**2)
