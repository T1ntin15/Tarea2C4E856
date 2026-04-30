#Ejecución del código:
Para la genereación del valor de la integral meidante el método de cuadratura gaussiana se deben de seguir los siguientes pasos:

1. Generar y definir mediante variables los pesos (w) y los puntos de muestreo (x) para N, mediante polinomios de Legendre, llamando de la función gaussxw(N) de la siguiente manera:
x,w=gaussxw(N)
2. Recalcular y guardar en nuevas variables los pesos y los punto de muestreo para los nuevos límites de integración. Esto mediante la función gaussxwab(a,b,x,w) donde a es el límite inferior, b el límite superior y x y w los puntos de muestreo y los pesos ya definidos en el paso anterior de la siguiente manera:
Rx,Rw=gaussxwab(a,b,x,w)
3.  Calcular el valor de la integral mediante la suma de los productos de la evaluación de la función (func) en el punto de muestreo reescalado y el peso reescalado. Esto se realiza de la siguiente manera:
I=np.sum(func(Rx)*Rw)
