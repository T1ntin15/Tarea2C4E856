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
