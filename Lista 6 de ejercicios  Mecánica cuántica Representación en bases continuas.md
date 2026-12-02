

# Ejercicio 11. Cálculo del valor esperado de $\hat R^2$ mediante dos representaciones

Se tiene el operador

$$
\mathbb R=
\begin{pmatrix}
6&-2\\
-2&9
\end{pmatrix}
$$

y un estado normalizado arbitrario

$$
|\psi\rangle=
\begin{pmatrix}
a\\b
\end{pmatrix},
\qquad
|a|^2+|b|^2=1.
$$

Debemos calcular

$$
\langle\hat R^2\rangle
=
\langle\psi|\hat R^2|\psi\rangle
$$

de dos maneras diferentes.

## Parte (a). Cálculo directo mediante matrices

### 1. ¿Qué significa el valor esperado?

Para un estado normalizado $|\psi\rangle$, el valor esperado de un observable $\hat R$ es

$$
\langle\hat R\rangle
=
\langle\psi|\hat R|\psi\rangle.
$$

En nuestro caso queremos el valor esperado del operador al cuadrado:

$$
\boxed{
\langle\hat R^2\rangle
=
\langle\psi|\hat R^2|\psi\rangle.
}
$$

Es importante distinguir entre

$$
\langle\hat R^2\rangle
$$

y

$$
\langle\hat R\rangle^2.
$$

En general,

$$
\boxed{
\langle\hat R^2\rangle
\neq
\langle\hat R\rangle^2.
}
$$

La primera cantidad representa el promedio de los cuadrados de los resultados posibles de una medición de $R$. La segunda representa el cuadrado del promedio.

### 2. Calculamos la matriz $\mathbb R^2$

Tenemos

$$
\mathbb R^2=\mathbb R\mathbb R.
$$

Sustituimos:

$$
\mathbb R^2
=
\begin{pmatrix}
6&-2\\
-2&9
\end{pmatrix}
\begin{pmatrix}
6&-2\\
-2&9
\end{pmatrix}.
$$

Calculamos cada elemento:

$$
(\mathbb R^2)_{11}
=
6(6)+(-2)(-2)=40.
$$

$$
(\mathbb R^2)_{12}
=
6(-2)+(-2)(9)=-30.
$$

$$
(\mathbb R^2)_{21}
=
(-2)(6)+9(-2)=-30.
$$

$$
(\mathbb R^2)_{22}
=
(-2)(-2)+9(9)=85.
$$

Así,

$$
\boxed{
\mathbb R^2=
\begin{pmatrix}
40&-30\\
-30&85
\end{pmatrix}.
}
$$

### 3. Construimos el bra asociado al estado

Tenemos

$$
|\psi\rangle=
\begin{pmatrix}
a\\b
\end{pmatrix}.
$$

Su bra asociado es

$$
\boxed{
\langle\psi|
=
\begin{pmatrix}
a^*&b^*
\end{pmatrix}.
}
$$

Recuerda que, si los componentes del estado son complejos, debemos utilizar sus conjugados.

### 4. Calculamos el producto matricial

Por definición,

$$
\langle\hat R^2\rangle
=
\begin{pmatrix}
a^*&b^*
\end{pmatrix}
\begin{pmatrix}
40&-30\\
-30&85
\end{pmatrix}
\begin{pmatrix}
a\\b
\end{pmatrix}.
$$

Primero multiplicamos la matriz por el ket:

$$
\begin{pmatrix}
40&-30\\
-30&85
\end{pmatrix}
\begin{pmatrix}
a\\b
\end{pmatrix}
=
\begin{pmatrix}
40a-30b\\
-30a+85b
\end{pmatrix}.
$$

Ahora multiplicamos por el bra:

$$
\begin{aligned}
\langle\hat R^2\rangle
&=
a^*(40a-30b)
+
b^*(-30a+85b).
\end{aligned}
$$

Desarrollamos:

$$
\begin{aligned}
\langle\hat R^2\rangle
={}&40a^*a-30a^*b\\
&-30b^*a+85b^*b.
\end{aligned}
$$

Recordando que

$$
a^*a=|a|^2,
\qquad
b^*b=|b|^2,
$$

obtenemos

$$
\boxed{
\langle\hat R^2\rangle
=
40|a|^2+85|b|^2
-30(a^*b+b^*a).
}
$$

Como

$$
a^*b+b^*a=2\operatorname{Re}(a^*b),
$$

también podemos escribir

$$
\boxed{
\langle\hat R^2\rangle
=
40|a|^2+85|b|^2
-60\operatorname{Re}(a^*b).
}
$$

Este es el resultado de la parte (a).

---

## Parte (b). Cálculo mediante la base de estados propios de $\hat R$

Ahora realizaremos el mismo cálculo, pero utilizando una representación diferente.

La idea es expresar el estado $|\psi\rangle$ como combinación lineal de los estados propios de $\hat R$.

Esta representación tiene una ventaja: en la base propia de un operador, su matriz es diagonal.

### 1. Encontrar los valores propios de $\hat R$

Partimos de la ecuación de valores propios:

$$
\hat R|r\rangle=r|r\rangle.
$$

En forma matricial:

$$
(\mathbb R-r\mathbb I)\vec r=0.
$$

Para que exista una solución no trivial, debemos exigir

$$
\boxed{
\det(\mathbb R-r\mathbb I)=0.
}
$$

Sustituimos:

$$
\begin{vmatrix}
6-r&-2\\
-2&9-r
\end{vmatrix}=0.
$$

Calculamos el determinante:

$$
(6-r)(9-r)-4=0.
$$

Desarrollamos:

$$
54-15r+r^2-4=0.
$$

Por tanto,

$$
r^2-15r+50=0.
$$

Factorizando:

$$
(r-10)(r-5)=0.
$$

Los valores propios son

$$
\boxed{r_1=10,\qquad r_2=5.}
$$

### 2. Encontrar el ket propio asociado a $r_1=10$

Debemos resolver

$$
(\mathbb R-10\mathbb I)\vec r_1=0.
$$

Sustituimos:

$$
\begin{pmatrix}
6-10&-2\\
-2&9-10
\end{pmatrix}
\begin{pmatrix}
x\\y
\end{pmatrix}
=
\begin{pmatrix}
0\\0
\end{pmatrix}.
$$

Simplificando:

$$
\begin{pmatrix}
-4&-2\\
-2&-1
\end{pmatrix}
\begin{pmatrix}
x\\y
\end{pmatrix}
=
\begin{pmatrix}
0\\0
\end{pmatrix}.
$$

La primera ecuación es

$$
-4x-2y=0.
$$

Despejamos:

$$
y=-2x.
$$

Por tanto, un autovector es

$$
\begin{pmatrix}
1\\-2
\end{pmatrix}.
$$

Pero necesitamos normalizarlo.

Su norma es

$$
\sqrt{1^2+(-2)^2}=\sqrt5.
$$

Así,

$$
\boxed{
|r_1\rangle
=
\frac{1}{\sqrt5}
\begin{pmatrix}
1\\-2
\end{pmatrix},
\qquad r_1=10.
}
$$

### 3. Encontrar el ket propio asociado a $r_2=5$

Ahora resolvemos

$$
(\mathbb R-5\mathbb I)\vec r_2=0.
$$

Sustituyendo:

$$
\begin{pmatrix}
1&-2\\
-2&4
\end{pmatrix}
\begin{pmatrix}
x\\y
\end{pmatrix}
=
\begin{pmatrix}
0\\0
\end{pmatrix}.
$$

La primera ecuación es

$$
x-2y=0.
$$

Por tanto,

$$
x=2y.
$$

Un autovector es

$$
\begin{pmatrix}
2\\1
\end{pmatrix}.
$$

Su norma es

$$
\sqrt{2^2+1^2}=\sqrt5.
$$

Obtenemos

$$
\boxed{
|r_2\rangle
=
\frac{1}{\sqrt5}
\begin{pmatrix}
2\\1
\end{pmatrix},
\qquad r_2=5.
}
$$

### 4. Comprobamos la ortogonalidad

Los dos estados propios deben ser ortogonales porque $\hat R$ es hermítico y tienen valores propios distintos.

Calculamos:

$$
\begin{aligned}
\langle r_1|r_2\rangle
&=
\frac{1}{5}
\begin{pmatrix}
1&-2
\end{pmatrix}
\begin{pmatrix}
2\\1
\end{pmatrix}\\
&=\frac{1}{5}(2-2)\\
&=0.
\end{aligned}
$$

Por tanto, forman una base ortonormal.

### 5. Expandimos el estado arbitrario en la base propia de $\hat R$

El estado dado es

$$
|\psi\rangle=
a\begin{pmatrix}
1\\0
\end{pmatrix}
+
b\begin{pmatrix}
0\\1
\end{pmatrix}.
$$

Ahora queremos expresarlo como

$$
\boxed{
|\psi\rangle
=
c_1|r_1\rangle+c_2|r_2\rangle.
}
$$

Los coeficientes de esta expansión se calculan mediante

$$
c_1=\langle r_1|\psi\rangle,
$$

$$
c_2=\langle r_2|\psi\rangle.
$$

Para el primero:

$$
\begin{aligned}
c_1
&=
\frac{1}{\sqrt5}
\begin{pmatrix}
1&-2
\end{pmatrix}
\begin{pmatrix}
a\\b
\end{pmatrix}\\
&=\frac{a-2b}{\sqrt5}.
\end{aligned}
$$

Por tanto,

$$
\boxed{c_1=\frac{a-2b}{\sqrt5}.}
$$

Para el segundo:

$$
\begin{aligned}
c_2
&=
\frac{1}{\sqrt5}
\begin{pmatrix}
2&1
\end{pmatrix}
\begin{pmatrix}
a\\b
\end{pmatrix}\\
&=\frac{2a+b}{\sqrt5}.
\end{aligned}
$$

Por tanto,

$$
\boxed{c_2=\frac{2a+b}{\sqrt5}.}
$$

La expansión final es

$$
\boxed{
|\psi\rangle
=
\frac{a-2b}{\sqrt5}|r_1\rangle
+
\frac{2a+b}{\sqrt5}|r_2\rangle.
}
$$

### 6. Calculamos el valor esperado de $\hat R^2$

En la base propia del operador,

$$
\hat R|r_1\rangle=10|r_1\rangle,
$$

$$
\hat R|r_2\rangle=5|r_2\rangle.
$$

Aplicando nuevamente el operador:

$$
\hat R^2|r_1\rangle=100|r_1\rangle,
$$

$$
\hat R^2|r_2\rangle=25|r_2\rangle.
$$

Por tanto,

$$
\hat R^2
=
100|r_1\rangle\langle r_1|
+
25|r_2\rangle\langle r_2|.
$$

Sustituimos la expansión del estado:

$$
\begin{aligned}
\langle\hat R^2\rangle
&=
\langle\psi|\hat R^2|\psi\rangle\\
&=
100|c_1|^2+25|c_2|^2.
\end{aligned}
$$

Recordemos los coeficientes:

$$
c_1=\frac{a-2b}{\sqrt5},
$$

$$
c_2=\frac{2a+b}{\sqrt5}.
$$

Entonces,

$$
\boxed{
\langle\hat R^2\rangle
=
20|a-2b|^2+
5|2a+b|^2.
}
$$

### 7. Desarrollamos y comparamos con la parte (a)

Utilizando

$$
|z+w|^2
=
|z|^2+|w|^2+z^*w+w^*z,
$$

tenemos

$$
\begin{aligned}
|a-2b|^2
={}&|a|^2+4|b|^2\\
&-2a^*b-2b^*a,
\end{aligned}
$$

y

$$
\begin{aligned}
|2a+b|^2
={}&4|a|^2+|b|^2\\
&+2a^*b+2b^*a.
\end{aligned}
$$

Sustituyendo:

$$
\begin{aligned}
\langle\hat R^2\rangle
={}&20\left(
|a|^2+4|b|^2-2a^*b-2b^*a
\right)\\
&+5\left(
4|a|^2+|b|^2+2a^*b+2b^*a
\right).
\end{aligned}
$$

Agrupamos términos:

$$
\begin{aligned}
\langle\hat R^2\rangle
={}&(20+20)|a|^2\\
&+(80+5)|b|^2\\
&+(-40+10)a^*b\\
&+(-40+10)b^*a.
\end{aligned}
$$

Finalmente,

$$
\boxed{
\langle\hat R^2\rangle
=
40|a|^2+85|b|^2
-30(a^*b+b^*a).
}
$$

¡Es exactamente el mismo resultado de la parte (a)!

### Conclusión del ejercicio 11

Hemos comprobado que el valor esperado es independiente de la base utilizada para calcularlo:

$$
\boxed{
\begin{aligned}
\langle\hat R^2\rangle
&=
\langle\psi|\hat R^2|\psi\rangle\\
&=
40|a|^2+85|b|^2
-60\operatorname{Re}(a^*b).
\end{aligned}
}
$$

Esto ilustra un principio fundamental de la mecánica cuántica: los valores esperados de los observables son independientes de la representación utilizada. Lo que cambia es la forma matemática en que representamos los estados y los operadores.

---

# Ejercicio 12. Operador no hermítico con espectro real

Se tiene la matriz

$$
\mathbb M=
\begin{pmatrix}
1&1\\
0&1
\end{pmatrix}.
$$

Debemos demostrar:

(a) Que tiene únicamente autovalores reales, pero sus autovectores no forman un conjunto completo.

(b) Que existe un vector $\vec v$ para el cual

$$
\langle v|\hat M|v\rangle
$$

es complejo.

## Parte (a). Autovalores y autovectores

### 1. Calculamos los autovalores

Partimos de la ecuación característica:

$$
\det(\mathbb M-\lambda\mathbb I)=0.
$$

Sustituimos:

$$
\begin{vmatrix}
1-\lambda&1\\
0&1-\lambda
\end{vmatrix}=0.
$$

Calculamos el determinante:

$$
(1-\lambda)^2=0.
$$

Por tanto,

$$
\boxed{\lambda=1.}
$$

Este es el único autovalor de la matriz y tiene multiplicidad algebraica dos.

Es decir, aparece dos veces como raíz del polinomio característico:

$$
p(\lambda)=(1-\lambda)^2.
$$

Claramente, el autovalor es real.

### 2. Calculamos los autovectores

Debemos resolver

$$
(\mathbb M-\mathbb I)\vec v=0.
$$

Tenemos

$$
\mathbb M-\mathbb I
=
\begin{pmatrix}
0&1\\
0&0
\end{pmatrix}.
$$

Escribimos

$$
\begin{pmatrix}
0&1\\
0&0
\end{pmatrix}
\begin{pmatrix}
x\\y
\end{pmatrix}
=
\begin{pmatrix}
0\\0
\end{pmatrix}.
$$

Esto produce

$$
y=0.
$$

La variable $x$ queda libre.

Por tanto, todos los autovectores tienen la forma

$$
\vec v=
\begin{pmatrix}
x\\0
\end{pmatrix},
\qquad x\neq0.
$$

El espacio propio está generado por un solo vector:

$$
\boxed{
|v_1\rangle=
\begin{pmatrix}
1\\0
\end{pmatrix}.
}
$$

### 3. ¿Por qué los autovectores no son completos?

El espacio de estados tiene dimensión dos:

$$
\mathcal H=\mathbb C^2.
$$

Para tener una base completa necesitamos dos vectores linealmente independientes.

Sin embargo, el espacio propio asociado al único valor propio tiene dimensión uno.

Solamente tenemos un autovector linealmente independiente:

$$
\begin{pmatrix}
1\\0
\end{pmatrix}.
$$

No podemos construir una base de $\mathbb C^2$ únicamente con ese vector.

Por tanto,

$$
\boxed{
\mathbb M
\text{ no posee un conjunto completo de autovectores.}
}
$$

Esto significa que la matriz no es diagonalizable.

En particular, no existe una matriz invertible $P$ tal que

$$
P^{-1}\mathbb MP
$$

sea diagonal.

**Resultado de la parte (a):**

$$
\boxed{
\text{La matriz tiene un único autovalor real, }\lambda=1,
\text{ pero no es diagonalizable.}
}
$$

---

## Parte (b). Encontrar un vector cuyo valor esperado sea complejo

### 1. Prerrequisitos: valor esperado

Para un estado normalizado $|v\rangle$, el valor esperado de un operador es

$$
\langle M\rangle
=
\langle v|\hat M|v\rangle.
$$

Si $\hat M$ es un observable, debe ser hermítico:

$$
\hat M^\dagger=\hat M.
$$

En ese caso, todos sus valores esperados son reales.

Sin embargo, la matriz del ejercicio no es hermítica.

En efecto,

$$
\mathbb M=
\begin{pmatrix}
1&1\\
0&1
\end{pmatrix},
$$

mientras que

$$
\mathbb M^\dagger=
\begin{pmatrix}
1&0\\
1&1
\end{pmatrix}.
$$

Claramente,

$$
\mathbb M^\dagger\neq\mathbb M.
$$

Por tanto, no tenemos garantía de que los valores esperados sean reales.

### 2. Elegimos un vector normalizado

Buscamos un vector sencillo que tenga componentes complejas:

$$
\boxed{
|v\rangle=
\frac{1}{\sqrt2}
\begin{pmatrix}
1\\i
\end{pmatrix}.
}
$$

Comprobamos su normalización:

$$
\langle v|v\rangle
=
\frac12
\begin{pmatrix}
1&-i
\end{pmatrix}
\begin{pmatrix}
1\\i
\end{pmatrix}.
$$

Entonces,

$$
\langle v|v\rangle
=
\frac12(1+(-i)i).
$$

Como

$$
(-i)i=1,
$$

obtenemos

$$
\langle v|v\rangle=1.
$$

Es un estado normalizado.

### 3. Calculamos $\mathbb M|v\rangle$

Tenemos

$$
\mathbb M|v\rangle
=
\frac{1}{\sqrt2}
\begin{pmatrix}
1&1\\
0&1
\end{pmatrix}
\begin{pmatrix}
1\\i
\end{pmatrix}.
$$

Multiplicando:

$$
\boxed{
\mathbb M|v\rangle
=
\frac{1}{\sqrt2}
\begin{pmatrix}
1+i\\i
\end{pmatrix}.
}
$$

### 4. Calculamos el valor esperado

El bra asociado es

$$
\langle v|
=
\frac{1}{\sqrt2}
\begin{pmatrix}
1&-i
\end{pmatrix}.
$$

Entonces,

$$
\begin{aligned}
\langle v|\hat M|v\rangle
&=
\frac12
\begin{pmatrix}
1&-i
\end{pmatrix}
\begin{pmatrix}
1+i\\i
\end{pmatrix}\\
&=
\frac12\left[(1+i)+(-i)i\right]\\
&=
\frac12(1+i+1).
\end{aligned}
$$

Finalmente,

$$
\boxed{
\langle v|\hat M|v\rangle
=
1+\frac{i}{2}.
}
$$

Este resultado es complejo.

### Conclusión del ejercicio 12

Hemos demostrado que:

1. La matriz $\mathbb M$ tiene un único valor propio, $\lambda=1$, que es real.
2. Su espacio propio tiene dimensión uno, por lo que no posee una base completa de autovectores.
3. Existe un estado normalizado cuyo valor esperado es complejo:

$$
\boxed{
\langle v|\hat M|v\rangle=1+\frac{i}{2}.
}
$$

### ¿Por qué es importante este ejemplo?

El ejemplo demuestra que tener valores propios reales no es suficiente para representar un observable.

La hermiticidad garantiza, entre otras cosas, que los valores esperados sean reales.

En mecánica cuántica, un resultado de medición debe ser un número real. Por eso, los observables se representan mediante operadores autoadjuntos y no simplemente mediante operadores con espectro real.

Además, este ejemplo muestra que un operador no hermítico puede tener deficiencias adicionales: en este caso, ni siquiera posee una base completa de estados propios.

---

# Ejercicio 13. Función potencia de un operador

El enunciado proporcionado está incompleto. Termina en:

> «Usando la definición de una función de un operador,
>
> $$
> f(\hat A)=\sum_i f(a_i)|a_i\rangle\langle a_i|,
> $$
>
> con
>
> $$
> \hat A|a_i\rangle=a_i|a_i\rangle
> $$
>
> y
>
> $$
> \langle a_i|a_j\rangle=\delta_{ij},
> $$
>
> pruebe que la función potencia $f_n(\hat A)$ ...»

No aparece la propiedad que se solicita demostrar. Sin embargo, una propiedad natural y fundamental que se obtiene directamente de esta definición es

$$
\boxed{f_n(\hat A)=\hat A^n,}
$$

donde

$$
f_n(x)=x^n.
$$

Voy a demostrarla y añadir una consecuencia relacionada.

### 1. Partimos de la definición espectral

Tenemos

$$
\hat A|a_i\rangle=a_i|a_i\rangle
$$

y

$$
\langle a_i|a_j\rangle=\delta_{ij}.
$$

La representación espectral de $\hat A$ es

$$
\boxed{
\hat A=\sum_i a_i|a_i\rangle\langle a_i|.
}
$$

Definimos los proyectores

$$
\hat P_i=|a_i\rangle\langle a_i|.
$$

Entonces,

$$
\hat A=\sum_i a_i\hat P_i.
$$

### 2. Propiedades de los proyectores

Calculamos el producto de dos proyectores:

$$
\begin{aligned}
\hat P_i\hat P_j
&=
|a_i\rangle\langle a_i|
a_j\rangle\langle a_j|\\
&=
|a_i\rangle
\langle a_i|a_j\rangle
\langle a_j|.
\end{aligned}
$$

Como

$$
\langle a_i|a_j\rangle=\delta_{ij},
$$

resulta

$$
\boxed{
\hat P_i\hat P_j=\delta_{ij}\hat P_i.
}
$$

Esta propiedad significa que los proyectores asociados a estados propios ortogonales se anulan cuando se multiplican entre sí.

Además,

$$
\hat P_i^2=\hat P_i.
$$

### 3. Demostramos el caso $n=2$

Partimos de

$$
\hat A=\sum_i a_i\hat P_i.
$$

Entonces,

$$
\hat A^2
=
\left(\sum_i a_i\hat P_i\right)
\left(\sum_j a_j\hat P_j\right).
$$

Desarrollamos:

$$
\hat A^2
=
\sum_i\sum_j a_ia_j\hat P_i\hat P_j.
$$

Utilizando

$$
\hat P_i\hat P_j=\delta_{ij}\hat P_i,
$$

obtenemos

$$
\hat A^2
=
\sum_i\sum_j
a_ia_j\delta_{ij}\hat P_i.
$$

El delta de Kronecker elimina todos los términos para los cuales $i\neq j$.

Por tanto,

$$
\boxed{
\hat A^2=\sum_i a_i^2\hat P_i.
}
$$

Es decir,

$$
\boxed{
\hat A^2
=
\sum_i a_i^2|a_i\rangle\langle a_i|.
}
$$

### 4. Demostramos el caso $n=3$

Ahora,

$$
\hat A^3=\hat A^2\hat A.
$$

Sustituimos las expresiones espectrales:

$$
\hat A^3
=
\left(\sum_i a_i^2\hat P_i\right)
\left(\sum_j a_j\hat P_j\right).
$$

Desarrollamos:

$$
\hat A^3
=
\sum_i\sum_j a_i^2a_j\hat P_i\hat P_j.
$$

Utilizando nuevamente la propiedad de los proyectores:

$$
\hat A^3
=
\sum_i a_i^3\hat P_i.
$$

Por tanto,

$$
\boxed{
\hat A^3
=
\sum_i a_i^3|a_i\rangle\langle a_i|.
}
$$

### 5. Generalización mediante inducción matemática

Supongamos que para cierto $n$ se cumple

$$
\hat A^n=\sum_i a_i^n\hat P_i.
$$

Queremos demostrar que

$$
\hat A^{n+1}=\sum_i a_i^{n+1}\hat P_i.
$$

Partimos de

$$
\hat A^{n+1}=\hat A^n\hat A.
$$

Sustituimos:

$$
\hat A^{n+1}
=
\left(\sum_i a_i^n\hat P_i\right)
\left(\sum_j a_j\hat P_j\right).
$$

Desarrollamos:

$$
\hat A^{n+1}
=
\sum_i\sum_j
a_i^na_j\hat P_i\hat P_j.
$$

Aplicamos

$$
\hat P_i\hat P_j=\delta_{ij}\hat P_i.
$$

Obtenemos

$$
\hat A^{n+1}
=
\sum_i a_i^{n+1}\hat P_i.
$$

Hemos demostrado el paso inductivo.

Por tanto, para todo entero no negativo $n$,

$$
\boxed{
\hat A^n
=
\sum_i a_i^n|a_i\rangle\langle a_i|.
}
$$

### 6. Relacionamos el resultado con la definición de función de un operador

La definición general es

$$
f(\hat A)
=
\sum_i f(a_i)|a_i\rangle\langle a_i|.
$$

Si elegimos

$$
f_n(x)=x^n,
$$

obtenemos

$$
f_n(\hat A)
=
\sum_i a_i^n|a_i\rangle\langle a_i|.
$$

Pero acabamos de demostrar que esta expresión es igual a $\hat A^n$.

Por tanto,

$$
\boxed{
f_n(\hat A)=\hat A^n.
}
$$

### 7. Consecuencia: potencia de una función de un operador

Hay otra propiedad muy relacionada que conviene conocer.

Si

$$
F(\hat A)=
\sum_i F(a_i)|a_i\rangle\langle a_i|,
$$

entonces

$$
[F(\hat A)]^n
=
\sum_i [F(a_i)]^n|a_i\rangle\langle a_i|.
$$

Esto significa que

$$
\boxed{
[F(\hat A)]^n=(F^n)(\hat A),
}
$$

donde

$$
F^n(x)=[F(x)]^n.
$$

**Importante:** esta última identidad no significa que $F^n$ sea la composición de $F$ consigo misma. Significa que se eleva al exponente $n$ el valor de la función.

Por ejemplo,

$$
F(x)=e^x
$$

implica

$$
[F(\hat A)]^2=e^{2\hat A},
$$

y no $e^{e^{\hat A}}$.

---

# III. Síntesis conceptual de toda la lista

Los ejercicios están relacionados entre sí. No son trece demostraciones aisladas: existe una estructura matemática común que conviene reconocer.

| Ejercicio | Concepto fundamental | Resultado principal |
|---|---|---|
| 1 | Derivación de elementos de matriz | Derivada del operador y derivada de sus componentes |
| 2 | Conmutadores y funciones de operadores | Las funciones de operadores compatibles también conmutan |
| 3 | Baker-Campbell-Hausdorff | Producto de exponenciales cuando el conmutador es central |
| 4 | Conmutador posición-momento | $[\hat p,f(\hat q)]=-i\hbar f'(\hat q)$ |
| 5 | Exponencial de un operador | $e^{\hat A}$ en la base propia |
| 6 | Derivación de exponenciales de operadores | Condiciones para sumar generadores |
| 7 | Álgebra de funciones de operadores | Cerradura bajo suma, producto y composición |
| 8 | Adjuntos y hermiticidad | $[F(\hat A)]^\dagger=F^*(\hat A)$ |
| 9 | CCOC y degeneración | Una función no inyectiva puede perder información espectral |
| 10 | Lema de Hadamard | Conjugación expresada mediante conmutadores anidados |
| 11 | Cambio de base | Invariancia del valor esperado |
| 12 | Operadores no hermíticos | Espectro real no implica hermiticidad |
| 13 | Teorema espectral | Potencias de operadores mediante proyectores |

## 1. Las cuatro identidades que debes dominar

En mi opinión, estas son las herramientas matemáticas más importantes de la lista:

### Primera: regla del producto para conmutadores

$$
\boxed{
[\hat A,\hat B\hat C]
=
[\hat A,\hat B]\hat C+
\hat B[\hat A,\hat C].
}
$$

Es la base de los ejercicios 2, 4 y 9.

### Segunda: función de un operador mediante su descomposición espectral

$$
\boxed{
F(\hat A)
=
\sum_iF(a_i)|a_i\rangle\langle a_i|.
}
$$

Es fundamental para los ejercicios 5, 8, 9, 11 y 13.

### Tercera: transformación por conjugación

$$
\boxed{
e^{x\hat A}\hat B e^{-x\hat A}
=
\sum_{n=0}^{\infty}
\frac{x^n}{n!}
\operatorname{ad}_{\hat A}^{\,n}(\hat B).
}
$$

Es el fundamento de los ejercicios 3 y 10, y también permite resolver problemas de transformaciones de operadores.

### Cuarta: hermiticidad

$$
\boxed{
\hat A^\dagger=\hat A
\quad\Longrightarrow\quad
\langle\psi|\hat A|\psi\rangle\in\mathbb R.
}
$$

Esencial en los ejercicios 8 y 12.

## 2. Una observación importante sobre las bases continuas

Aunque la lista pertenece al tema de representación en bases continuas, los ejercicios 1–13 trabajan en gran medida con espectros discretos y matrices finitas.

Las herramientas que hemos utilizado también pueden extenderse a bases continuas. Por ejemplo, si un observable tiene espectro continuo, una función suya puede escribirse mediante una integral espectral:

$$
F(\hat A)
=
\int_{\sigma(\hat A)}
F(a)\,d\hat P(a),
$$

donde $d\hat P(a)$ es la medida espectral asociada al operador.

En el caso particular de un espectro absolutamente continuo, esta expresión suele adoptar la forma

$$
F(\hat A)
=
\int da\,F(a)|a\rangle\langle a|,
$$

entendiendo que los kets $|a\rangle$ son estados generalizados normalizados mediante deltas de Dirac:

$$
\langle a|a'\rangle=\delta(a-a').
$$

La estructura conceptual es la misma que hemos empleado en los ejercicios 5, 8 y 13: se aplica la función ordinaria a los valores del espectro y se reconstruye el operador mediante su descomposición espectral.
