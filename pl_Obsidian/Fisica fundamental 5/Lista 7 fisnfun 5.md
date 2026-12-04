
## Representación en coordenadas y momento

La lista estudia cómo describir un mismo sistema cuántico desde dos perspectivas: la representación de posición y la representación de momento. El hilo conductor es que ambas representaciones describen el mismo estado físico, pero utilizan bases diferentes. Los operadores, las funciones de onda y las ecuaciones que aparecen dependen de la representación elegida.

Antes de resolver los ejercicios, conviene entender qué ideas se están conectando y por qué aparecen en este orden.

# 1. Fundamentos necesarios para toda la lista

## 1.1. Estados cuánticos y representaciones

En mecánica cuántica, el estado de una partícula se representa mediante un vector $|\alpha\rangle$ de un espacio de Hilbert.

Ese vector contiene toda la información física del sistema. Sin embargo, para realizar cálculos necesitamos expresarlo en alguna base.

Las dos bases que estudiaremos son:

**Base de posición.** Está formada por los estados propios generalizados del operador de posición:

$$
\hat x|x\rangle=x|x\rangle.
$$

La función de onda en coordenadas es la proyección del estado sobre la base de posición:

$$
\boxed{\Psi_\alpha(x)=\langle x|\alpha\rangle.}
$$

**Base de momento.** Está formada por los estados propios generalizados del operador momento:

$$
\hat p|p\rangle=p|p\rangle.
$$

La función de onda en momento es:

$$
\boxed{\Phi_\alpha(p)=\langle p|\alpha\rangle.}
$$

Las dos funciones representan el mismo estado $|\alpha\rangle$, pero expresado en bases distintas.

En particular, para una partícula en una dimensión, utilizaremos:

$$
\langle x|p\rangle
=
\frac{1}{\sqrt{2\pi\hbar}}e^{ipx/\hbar}.
$$

Por tanto, las dos representaciones se relacionan mediante transformadas de Fourier:

$$
\boxed{
\Psi_\alpha(x)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\Phi_\alpha(p)e^{ipx/\hbar}\,dp
}
$$

y

$$
\boxed{
\Phi_\alpha(p)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\Psi_\alpha(x)e^{-ipx/\hbar}\,dx.
}
$$

Esto será fundamental en los ejercicios 7, 10, 11 y 12.

## 1.2. Operadores y observables

En mecánica cuántica, los observables físicos se representan mediante operadores hermíticos.

En esta lista nos interesan especialmente:

- Posición: $\hat x$.
- Momento: $\hat p$.
- Energía: el operador hamiltoniano $\hat H$.

Un operador actúa sobre un estado y produce otro estado. Por ejemplo:

$$
\hat p|\alpha\rangle.
$$

Cuando un operador actúa sobre una función de onda, su expresión depende de la representación.

En la representación de posición:

$$
\boxed{\hat x=x,\qquad
\hat p=-i\hbar\frac{\partial}{\partial x}.}
$$

En la representación de momento:

$$
\boxed{\hat p=p,\qquad
\hat x=i\hbar\frac{\partial}{\partial p}.}
$$

Estas expresiones no significan que los operadores sean físicamente diferentes. Son dos formas de representar los mismos operadores abstractos.

Por ejemplo, en coordenadas:

$$
\langle x|\hat p|\alpha\rangle
=
-i\hbar\frac{\partial}{\partial x}
\langle x|\alpha\rangle.
$$

En momento:

$$
\langle p|\hat x|\alpha\rangle
=
i\hbar\frac{\partial}{\partial p}
\langle p|\alpha\rangle.
$$

Uno de los objetivos de la lista es justificar estas representaciones, en lugar de simplemente asumirlas.

## 1.3. Conmutadores

El conmutador de dos operadores se define como:

$$
\boxed{
[\hat A,\hat B]=\hat A\hat B-\hat B\hat A.
}
$$

Su importancia está en que indica si el orden de aplicación de dos operadores altera el resultado.

Si:

$$
[\hat A,\hat B]=0,
$$

entonces los operadores conmutan y, bajo las condiciones apropiadas, pueden tener estados propios comunes.

Si:

$$
[\hat A,\hat B]\neq 0,
$$

el orden de aplicación importa.

La relación fundamental para posición y momento será:

$$
\boxed{[\hat x,\hat p]=i\hbar\hat 1.}
$$

Esta relación está relacionada con el principio de incertidumbre de Heisenberg:

$$
\Delta x\,\Delta p\geq \frac{\hbar}{2}.
$$

No obstante, en esta lista el objetivo inicial es obtener la relación de conmutación a partir de las propiedades de las traslaciones.

## 1.4. Operadores de traslación

Una traslación consiste en desplazar una posición por una cantidad determinada.

Por ejemplo:

$$
x\longrightarrow x+d x.
$$

En mecánica cuántica podemos representar esa transformación mediante un operador $\hat T(dx)$, definido por:

$$
\boxed{\hat T(dx)|x\rangle=|x+dx\rangle.}
$$

Es decir, el operador transforma un estado localizado en $x$ en otro localizado en $x+dx$.

Para una traslación infinitesimal, escribimos:

$$
\hat T(dx)
=
\hat 1+\text{términos de primer orden en }dx+\cdots
$$

El momento es precisamente el generador infinitesimal de las traslaciones espaciales. Llegaremos a demostrar que:

$$
\boxed{
\hat T(dx)
\simeq
\hat 1-\frac{i}{\hbar}\hat p\,dx.
}
$$

En tres dimensiones:

$$
\boxed{
\hat T(d\vec r)
\simeq
\hat 1-\frac{i}{\hbar}
\hat{\vec p}\cdot d\vec r.
}
$$

Esta es la conexión que permite pasar de los primeros ejercicios a los siguientes.

---

# 2. Resolución paso a paso

## Ejercicio 1. Conmutador entre posición y traslación infinitesimal

**Enunciado.**

A partir de:

$$
\hat T(d\vec r)|\vec r\rangle
=
|\vec r+d\vec r\rangle,
$$

muestre que, a primer orden en $d\vec r$,

$$
[\hat{\vec r},\hat T(d\vec r)]
\sim
\hat 1\,d\vec r.
$$

### Concepto y razón de ser

El ejercicio busca relacionar dos operaciones:

1. Medir la posición de una partícula.
2. Trasladar el estado de esa partícula.

La pregunta matemática es: ¿qué ocurre si primero trasladamos y después consideramos la posición, en comparación con hacerlo en el orden contrario?

Para responderla utilizamos directamente la definición de conmutador.

Recordemos:

$$
[\hat{\vec r},\hat T]
=
\hat{\vec r}\hat T-\hat T\hat{\vec r}.
$$

El punto importante es que conocemos cómo actúa el operador de posición sobre sus estados propios:

$$
\hat{\vec r}|\vec r\rangle
=
\vec r|\vec r\rangle.
$$

### Resolución

Aplicamos el conmutador sobre un estado de posición $|\vec r\rangle$:

$$
[\hat{\vec r},\hat T(d\vec r)]
|\vec r\rangle
=
\left(
\hat{\vec r}\hat T(d\vec r)
-
\hat T(d\vec r)\hat{\vec r}
\right)|\vec r\rangle.
$$

Distribuimos los operadores:

$$
=
\hat{\vec r}\hat T(d\vec r)|\vec r\rangle
-
\hat T(d\vec r)\hat{\vec r}|\vec r\rangle.
$$

Ahora utilizamos la definición de traslación:

$$
\hat T(d\vec r)|\vec r\rangle
=
|\vec r+d\vec r\rangle.
$$

El primer término se convierte en:

$$
\hat{\vec r}|\vec r+d\vec r\rangle.
$$

Como $|\vec r+d\vec r\rangle$ es un estado propio de posición:

$$
\hat{\vec r}|\vec r+d\vec r\rangle
=
(\vec r+d\vec r)|\vec r+d\vec r\rangle.
$$

Para el segundo término:

$$
\hat T(d\vec r)\hat{\vec r}|\vec r\rangle
=
\hat T(d\vec r)\vec r|\vec r\rangle.
$$

Como $\vec r$ es un valor propio, podemos sacarlo del operador:

$$
=
\vec r\hat T(d\vec r)|\vec r\rangle
=
\vec r|\vec r+d\vec r\rangle.
$$

Restamos ambos resultados:

$$
[\hat{\vec r},\hat T(d\vec r)]
|\vec r\rangle
=
(\vec r+d\vec r)|\vec r+d\vec r\rangle
-
\vec r|\vec r+d\vec r\rangle.
$$

Agrupando:

$$
=
d\vec r|\vec r+d\vec r\rangle.
$$

Pero:

$$
|\vec r+d\vec r\rangle
=
\hat T(d\vec r)|\vec r\rangle.
$$

Por tanto:

$$
[\hat{\vec r},\hat T(d\vec r)]
|\vec r\rangle
=
d\vec r\hat T(d\vec r)|\vec r\rangle.
$$

Como la igualdad es válida para los estados de la base de posición, podemos escribir:

$$
\boxed{
[\hat{\vec r},\hat T(d\vec r)]
=
d\vec r\,\hat T(d\vec r).
}
$$

Ahora utilizamos que la traslación es infinitesimal:

$$
\hat T(d\vec r)
=
\hat 1+O(d\vec r).
$$

De modo que:

$$
d\vec r\,\hat T(d\vec r)
=
d\vec r\,\hat 1+O(|d\vec r|^2).
$$

Finalmente, a primer orden:

$$
\boxed{
[\hat{\vec r},\hat T(d\vec r)]
\sim
\hat 1\,d\vec r.
}
$$

**Interpretación:** el operador de posición y el de traslación no conmutan. La diferencia entre aplicarlos en uno u otro orden está relacionada precisamente con el desplazamiento realizado.

---

## Ejercicio 2. Obtener el conmutador posición-momento

**Enunciado.**

Utilizando el resultado anterior, demostrar:

$$
\boxed{
[\hat x_i,\hat p_j]
=
i\hbar\delta_{ij}\hat 1.
}
$$

### Concepto y razón de ser

Este ejercicio establece una de las relaciones fundamentales de la mecánica cuántica.

El resultado anterior relaciona posición con traslaciones. Ahora necesitamos expresar el operador de traslación en términos de un operador que genere esos desplazamientos.

Ese operador es el momento.

Para una traslación infinitesimal:

$$
\hat T(d\vec r)
=
\hat 1-\frac{i}{\hbar}
\hat{\vec p}\cdot d\vec r
+O(|d\vec r|^2).
$$

Esta expresión también nos indica que el momento no es simplemente otro observable: es el generador de las traslaciones espaciales.

### Resolución

Partimos del resultado del ejercicio 1:

$$
[\hat{\vec r},\hat T(d\vec r)]
\sim
\hat 1\,d\vec r.
$$

Escribimos explícitamente la expansión del operador de traslación:

$$
\hat T(d\vec r)
\simeq
\hat 1-\frac{i}{\hbar}
\sum_{j=1}^{3}\hat p_j\,dx_j.
$$

Tomamos la componente $i$ del conmutador:

$$
[\hat x_i,\hat T(d\vec r)]
=
\left[
\hat x_i,
\hat 1-\frac{i}{\hbar}
\sum_{j=1}^{3}\hat p_jdx_j
\right].
$$

Por linealidad:

$$
=
[\hat x_i,\hat 1]
-\frac{i}{\hbar}
\sum_{j=1}^{3}
[\hat x_i,\hat p_j]dx_j.
$$

Como el operador identidad conmuta con cualquier operador:

$$
[\hat x_i,\hat 1]=0.
$$

Entonces:

$$
[\hat x_i,\hat T(d\vec r)]
=
-\frac{i}{\hbar}
\sum_{j=1}^{3}
[\hat x_i,\hat p_j]dx_j.
$$

Por el ejercicio anterior:

$$
[\hat x_i,\hat T(d\vec r)]
=
dx_i\hat 1.
$$

Igualamos:

$$
-\frac{i}{\hbar}
\sum_{j=1}^{3}
[\hat x_i,\hat p_j]dx_j
=
dx_i\hat 1.
$$

Multiplicando ambos lados por $i\hbar$:

$$
\sum_{j=1}^{3}
[\hat x_i,\hat p_j]dx_j
=
i\hbar dx_i\hat 1.
$$

Pero podemos escribir:

$$
dx_i=\sum_{j=1}^{3}\delta_{ij}dx_j.
$$

Por tanto:

$$
\sum_{j=1}^{3}
[\hat x_i,\hat p_j]dx_j
=
\sum_{j=1}^{3}
i\hbar\delta_{ij}\hat 1\,dx_j.
$$

Como los desplazamientos $dx_j$ son independientes, podemos igualar sus coeficientes:

$$
\boxed{
[\hat x_i,\hat p_j]
=
i\hbar\delta_{ij}\hat 1.
}
$$

### ¿Qué significa la delta de Kronecker?

La delta de Kronecker se define como:

$$
\delta_{ij}
=
\begin{cases}
1,&i=j,\\
0,&i\neq j.
\end{cases}
$$

Por consiguiente, las relaciones obtenidas son:

$$
[\hat x,\hat p_x]=i\hbar\hat 1,
$$

$$
[\hat y,\hat p_y]=i\hbar\hat 1,
$$

$$
[\hat z,\hat p_z]=i\hbar\hat 1,
$$

mientras que:

$$
[\hat x,\hat p_y]
=
[\hat x,\hat p_z]
=
[\hat y,\hat p_x]
=\cdots=0.
$$

**Interpretación física:** la posición y el momento correspondientes a una misma dirección no conmutan. Esta propiedad es la base de las relaciones de incertidumbre entre posición y momento.

---

## Ejercicio 3. Conmutación de las componentes del momento

**Enunciado.**

Muestre que, si:

$$
\hat T(d\vec r_2)\hat T(d\vec r_1)
=
\hat T(d\vec r_1)\hat T(d\vec r_2),
$$

entonces:

$$
\boxed{
[\hat p_i,\hat p_j]=0.
}
$$

### Concepto y razón de ser

El ejercicio estudia si el resultado de realizar dos traslaciones infinitesimales depende del orden en que se efectúen.

En el espacio ordinario, trasladar primero en una dirección y después en otra produce el mismo desplazamiento total que hacerlo en el orden inverso.

Por ejemplo, desplazarse primero en $x$ y luego en $y$ es equivalente a desplazarse primero en $y$ y luego en $x$.

La mecánica cuántica debe reproducir esta propiedad mediante los operadores de traslación.

### Resolución

Utilizamos la expansión infinitesimal:

$$
\hat T(d\vec r_1)
=
\hat 1-\frac{i}{\hbar}
\hat{\vec p}\cdot d\vec r_1,
$$

$$
\hat T(d\vec r_2)
=
\hat 1-\frac{i}{\hbar}
\hat{\vec p}\cdot d\vec r_2.
$$

Para simplificar, definimos:

$$
A=\hat{\vec p}\cdot d\vec r_1,
\qquad
B=\hat{\vec p}\cdot d\vec r_2.
$$

Entonces:

$$
\hat T(d\vec r_2)\hat T(d\vec r_1)
=
\left(\hat 1-\frac{i}{\hbar}B\right)
\left(\hat 1-\frac{i}{\hbar}A\right).
$$

Multiplicamos:

$$
=
\hat 1-\frac{i}{\hbar}A
-\frac{i}{\hbar}B
-\frac{1}{\hbar^2}BA.
$$

Análogamente:

$$
\hat T(d\vec r_1)\hat T(d\vec r_2)
=
\hat 1-\frac{i}{\hbar}A
-\frac{i}{\hbar}B
-\frac{1}{\hbar^2}AB.
$$

De acuerdo con el enunciado, ambos productos son iguales:

$$
-\frac{1}{\hbar^2}BA
=
-\frac{1}{\hbar^2}AB.
$$

Simplificamos:

$$
AB=BA.
$$

Por definición de conmutador:

$$
[A,B]=0.
$$

Regresamos a las expresiones originales:

$$
[\hat{\vec p}\cdot d\vec r_2,
\hat{\vec p}\cdot d\vec r_1]=0.
$$

Desarrollamos los productos escalares:

$$
\left[
\sum_{i=1}^{3}\hat p_i\,dx_{2i},
\sum_{j=1}^{3}\hat p_j\,dx_{1j}
\right]
=0.
$$

Como los desplazamientos son cantidades ordinarias, podemos sacarlos del conmutador:

$$
\sum_{i,j}
[\hat p_i,\hat p_j]
dx_{2i}dx_{1j}
=0.
$$

Esta igualdad debe cumplirse para desplazamientos arbitrarios e independientes. Por tanto, cada conmutador debe anularse:

$$
\boxed{
[\hat p_i,\hat p_j]=0,
\qquad i,j=1,2,3.
}
$$

**Interpretación:** las componentes cartesianas del momento conmutan entre sí. Podemos medir simultáneamente las componentes $p_x,p_y,p_z$ con precisión arbitraria, a diferencia de lo que ocurre con posición y momento en una misma dirección.

---

## Ejercicio 4. Construcción del operador de traslación finita

**Enunciado.**

Demostrar que:

$$
\boxed{
\hat T(\vec r_0)
=
\lim_{N\to\infty}
\left(
\hat 1-
\frac{i}{\hbar}
\hat{\vec p}\cdot\frac{\vec r_0}{N}
\right)^N
=
e^{-(i/\hbar)\hat{\vec p}\cdot\vec r_0}.
}
$$

Y que:

$$
\boxed{
\hat T(\vec r_0)
=
e^{-(i/\hbar)\hat p_1x_{01}}
e^{-(i/\hbar)\hat p_2x_{02}}
e^{-(i/\hbar)\hat p_3x_{03}}.
}
$$

### Concepto y razón de ser

Hasta ahora trabajamos con desplazamientos infinitesimales. Sin embargo, en la mayoría de los problemas físicos necesitamos describir desplazamientos finitos.

La idea consiste en construir un desplazamiento finito como la sucesión de muchos desplazamientos infinitesimales.

Si queremos desplazar una partícula una distancia $\vec r_0$, podemos dividir ese desplazamiento en $N$ partes:

$$
d\vec r=\frac{\vec r_0}{N}.
$$

Cada parte corresponde a una traslación infinitesimal. El operador de traslación total será el producto de los $N$ operadores correspondientes.

### Resolución

**Paso 1. Escribir el operador infinitesimal.**

Sabemos que:

$$
\hat T(d\vec r)
\simeq
\hat 1-\frac{i}{\hbar}
\hat{\vec p}\cdot d\vec r.
$$

Sustituimos:

$$
d\vec r=\frac{\vec r_0}{N}.
$$

Así:

$$
\hat T\left(\frac{\vec r_0}{N}\right)
\simeq
\hat 1-\frac{i}{\hbar}
\hat{\vec p}\cdot\frac{\vec r_0}{N}.
$$

**Paso 2. Construir la traslación finita.**

Como efectuamos $N$ traslaciones iguales:

$$
\hat T(\vec r_0)
=
\lim_{N\to\infty}
\left[
\hat T\left(\frac{\vec r_0}{N}\right)
\right]^N.
$$

Sustituimos la expresión anterior:

$$
\hat T(\vec r_0)
=
\lim_{N\to\infty}
\left(
\hat 1-
\frac{i}{\hbar}
\hat{\vec p}\cdot\frac{\vec r_0}{N}
\right)^N.
$$

**Paso 3. Aplicar el límite exponencial.**

Recordemos la identidad:

$$
\lim_{N\to\infty}
\left(1+\frac{A}{N}\right)^N=e^A.
$$

En nuestro caso:

$$
A=-\frac{i}{\hbar}\hat{\vec p}\cdot\vec r_0.
$$

Por tanto:

$$
\boxed{
\hat T(\vec r_0)
=
e^{-(i/\hbar)\hat{\vec p}\cdot\vec r_0}.
}
$$

Esta expresión es el operador de traslación finita.

### Separación en componentes cartesianas

Escribimos el producto escalar:

$$
\hat{\vec p}\cdot\vec r_0
=
\hat p_1x_{01}
+
\hat p_2x_{02}
+
\hat p_3x_{03}.
$$

Entonces:

$$
\hat T(\vec r_0)
=
e^{-\frac{i}{\hbar}
(\hat p_1x_{01}+\hat p_2x_{02}+\hat p_3x_{03})}.
$$

Por el ejercicio 3:

$$
[\hat p_i,\hat p_j]=0.
$$

Por tanto, los tres términos del exponente conmutan entre sí. Podemos aplicar:

$$
e^{A+B+C}=e^Ae^Be^C,
$$

cuando los operadores $A,B,C$ conmutan.

Así obtenemos:

$$
\boxed{
\begin{aligned}
\hat T(\vec r_0)
&=
e^{-(i/\hbar)\hat p_1x_{01}}
e^{-(i/\hbar)\hat p_2x_{02}}
e^{-(i/\hbar)\hat p_3x_{03}}\\
&=
\hat T(x_{01})\hat T(x_{02})\hat T(x_{03}).
\end{aligned}
}
$$

### ¿Por qué es importante este resultado?

Porque permite describir cualquier traslación espacial mediante el operador momento.

Además, conecta directamente la simetría de traslación con la conservación del momento: cuando el hamiltoniano es invariante bajo traslaciones espaciales, el momento correspondiente es una cantidad conservada.

Esto será relevante al estudiar el cristal en el ejercicio 10.

---

## Ejercicio 5. Transformación del operador posición bajo una traslación

**Enunciado.**

A partir de:

$$
[\hat x_i,\hat f(\hat{\vec p})]
=
i\hbar\frac{\partial}{\partial p_i}
\hat f(\hat{\vec p}),
$$

demostrar que:

$$
\boxed{
\hat T^\dagger(\vec r_0)
\hat{\vec r}
\hat T(\vec r_0)
=
\hat{\vec r}+\vec r_0\hat 1
}
$$

y, en consecuencia:

$$
\hat T(\vec r_0)|\vec r\rangle
=
|\vec r+\vec r_0\rangle.
$$

### Concepto y razón de ser

En este ejercicio se quiere verificar que el operador exponencial construido anteriormente realmente produce una traslación de los estados de posición.

Recordemos:

$$
\hat T(\vec r_0)
=
e^{-(i/\hbar)\hat{\vec p}\cdot\vec r_0}.
$$

Como el momento es el generador de las traslaciones, esperamos que al transformar el operador posición mediante $\hat T$, este adquiera un desplazamiento de $\vec r_0$.

La expresión:

$$
\hat T^\dagger\hat{\vec r}\hat T
$$

se denomina transformación por conjugación. Es una forma de estudiar cómo cambia un operador cuando cambiamos el sistema mediante una transformación unitaria.

### Resolución

**Paso 1. Escribir el operador de traslación y su adjunto.**

Tenemos:

$$
\hat T(\vec r_0)
=
e^{-(i/\hbar)\hat{\vec p}\cdot\vec r_0}.
$$

Como el momento es hermítico:

$$
\hat T^\dagger(\vec r_0)
=
e^{+(i/\hbar)\hat{\vec p}\cdot\vec r_0}.
$$

Entonces:

$$
\hat T^\dagger\hat x_i\hat T
=
e^{+(i/\hbar)\hat{\vec p}\cdot\vec r_0}
\hat x_i
e^{-(i/\hbar)\hat{\vec p}\cdot\vec r_0}.
$$

**Paso 2. Utilizar el conmutador proporcionado.**

El enunciado nos permite utilizar:

$$
[\hat x_i,\hat f(\hat{\vec p})]
=
i\hbar\frac{\partial \hat f}{\partial p_i}.
$$

Tomamos:

$$
\hat f(\hat{\vec p})
=
e^{-(i/\hbar)\hat{\vec p}\cdot\vec r_0}.
$$

Calculamos su derivada respecto a $p_i$:

$$
\frac{\partial\hat f}{\partial p_i}
=
-\frac{i}{\hbar}x_{0i}
e^{-(i/\hbar)\hat{\vec p}\cdot\vec r_0}.
$$

Por tanto:

$$
[\hat x_i,\hat T]
=
i\hbar
\left(
-\frac{i}{\hbar}x_{0i}\hat T
\right).
$$

Simplificando:

$$
[\hat x_i,\hat T]
=
x_{0i}\hat T.
$$

Por definición de conmutador:

$$
\hat x_i\hat T-\hat T\hat x_i
=
x_{0i}\hat T.
$$

Despejamos:

$$
\hat x_i\hat T
=
\hat T\hat x_i+x_{0i}\hat T.
$$

**Paso 3. Multiplicar por el adjunto.**

Multiplicamos por la izquierda por $\hat T^\dagger$:

$$
\hat T^\dagger\hat x_i\hat T
=
\hat T^\dagger\hat T\hat x_i
+
x_{0i}\hat T^\dagger\hat T.
$$

Como el operador de traslación es unitario:

$$
\hat T^\dagger\hat T=\hat 1.
$$

Obtenemos:

$$
\boxed{
\hat T^\dagger\hat x_i\hat T
=
\hat x_i+x_{0i}\hat 1.
}
$$

Esto se cumple para las tres componentes. Por consiguiente:

$$
\boxed{
\hat T^\dagger(\vec r_0)
\hat{\vec r}
\hat T(\vec r_0)
=
\hat{\vec r}+\vec r_0\hat 1.
}
$$

### Demostrar la transformación del estado de posición

Ahora queremos demostrar:

$$
\hat T(\vec r_0)|\vec r\rangle
=
|\vec r+\vec r_0\rangle.
$$

Partimos de:

$$
\hat T^\dagger\hat{\vec r}\hat T
=
\hat{\vec r}+\vec r_0\hat 1.
$$

Aplicamos ambos lados sobre $|\vec r\rangle$:

$$
\hat T^\dagger\hat{\vec r}\hat T|\vec r\rangle
=
(\hat{\vec r}+\vec r_0\hat 1)|\vec r\rangle.
$$

Como:

$$
\hat{\vec r}|\vec r\rangle
=
\vec r|\vec r\rangle,
$$

resulta:

$$
\hat T^\dagger\hat{\vec r}\hat T|\vec r\rangle
=
(\vec r+\vec r_0)|\vec r\rangle.
$$

Multiplicamos por $\hat T$ a la izquierda:

$$
\hat{\vec r}\hat T|\vec r\rangle
=
(\vec r+\vec r_0)\hat T|\vec r\rangle.
$$

Esta igualdad nos dice que $\hat T|\vec r\rangle$ es un estado propio de posición cuyo valor propio es $\vec r+\vec r_0$.

Por definición de los estados de posición:

$$
\boxed{
\hat T(\vec r_0)|\vec r\rangle
=
|\vec r+\vec r_0\rangle.
}
$$

**Interpretación:** acabamos de comprobar que la expresión exponencial del ejercicio 4 reproduce la definición original del operador de traslación. Esto cierra la construcción matemática iniciada en el ejercicio 1.

---

## Ejercicio 6. Representación en coordenadas del operador momento y de sus potencias

**Enunciado.**

Usando el operador de traslaciones finitas, obtener la representación en coordenadas de $\hat p^n$ y demostrar que:

$$
\boxed{
\langle x|\hat p|\alpha\rangle
=
-i\hbar\partial_x\Psi_\alpha(x).
}
$$

### Concepto y razón de ser

Este ejercicio conecta el operador momento abstracto con una operación diferencial sobre la función de onda.

Es habitual aprender directamente que:

$$
\hat p=-i\hbar\frac{\partial}{\partial x}.
$$

Sin embargo, aquí se pretende obtener esa representación a partir de las propiedades de las traslaciones.

La idea es comparar dos maneras de expresar una misma transformación:

- La acción del operador de traslación sobre un estado cuántico.
- El desplazamiento de la función de onda que representa ese estado.

### Resolución

**Paso 1. Escribir el operador de traslación en una dimensión.**

Tenemos:

$$
\hat T(a)=e^{-(i/\hbar)\hat p a}.
$$

Su expansión en serie de Taylor es:

$$
\hat T(a)
=
\sum_{n=0}^{\infty}
\frac{1}{n!}
\left(-\frac{ia}{\hbar}\hat p\right)^n.
$$

Por tanto:

$$
\boxed{
\hat T(a)
=
\sum_{n=0}^{\infty}
\frac{a^n}{n!}
\left(-\frac{i}{\hbar}\right)^n
\hat p^n.
}
$$

**Paso 2. Aplicar el operador sobre un estado arbitrario.**

Consideremos un estado $|\alpha\rangle$, cuya función de onda en coordenadas es:

$$
\Psi_\alpha(x)=\langle x|\alpha\rangle.
$$

Aplicamos el operador de traslación:

$$
\langle x|\hat T(a)|\alpha\rangle.
$$

Como el operador desplaza los estados de posición:

$$
\hat T(a)|x'\rangle=|x'+a\rangle,
$$

la función de onda transformada en coordenadas es:

$$
\boxed{
\langle x|\hat T(a)|\alpha\rangle
=
\Psi_\alpha(x-a).
}
$$

La razón del signo negativo es importante: el estado se traslada hacia la derecha, pero la función de onda resultante en un punto $x$ toma el valor que la función original tenía en $x-a$.

**Paso 3. Desarrollar la función de onda desplazada.**

Utilizamos la expansión de Taylor:

$$
\Psi_\alpha(x-a)
=
\sum_{n=0}^{\infty}
\frac{(-a)^n}{n!}
\frac{\partial^n}{\partial x^n}
\Psi_\alpha(x).
$$

Es decir:

$$
\boxed{
\Psi_\alpha(x-a)
=
\sum_{n=0}^{\infty}
\frac{a^n}{n!}
(-1)^n
\partial_x^n\Psi_\alpha(x).
}
$$

**Paso 4. Igualar ambas expresiones.**

Por un lado:

$$
\langle x|\hat T(a)|\alpha\rangle
=
\sum_{n=0}^{\infty}
\frac{a^n}{n!}
\left(-\frac{i}{\hbar}\right)^n
\langle x|\hat p^n|\alpha\rangle.
$$

Por otro lado:

$$
\langle x|\hat T(a)|\alpha\rangle
=
\sum_{n=0}^{\infty}
\frac{a^n}{n!}
(-1)^n
\partial_x^n\Psi_\alpha(x).
$$

Como ambas series representan la misma función para valores arbitrarios de $a$, igualamos sus coeficientes:

$$
\left(-\frac{i}{\hbar}\right)^n
\langle x|\hat p^n|\alpha\rangle
=
(-1)^n\partial_x^n\Psi_\alpha(x).
$$

Despejamos:

$$
\langle x|\hat p^n|\alpha\rangle
=
\frac{(-1)^n}
{(-i/\hbar)^n}
\partial_x^n\Psi_\alpha(x).
$$

Simplificando:

$$
\boxed{
\langle x|\hat p^n|\alpha\rangle
=
(-i\hbar)^n
\frac{\partial^n}{\partial x^n}
\Psi_\alpha(x).
}
$$

Este es el resultado general.

### Caso particular: $n=1$

Sustituimos:

$$
\langle x|\hat p|\alpha\rangle
=
(-i\hbar)
\frac{\partial}{\partial x}\Psi_\alpha(x).
$$

Por tanto:

$$
\boxed{
\langle x|\hat p|\alpha\rangle
=
-i\hbar\partial_x\Psi_\alpha(x).
}
$$

En consecuencia, la representación del momento en coordenadas es:

$$
\boxed{
\hat p=-i\hbar\frac{\partial}{\partial x}.
}
$$

Para una potencia arbitraria:

$$
\boxed{
\hat p^n=
\left(-i\hbar\frac{\partial}{\partial x}\right)^n.
}
$$

Por ejemplo:

$$
\hat p^2=-\hbar^2\frac{\partial^2}{\partial x^2}.
$$

**Interpretación:** la derivada espacial mide cómo cambia la función de onda con la posición. El momento, como generador de las traslaciones, queda representado mediante esa derivada.

---

## Ejercicio 7. Estados propios de posición y momento como distribuciones delta

**Enunciado.**

Se consideran:

$$
\phi(x)=\delta(x-x')
$$

y

$$
\psi(p)=\delta(p-p').
$$

Se pide obtener la representación de momento de $\phi(x)$ y la representación de coordenadas de $\psi(p)$. También se deben interpretar qué estados representan y discutir si pueden ser estados reales.

### Concepto y razón de ser

Este ejercicio introduce una idea importante: los estados propios de posición y de momento no son funciones de onda normalizables ordinarias.

Para entenderlo debemos recordar que:

$$
\int_{-\infty}^{\infty}
|\Psi(x)|^2dx=1
$$

es la condición de normalización de una función de onda física.

Sin embargo, las distribuciones delta no cumplen esta condición en el sentido ordinario.

La distribución delta de Dirac se caracteriza por:

$$
\int_{-\infty}^{\infty}
f(x)\delta(x-x')dx=f(x').
$$

Es decir, selecciona el valor de la función en un punto específico.

### Parte 1. Representación de momento de $\phi(x)$

Tenemos:

$$
\phi(x)=\delta(x-x').
$$

La representación de momento se obtiene aplicando la transformada de Fourier:

$$
\Phi(p)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\phi(x)e^{-ipx/\hbar}\,dx.
$$

Sustituimos:

$$
\Phi(p)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\delta(x-x')e^{-ipx/\hbar}\,dx.
$$

Usamos la propiedad de selección de la delta:

$$
\int f(x)\delta(x-x')dx=f(x').
$$

Por tanto:

$$
\boxed{
\Phi(p)
=
\frac{1}{\sqrt{2\pi\hbar}}
e^{-ipx'/\hbar}.
}
$$

Esta es la representación de momento de $\phi(x)$.

### Parte 2. Representación de coordenadas de $\psi(p)$

Ahora partimos de:

$$
\psi(p)=\delta(p-p').
$$

La representación de coordenadas se obtiene mediante la transformada inversa:

$$
\Psi(x)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\psi(p)e^{ipx/\hbar}\,dp.
$$

Sustituimos:

$$
\Psi(x)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\delta(p-p')e^{ipx/\hbar}\,dp.
$$

Aplicamos nuevamente la propiedad de selección:

$$
\boxed{
\Psi(x)
=
\frac{1}{\sqrt{2\pi\hbar}}
e^{ip'x/\hbar}.
}
$$

### Parte 3. Interpretación física

Recordemos los estados propios generalizados:

$$
\langle x|x'\rangle=\delta(x-x'),
$$

$$
\langle p|p'\rangle=\delta(p-p').
$$

Por tanto:

$$
\phi(x)=\delta(x-x')
$$

representa un estado de posición perfectamente definida, correspondiente al estado $|x'\rangle$.

Análogamente:

$$
\psi(p)=\delta(p-p')
$$

representa un estado de momento perfectamente definido, correspondiente al estado $|p'\rangle$.

Podemos resumirlo así:

| Distribución | Estado representado | Interpretación |
|---|---|---|
| $\delta(x-x')$ | $|x'\rangle$ | Posición perfectamente definida |
| $\delta(p-p')$ | $|p'\rangle$ | Momento perfectamente definido |

### Parte 4. ¿Son estados físicos reales?

Aquí debemos distinguir entre estados matemáticos ideales y estados físicos normalizables.

Para el estado de posición:

$$
\phi(x)=\delta(x-x').
$$

Su módulo al cuadrado no puede interpretarse como una densidad de probabilidad ordinaria normalizable. La distribución delta no pertenece al espacio habitual de funciones de onda cuadrado-integrables $L^2(\mathbb R)$.

Lo mismo sucede con el estado de momento.

Por tanto, ambos son estados propios generalizados, útiles para construir la teoría, pero no representan estados físicos normalizables de una partícula libre en todo el espacio.

La interpretación física es que pueden aproximarse mediante paquetes de onda cada vez más localizados:

- Un paquete de onda muy estrecho en posición aproxima un estado de posición definida.
- Un paquete de onda muy estrecho en momento aproxima un estado de momento definido.

Sin embargo, el principio de incertidumbre impide que ambas cantidades estén simultáneamente definidas con precisión arbitraria:

$$
\Delta x\Delta p\geq\frac{\hbar}{2}.
$$

**Conclusión:** las distribuciones delta describen estados ideales generalizados. Son fundamentales en la formulación matemática de la mecánica cuántica, aunque no son funciones de onda normalizables que representen estados físicos ordinarios.

---

## Ejercicio 8. Normalización y medición de la energía

**Enunciado.**

Se tiene:

$$
\Psi_\alpha(x)
=
3\Psi_1(x)+4\Psi_3(x),
$$

donde $\Psi_1$ y $\Psi_3$ son funciones propias del hamiltoniano correspondientes a $E_1$ y $E_3$.

Se pide:

(a) Normalizar el estado.
sq
(b) Determinar si es un estado propio del hamiltoniano.

(c) Encontrar los posibles valores de energía y sus probabilidades.

(d) Calcular la energía esperada.

### Concepto y razón de ser

Este ejercicio introduce la superposición de estados propios y su relación con las mediciones.

Recordemos que el hamiltoniano representa el observable energía:

$$
\hat H.
$$

Sus estados propios satisfacen:

$$
\hat H\Psi_n=E_n\Psi_n.
$$

Esto significa que, si la partícula se encuentra en un estado propio normalizado del hamiltoniano, una medición de energía produce el valor propio correspondiente con probabilidad uno.

Pero ¿qué sucede cuando el estado es una combinación de varios estados propios?

En ese caso, la medición puede producir diferentes valores de energía.

Para resolver el ejercicio asumiremos que $\Psi_1$ y $\Psi_3$ están normalizadas y son ortogonales:

$$
\langle\Psi_1|\Psi_1\rangle=1,
$$

$$
\langle\Psi_3|\Psi_3\rangle=1,
$$

$$
\langle\Psi_1|\Psi_3\rangle=0.
$$

Esta es la situación habitual cuando son estados propios normalizados de un hamiltoniano hermítico y corresponden a valores propios distintos.

### Apartado (a). Normalizar la función de onda

La función de onda es:

$$
\Psi_\alpha
=
3\Psi_1+4\Psi_3.
$$

La condición de normalización es:

$$
\langle\Psi_\alpha|\Psi_\alpha\rangle=1.
$$

Desarrollamos:

$$
\langle\Psi_\alpha|\Psi_\alpha\rangle
=
\langle3\Psi_1+4\Psi_3
|3\Psi_1+4\Psi_3\rangle.
$$

Sacamos los coeficientes:

$$
=
9\langle\Psi_1|\Psi_1\rangle
+
12\langle\Psi_1|\Psi_3\rangle
+
12\langle\Psi_3|\Psi_1\rangle
+
16\langle\Psi_3|\Psi_3\rangle.
$$

Usamos la normalización y ortogonalidad:

$$
=9(1)+12(0)+12(0)+16(1).
$$

Por tanto:

$$
\langle\Psi_\alpha|\Psi_\alpha\rangle=25.
$$

La norma del estado es:

$$
\|\Psi_\alpha\|=\sqrt{25}=5.
$$

Para normalizar, dividimos la función de onda entre 5:

$$
\boxed{
\Psi_{\alpha,\text{norm}}(x)
=
\frac{3}{5}\Psi_1(x)
+
\frac{4}{5}\Psi_3(x).
}
$$

Comprobamos:

$$
\left(\frac35\right)^2+
\left(\frac45\right)^2
=
\frac9{25}+\frac{16}{25}=1.
$$

### Apartado (b). ¿Es un estado propio del hamiltoniano?

Un estado propio debe satisfacer:

$$
\hat H\Psi_\alpha=E\Psi_\alpha.
$$

Aplicamos el hamiltoniano al estado normalizado:

$$
\hat H\Psi_{\alpha,\text{norm}}
=
\hat H\left(
\frac35\Psi_1+\frac45\Psi_3
\right).
$$

Por linealidad:

$$
=
\frac35\hat H\Psi_1+
\frac45\hat H\Psi_3.
$$

Como las funciones son estados propios:

$$
=
\frac35E_1\Psi_1+
\frac45E_3\Psi_3.
$$

Para que el estado sea propio, debe existir un mismo valor $E$ tal que:

$$
\frac35E_1\Psi_1+
\frac45E_3\Psi_3
=
E\left(
\frac35\Psi_1+\frac45\Psi_3
\right).
$$

Desarrollamos el lado derecho:

$$
=
\frac35E\Psi_1+
\frac45E\Psi_3.
$$

Igualando los coeficientes de los estados ortogonales:

$$
E_1=E,
\qquad
E_3=E.
$$

Por tanto, necesariamente:

$$
E_1=E_3.
$$

En general, cuando $E_1\neq E_3$:

$$
\boxed{
\Psi_{\alpha,\text{norm}}
\text{ no es un estado propio de }\hat H.
}
$$

Es una superposición de dos estados propios con energías diferentes.

*Nota:* si $E_1=E_3$, los dos estados pertenecen al mismo subespacio degenerado y cualquier combinación lineal de ellos también es un estado propio.

### Apartado (c). Valores posibles de energía y probabilidades

La función normalizada es:

$$
\Psi_{\alpha,\text{norm}}
=
\frac35\Psi_1+\frac45\Psi_3.
$$

La regla de Born establece que la probabilidad de obtener un valor propio es el módulo al cuadrado del coeficiente de su estado propio normalizado.

Por tanto, para obtener $E_1$:

$$
P(E_1)
=
\left|\frac35\right|^2.
$$

Así:

$$
\boxed{P(E_1)=\frac9{25}=0.36.}
$$

Para obtener $E_3$:

$$
P(E_3)
=
\left|\frac45\right|^2.
$$

Entonces:

$$
\boxed{P(E_3)=\frac{16}{25}=0.64.}
$$

Comprobamos:

$$
P(E_1)+P(E_3)=1.
$$

Por tanto, los únicos resultados posibles de una medición de energía son:

$$
\boxed{
\begin{aligned}
E_1 &: 36\%,\\
E_3 &: 64\%.
\end{aligned}
}
$$

### Apartado (d). Valor esperado de la energía

El valor esperado de un observable $\hat H$ es:

$$
\boxed{
\langle H\rangle
=
\langle\Psi_\alpha|\hat H|\Psi_\alpha\rangle.
}
$$

Desarrollamos:

$$
\langle H\rangle
=
\left\langle
\frac35\Psi_1+\frac45\Psi_3
\middle|
\hat H
\middle|
\frac35\Psi_1+\frac45\Psi_3
\right\rangle.
$$

Aplicando el hamiltoniano y utilizando la ortogonalidad:

$$
\langle H\rangle
=
\frac9{25}E_1
+
\frac{16}{25}E_3.
$$

Por tanto:

$$
\boxed{
\langle H\rangle
=
\frac{9E_1+16E_3}{25}.
}
$$

Este resultado también se puede obtener multiplicando cada energía posible por su probabilidad y sumando:

$$
\boxed{
\langle H\rangle
=
P(E_1)E_1+P(E_3)E_3.
}
$$

### Interpretación física del ejercicio

Hay que distinguir tres cosas:

- El estado cuántico es una superposición de dos estados propios.
- Una medición individual de energía produce $E_1$ o $E_3$, no necesariamente el valor esperado.
- El valor esperado es el promedio estadístico que se obtendría al repetir muchas veces la medición sobre sistemas preparados en el mismo estado.

Por ejemplo, si se prepararan 100 partículas en el estado indicado, esperaríamos aproximadamente 36 mediciones con resultado $E_1$ y 64 con resultado $E_3$.

El resultado promedio de energía sería:

$$
\langle H\rangle
=
0.36E_1+0.64E_3.
$$

Esta distinción entre superposición, resultados de una medición y valor esperado será utilizada repetidamente en el ejercicio 9.

---

## Ejercicio 9. Oscilador armónico: valor esperado de la energía

**Enunciado.**

Se considera el hamiltoniano:

$$
\hat H
=
\frac{\hat p^2}{2m}
+
\frac{m\omega^2}{2}\hat x^2,
$$

y el estado:

$$
\Psi_\alpha(x)
=
\frac{1}{\sqrt2}
\left(\Psi_0(x)-\Psi_1(x)\right),
$$

donde:

$$
\Psi_0(x)
=
\left(\frac{\lambda}{\pi}\right)^{1/4}
e^{-\lambda x^2/2},
$$

$$
\Psi_1(x)
=
\left(\frac{\lambda}{\pi}\right)^{1/4}
\sqrt{2\lambda}\,x
e^{-\lambda x^2/2},
$$

con:

$$
\lambda=\frac{m\omega}{\hbar}.
$$

Se pide:

(a) Encontrar el valor esperado de energía.

(b) Obtener los valores propios $E_0$ y $E_1$.

(c) Demostrar que el valor esperado coincide con la suma de las probabilidades multiplicadas por sus correspondientes energías.

### Concepto y razón de ser

Este ejercicio aplica lo aprendido en el ejercicio 8, pero utilizando un sistema físico concreto: el oscilador armónico cuántico.

El oscilador armónico es uno de los sistemas más importantes de la mecánica cuántica porque describe, aproximadamente, pequeñas oscilaciones alrededor de una posición de equilibrio.

Aparece en el estudio de vibraciones moleculares, redes cristalinas y otros sistemas físicos.

Su hamiltoniano tiene dos contribuciones:

$$
\hat H=\hat K+\hat V,
$$

donde:

$$
\hat K=\frac{\hat p^2}{2m}
$$

es la energía cinética y:

$$
\hat V=\frac{m\omega^2}{2}\hat x^2
$$

es la energía potencial.

El parámetro:

$$
\lambda=\frac{m\omega}{\hbar}
$$

determina la anchura de las funciones de onda. Tiene dimensiones de inverso de longitud al cuadrado.

Las funciones $\Psi_0$ y $\Psi_1$ corresponden, respectivamente, al estado fundamental y al primer estado excitado del oscilador armónico.

Sus propiedades principales son:

$$
\hat H\Psi_0=E_0\Psi_0,
$$

$$
\hat H\Psi_1=E_1\Psi_1.
$$

Además, están normalizadas y son ortogonales:

$$
\int_{-\infty}^{\infty}|\Psi_0|^2dx=1,
$$

$$
\int_{-\infty}^{\infty}|\Psi_1|^2dx=1,
$$

$$
\int_{-\infty}^{\infty}\Psi_0^*\Psi_1dx=0.
$$

La última propiedad también puede observarse porque $\Psi_0$ es par y $\Psi_1$ es impar.

### Apartado (a). Valor esperado de la energía

El valor esperado de energía es:

$$
\langle H\rangle
=
\langle\Psi_\alpha|\hat H|\Psi_\alpha\rangle.
$$

Sustituimos el estado:

$$
\langle H\rangle
=
\frac12
\langle\Psi_0-\Psi_1|
\hat H
|\Psi_0-\Psi_1\rangle.
$$

Distribuimos:

$$
\begin{aligned}
\langle H\rangle
=\frac12\big(
&\langle\Psi_0|\hat H|\Psi_0\rangle\\
-&\langle\Psi_0|\hat H|\Psi_1\rangle\\
-&\langle\Psi_1|\hat H|\Psi_0\rangle\\
+&\langle\Psi_1|\hat H|\Psi_1\rangle
\big).
\end{aligned}
$$

Usamos las ecuaciones de valores propios:

$$
\hat H|\Psi_0\rangle=E_0|\Psi_0\rangle,
$$

$$
\hat H|\Psi_1\rangle=E_1|\Psi_1\rangle.
$$

Por consiguiente:

$$
\begin{aligned}
\langle H\rangle
=\frac12\big(
&E_0\langle\Psi_0|\Psi_0\rangle\\
-&E_1\langle\Psi_0|\Psi_1\rangle\\
-&E_0\langle\Psi_1|\Psi_0\rangle\\
+&E_1\langle\Psi_1|\Psi_1\rangle
\big).
\end{aligned}
$$

Como los estados están normalizados y son ortogonales:

$$
\langle\Psi_0|\Psi_0\rangle=1,
$$

$$
\langle\Psi_1|\Psi_1\rangle=1,
$$

$$
\langle\Psi_0|\Psi_1\rangle=0.
$$

Entonces:

$$
\langle H\rangle
=
\frac12(E_0+E_1).
$$

Por tanto:

$$
\boxed{
\langle H\rangle=\frac{E_0+E_1}{2}.
}
$$

Para dar un resultado numérico en términos de $m,\omega,\hbar$, necesitamos conocer los valores propios. Eso se obtiene en el siguiente apartado.

### Apartado (b). Encontrar los valores propios $E_0$ y $E_1$

Partimos del hamiltoniano:

$$
\hat H
=
\frac{\hat p^2}{2m}
+
\frac{m\omega^2}{2}\hat x^2.
$$

En representación de coordenadas:

$$
\hat p=-i\hbar\frac{d}{dx},
$$

$$
\hat p^2=-\hbar^2\frac{d^2}{dx^2}.
$$

Por tanto:

$$
\boxed{
\hat H
=
-\frac{\hbar^2}{2m}\frac{d^2}{dx^2}
+
\frac{m\omega^2}{2}x^2.
}
$$

**1. Encontrar $E_0$.**

Tenemos:

$$
\Psi_0(x)=Ae^{-\lambda x^2/2},
$$

donde:

$$
A=\left(\frac{\lambda}{\pi}\right)^{1/4}.
$$

Calculamos la primera derivada:

$$
\Psi_0'(x)
=
-\lambda x\Psi_0(x).
$$

La segunda derivada es:

$$
\Psi_0''(x)
=
-\lambda\Psi_0(x)
-\lambda x\Psi_0'(x).
$$

Sustituyendo la primera derivada:

$$
\Psi_0''(x)
=
-\lambda\Psi_0(x)
+\lambda^2x^2\Psi_0(x).
$$

Así:

$$
\boxed{
\Psi_0''(x)
=
(\lambda^2x^2-\lambda)\Psi_0(x).
}
$$

Aplicamos el hamiltoniano:

$$
\hat H\Psi_0
=
-\frac{\hbar^2}{2m}
(\lambda^2x^2-\lambda)\Psi_0
+
\frac{m\omega^2}{2}x^2\Psi_0.
$$

Agrupamos:

$$
\hat H\Psi_0
=
\left[
\frac{\hbar^2\lambda}{2m}
+
x^2\left(
-\frac{\hbar^2\lambda^2}{2m}
+\frac{m\omega^2}{2}
\right)
\right]\Psi_0.
$$

Utilizamos:

$$
\lambda=\frac{m\omega}{\hbar}.
$$

Observamos que:

$$
\frac{\hbar^2\lambda^2}{2m}
=
\frac{m\omega^2}{2}.
$$

Por tanto, el término que multiplica a $x^2$ se anula:

$$
-\frac{\hbar^2\lambda^2}{2m}
+\frac{m\omega^2}{2}=0.
$$

Queda:

$$
\hat H\Psi_0
=
\frac{\hbar^2\lambda}{2m}\Psi_0.
$$

Sustituimos nuevamente $\lambda$:

$$
\hat H\Psi_0
=
\frac{\hbar^2}{2m}
\frac{m\omega}{\hbar}\Psi_0.
$$

Entonces:

$$
\hat H\Psi_0
=
\frac{\hbar\omega}{2}\Psi_0.
$$

Comparando con la ecuación de valores propios:

$$
\hat H\Psi_0=E_0\Psi_0,
$$

obtenemos:

$$
\boxed{E_0=\frac{\hbar\omega}{2}.}
$$

**2. Encontrar $E_1$.**

La función es:

$$
\Psi_1(x)=\sqrt{2\lambda}\,x\Psi_0(x).
$$

Para simplificar, definimos:

$$
f(x)=x\Psi_0(x).
$$

Primera derivada:

$$
f'(x)
=
\Psi_0(x)+x\Psi_0'(x).
$$

Utilizando $\Psi_0'=-\lambda x\Psi_0$:

$$
f'(x)
=
(1-\lambda x^2)\Psi_0(x).
$$

Segunda derivada:

$$
f''(x)
=
-2\lambda x\Psi_0
+
(1-\lambda x^2)\Psi_0'.
$$

Sustituimos nuevamente:

$$
f''(x)
=
-2\lambda x\Psi_0
-\lambda x(1-\lambda x^2)\Psi_0.
$$

Agrupando:

$$
f''(x)
=
(\lambda^2x^3-3\lambda x)\Psi_0(x).
$$

Como $f=x\Psi_0$:

$$
\boxed{
f''(x)
=
(\lambda^2x^2-3\lambda)f(x).
}
$$

La función $\Psi_1$ es una constante multiplicada por $f$, por lo que satisface la misma relación diferencial:

$$
\Psi_1''
=
(\lambda^2x^2-3\lambda)\Psi_1.
$$

Aplicamos el hamiltoniano:

$$
\hat H\Psi_1
=
-\frac{\hbar^2}{2m}
(\lambda^2x^2-3\lambda)\Psi_1
+
\frac{m\omega^2}{2}x^2\Psi_1.
$$

Agrupando:

$$
\hat H\Psi_1
=
\left[
\frac{3\hbar^2\lambda}{2m}
+
x^2\left(
-\frac{\hbar^2\lambda^2}{2m}
+\frac{m\omega^2}{2}
\right)
\right]\Psi_1.
$$

El término de $x^2$ vuelve a anularse. Por tanto:

$$
\hat H\Psi_1
=
\frac{3\hbar^2\lambda}{2m}\Psi_1.
$$

Sustituimos $\lambda=m\omega/\hbar$:

$$
\hat H\Psi_1
=
\frac{3\hbar\omega}{2}\Psi_1.
$$

Entonces:

$$
\boxed{E_1=\frac{3\hbar\omega}{2}.}
$$

### Regresar al apartado (a)

Ya conocemos las dos energías:

$$
E_0=\frac{\hbar\omega}{2},
\qquad
E_1=\frac{3\hbar\omega}{2}.
$$

Sustituimos:

$$
\langle H\rangle
=
\frac12
\left(
\frac{\hbar\omega}{2}
+
\frac{3\hbar\omega}{2}
\right).
$$

$$
=
\frac12\left(2\hbar\omega\right).
$$

Por tanto:

$$
\boxed{
\langle H\rangle=\hbar\omega.
}
$$

### Apartado (c). Demostración mediante probabilidades

Queremos comprobar:

$$
\langle H\rangle
=
\sum_nP(E_n)E_n.
$$

La función de onda es:

$$
\Psi_\alpha
=
\frac{1}{\sqrt2}\Psi_0
-
\frac{1}{\sqrt2}\Psi_1.
$$

Las probabilidades son:

$$
P(E_0)
=
\left|\frac{1}{\sqrt2}\right|^2
=
\frac12,
$$

$$
P(E_1)
=
\left|-\frac{1}{\sqrt2}\right|^2
=
\frac12.
$$

Por consiguiente:

$$
\langle H\rangle_{\text{prob}}
=
\frac12E_0+\frac12E_1.
$$

Sustituimos:

$$
=
\frac12\left(\frac{\hbar\omega}{2}\right)
+
\frac12\left(\frac{3\hbar\omega}{2}\right).
$$

Entonces:

$$
\langle H\rangle_{\text{prob}}
=
\frac{\hbar\omega}{4}
+
\frac{3\hbar\omega}{4}.
$$

Finalmente:

$$
\boxed{
\langle H\rangle_{\text{prob}}=\hbar\omega.
}
$$

Este resultado coincide con el obtenido directamente:

$$
\boxed{
\langle H\rangle
=
\langle H\rangle_{\text{prob}}
=
\hbar\omega.
}
$$

### Interpretación física

El sistema no se encuentra en un estado propio de energía, sino en una superposición de los dos primeros estados del oscilador.

Una medición individual puede producir:

$$
E_0=\frac{\hbar\omega}{2}
$$

o:

$$
E_1=\frac{3\hbar\omega}{2}.
$$

Ambos resultados tienen la misma probabilidad.

La energía promedio es:

$$
\langle H\rangle=\hbar\omega.
$$

Es importante recordar que este valor no es necesariamente una energía que se obtenga en una medición individual. Es el promedio estadístico de muchas mediciones realizadas sobre sistemas preparados en el mismo estado.

---

## Ejercicio 10. Electrón en un cristal: simetría de traslación

**Enunciado.**

El hamiltoniano de un electrón en un cristal es:

$$
\hat H=\frac{\hat p^2}{2m}+W(x),
$$

donde el potencial tiene periodicidad de red:

$$
W(x)=W(x+\vec R_n).
$$

Se pide escribir la ecuación de valores propios en la representación de momento y demostrar que:

$$
\Psi(x-\vec R_n)
=
e^{-(i/\hbar)\hat p\cdot\vec R_n}\Psi(x)
$$

es función propia de $\hat H$.

### Concepto y razón de ser

Este ejercicio utiliza los operadores de traslación estudiados en los primeros ejercicios para analizar un sistema físico real: un electrón dentro de un cristal.

Los átomos de un cristal forman una estructura periódica. En consecuencia, el potencial que experimenta un electrón se repite espacialmente.

Por ejemplo, si el electrón se desplaza desde una celda de la red hasta otra celda equivalente, el potencial que experimenta es el mismo.

Esta simetría tiene consecuencias importantes sobre los estados electrónicos y es el punto de partida del estudio de las bandas de energía en sólidos.

La idea fundamental es:

> Si el hamiltoniano no cambia bajo una transformación de traslación, dicha transformación lleva estados propios del hamiltoniano a otros estados propios con la misma energía.

### Parte 1. Ecuación de valores propios en representación de momento

Partimos de:

$$
\hat H\Psi=E\Psi.
$$

En representación de momento:

$$
\Phi(p)=\langle p|\Psi\rangle.
$$

Aplicamos $\langle p|$ a la ecuación:

$$
\langle p|\hat H|\Psi\rangle
=
E\langle p|\Psi\rangle.
$$

Sustituimos el hamiltoniano:

$$
\left\langle p\left|
\frac{\hat p^2}{2m}+W(x)
\right|\Psi\right\rangle
=
E\Phi(p).
$$

Por linealidad:

$$
\frac{1}{2m}\langle p|\hat p^2|\Psi\rangle
+
\langle p|W|\Psi\rangle
=
E\Phi(p).
$$

Como los estados de momento son estados propios de $\hat p$:

$$
\hat p|p\rangle=p|p\rangle,
$$

obtenemos:

$$
\langle p|\hat p^2|\Psi\rangle
=
p^2\Phi(p).
$$

El primer término es:

$$
\frac{p^2}{2m}\Phi(p).
$$

Para el potencial introducimos la relación de completitud:

$$
\hat 1=\int|p'\rangle\langle p'|\,dp'.
$$

Entonces:

$$
\langle p|W|\Psi\rangle
=
\int
\langle p|W|p'\rangle
\langle p'|\Psi\rangle\,dp'.
$$

Es decir:

$$
\langle p|W|\Psi\rangle
=
\int
\langle p|W|p'\rangle
\Phi(p')\,dp'.
$$

Definiendo:

$$
\widetilde W(p-p')
=
\langle p|W|p'\rangle,
$$

obtenemos:

$$
\boxed{
\frac{p^2}{2m}\Phi(p)
+
\int_{-\infty}^{\infty}
\widetilde W(p-p')\Phi(p')\,dp'
=
E\Phi(p).
}
$$

Esta es la ecuación de valores propios en representación de momento.

Con la convención de Fourier adoptada en esta explicación:

$$
\langle p|W|p'\rangle
=
\frac{1}{2\pi\hbar}
\int_{-\infty}^{\infty}
W(x)e^{-i(p-p')x/\hbar}\,dx.
$$

En tres dimensiones se reemplazan las integrales y los productos escalares por sus correspondientes expresiones vectoriales.

**¿Por qué aparece una integral?**

Porque el potencial $W(x)$ no tiene por qué ser diagonal en la base de momento.

En otras palabras, un estado con momento definido no necesariamente conserva su momento cuando interactúa con el potencial.

El potencial puede acoplar diferentes componentes de momento.

De hecho, para un potencial periódico, su representación de Fourier produce acoplamientos entre momentos que difieren en vectores de la red recíproca.

Si escribimos:

$$
W(x)=\sum_{\vec G}W_{\vec G}e^{i\vec G\cdot x},
$$

donde $\vec G$ son vectores de la red recíproca, el término de potencial se expresa como:

$$
\sum_{\vec G}
W_{\vec G}\Phi(p-\hbar\vec G).
$$

Así, la ecuación también puede escribirse:

$$
\boxed{
\frac{p^2}{2m}\Phi(p)
+
\sum_{\vec G}
W_{\vec G}\Phi(p-\hbar\vec G)
=
E\Phi(p).
}
$$

Esta expresión muestra directamente cómo la periodicidad del cristal relaciona diferentes componentes de momento.

### Parte 2. Demostrar que una traslación produce otro estado propio

Partimos del operador de traslación:

$$
\hat T(\vec R_n)
=
e^{-(i/\hbar)\hat p\cdot\vec R_n}.
$$

Sabemos que:

$$
\hat T(\vec R_n)\Psi(x)
=
\Psi(x-\vec R_n).
$$

Supongamos que $\Psi(x)$ es una función propia del hamiltoniano:

$$
\hat H\Psi(x)=E\Psi(x).
$$

Queremos demostrar que:

$$
\hat H\left[\hat T(\vec R_n)\Psi(x)\right]
=
E\hat T(\vec R_n)\Psi(x).
$$

Para esto debemos verificar que:

$$
[\hat H,\hat T(\vec R_n)]=0.
$$

Desarrollamos:

$$
\left[
\frac{\hat p^2}{2m}+W(x),
\hat T(\vec R_n)
\right].
$$

Por linealidad:

$$
=
\frac{1}{2m}
[\hat p^2,\hat T(\vec R_n)]
+
[W(x),\hat T(\vec R_n)].
$$

**Primera parte: término cinético.**

El operador de traslación es una función del operador momento.

Por tanto, conmuta con cualquier potencia de este:

$$
[\hat p^2,\hat T(\vec R_n)]=0.
$$

**Segunda parte: término potencial.**

Aplicamos los operadores sobre una función arbitraria $f(x)$.

Por un lado:

$$
W(x)\hat T(\vec R_n)f(x)
=
W(x)f(x-\vec R_n).
$$

Por otro:

$$
\hat T(\vec R_n)W(x)f(x)
=
W(x-\vec R_n)f(x-\vec R_n).
$$

Pero la periodicidad del cristal establece:

$$
W(x)=W(x-\vec R_n).
$$

Por tanto, ambas expresiones son iguales:

$$
W(x)\hat T(\vec R_n)
=
\hat T(\vec R_n)W(x).
$$

Es decir:

$$
[W(x),\hat T(\vec R_n)]=0.
$$

Concluimos:

$$
\boxed{
[\hat H,\hat T(\vec R_n)]=0.
}
$$

**Paso final.**

Utilizamos la conmutación:

$$
\hat H\hat T(\vec R_n)
=
\hat T(\vec R_n)\hat H.
$$

Aplicamos ambos lados sobre $\Psi$:

$$
\hat H\hat T(\vec R_n)\Psi
=
\hat T(\vec R_n)\hat H\Psi.
$$

Como:

$$
\hat H\Psi=E\Psi,
$$

obtenemos:

$$
\hat H\hat T(\vec R_n)\Psi
=
E\hat T(\vec R_n)\Psi.
$$

Finalmente:

$$
\boxed{
\Psi(x-\vec R_n)
=
\hat T(\vec R_n)\Psi(x)
}
$$

también es función propia del hamiltoniano con el mismo valor propio $E$.

### Interpretación física

El potencial del cristal es periódico. Por tanto, trasladar un estado electrónico una distancia equivalente a un vector de la red no modifica su energía.

Esto significa que existe una simetría discreta de traslación.

El resultado está relacionado con el teorema de Bloch, que establece que los estados electrónicos en un potencial periódico pueden elegirse de forma que sean estados propios de las traslaciones de la red.

Hay una distinción importante: el ejercicio demuestra que una traslación de un estado propio produce otro estado propio con la misma energía. No demuestra por sí solo que cualquier estado propio sea también un estado propio de traslación; esa elección simultánea puede realizarse aprovechando la simetría del hamiltoniano.

---

## Ejercicio 11. Estado fundamental de una partícula en un potencial delta atractivo

**Enunciado.**

Se tiene el potencial:

$$
V(x)=c\delta(x),
\qquad c<0.
$$

Se pide encontrar el estado de menor energía utilizando:

1. La representación de momento.
2. La representación de coordenadas.

Finalmente, se deben comparar ambas soluciones.

### Concepto y razón de ser

Este ejercicio es particularmente importante porque obliga a resolver el mismo problema físico utilizando las dos representaciones desarrolladas en la lista.

El potencial:

$$
V(x)=c\delta(x)
$$

se denomina potencial delta de Dirac.

Representa una interacción localizada en un único punto, $x=0$.

Aunque es un modelo idealizado, tiene una ventaja matemática: permite estudiar de manera exacta un problema de potencial localizado.

La condición:

$$
c<0
$$

significa que el potencial es atractivo.

Una partícula puede quedar ligada alrededor del origen, formando un estado de energía negativa.

Para encontrar el estado fundamental debemos buscar una solución normalizable cuya energía sea menor que cero.

Usaremos la siguiente notación:

$$
\Phi(p)=\langle p|\Psi\rangle
$$

para la función de onda en momento, y:

$$
\Psi(x)=\langle x|\Psi\rangle
$$

para la función de onda en coordenadas.

### Parte 1. Solución en representación de momento

El hamiltoniano es:

$$
\hat H
=
\frac{\hat p^2}{2m}
+
c\delta(x).
$$

La ecuación de Schrödinger independiente del tiempo es:

$$
\hat H|\Psi\rangle=E|\Psi\rangle.
$$

Aplicamos $\langle p|$:

$$
\frac{p^2}{2m}\Phi(p)
+
c\langle p|\delta(x)|\Psi\rangle
=
E\Phi(p).
$$

Para evaluar el término del potencial, insertamos la identidad:

$$
\hat 1=\int|p'\rangle\langle p'|\,dp'.
$$

Así:

$$
\langle p|\delta(x)|\Psi\rangle
=
\int
\langle p|\delta(x)|p'\rangle
\Phi(p')\,dp'.
$$

Recordamos:

$$
\langle p|x\rangle
=
\frac{1}{\sqrt{2\pi\hbar}}e^{-ipx/\hbar}.
$$

Por tanto:

$$
\begin{aligned}
\langle p|\delta(x)|p'\rangle
&=
\int
\langle p|x\rangle
\delta(x)
\langle x|p'\rangle\,dx\\
&=
\frac{1}{2\pi\hbar}
\int
\delta(x)e^{i(p'-p)x/\hbar}\,dx.
\end{aligned}
$$

La propiedad de selección de la delta nos da:

$$
\boxed{
\langle p|\delta(x)|p'\rangle
=
\frac{1}{2\pi\hbar}.
}
$$

Por consiguiente:

$$
\langle p|\delta(x)|\Psi\rangle
=
\frac{1}{2\pi\hbar}
\int\Phi(p')\,dp'.
$$

Sustituimos en la ecuación de Schrödinger:

$$
\frac{p^2}{2m}\Phi(p)
+
\frac{c}{2\pi\hbar}
\int\Phi(p')\,dp'
=
E\Phi(p).
$$

Reordenando:

$$
\boxed{
\left(\frac{p^2}{2m}-E\right)\Phi(p)
=
-\frac{c}{2\pi\hbar}
\int\Phi(p')\,dp'.
}
$$

**Paso 2. Buscar un estado ligado.**

Para un estado ligado, la energía debe ser negativa:

$$
E<0.
$$

Definimos una cantidad positiva $P$, con dimensiones de momento:

$$
P=\sqrt{-2mE}.
$$

Por tanto:

$$
E=-\frac{P^2}{2m}.
$$

Sustituimos:

$$
\frac{p^2}{2m}+\frac{P^2}{2m}
=
\frac{p^2+P^2}{2m}.
$$

La ecuación queda:

$$
\frac{p^2+P^2}{2m}\Phi(p)
=
-\frac{c}{2\pi\hbar}
\int\Phi(p')\,dp'.
$$

Multiplicamos por $2m$:

$$
(p^2+P^2)\Phi(p)
=
-\frac{mc}{\pi\hbar}
\int\Phi(p')\,dp'.
$$

Despejamos:

$$
\boxed{
\Phi(p)
=
-\frac{mc}{\pi\hbar}
\frac{1}{p^2+P^2}
\int\Phi(p')\,dp'.
}
$$

**Paso 3. Utilizar la autoconsistencia de la solución.**

Definimos:

$$
I=\int_{-\infty}^{\infty}\Phi(p)\,dp.
$$

Entonces:

$$
\Phi(p)
=
-\frac{mc}{\pi\hbar}
\frac{I}{p^2+P^2}.
$$

Para determinar $P$, integramos ambos lados:

$$
I
=
-\frac{mc}{\pi\hbar}
I\int_{-\infty}^{\infty}
\frac{dp}{p^2+P^2}.
$$

Utilizamos la integral conocida:

$$
\int_{-\infty}^{\infty}
\frac{dp}{p^2+P^2}
=
\frac{\pi}{P},
\qquad P>0.
$$

Entonces:

$$
I
=
-\frac{mc}{\pi\hbar}
I\frac{\pi}{P}.
$$

Simplificando:

$$
I=-\frac{mc}{\hbar P}I.
$$

Buscamos una solución no trivial, de modo que $I\neq0$. Podemos dividir entre $I$:

$$
1=-\frac{mc}{\hbar P}.
$$

Despejamos:

$$
P=-\frac{mc}{\hbar}.
$$

Como $c<0$, el resultado es positivo, tal como requeríamos:

$$
\boxed{
P=\frac{m|c|}{\hbar}.
}
$$

**Paso 4. Encontrar la energía.**

Recordemos:

$$
E=-\frac{P^2}{2m}.
$$

Sustituimos:

$$
E=-\frac{1}{2m}
\left(\frac{m|c|}{\hbar}\right)^2.
$$

Simplificamos:

$$
\boxed{
E_0=-\frac{mc^2}{2\hbar^2}.
}
$$

Este es el valor de la energía del estado ligado.

**Paso 5. Normalizar la función de onda en momento.**

Sabemos que:

$$
\Phi(p)=\frac{C}{p^2+P^2}.
$$

La condición de normalización en momento es:

$$
\int_{-\infty}^{\infty}
|\Phi(p)|^2\,dp=1.
$$

Sustituimos:

$$
C^2
\int_{-\infty}^{\infty}
\frac{dp}{(p^2+P^2)^2}
=1,
$$

tomando $C$ real y positivo.

Utilizamos:

$$
\int_{-\infty}^{\infty}
\frac{dp}{(p^2+P^2)^2}
=
\frac{\pi}{2P^3}.
$$

Entonces:

$$
C^2\frac{\pi}{2P^3}=1.
$$

Despejando:

$$
C^2=\frac{2P^3}{\pi}.
$$

Por tanto:

$$
C=\sqrt{\frac{2P^3}{\pi}}.
$$

La solución normalizada en momento es:

$$
\boxed{
\Phi_0(p)
=
\sqrt{\frac{2P^3}{\pi}}
\frac{1}{p^2+P^2},
\qquad
P=\frac{m|c|}{\hbar}.
}
$$

Hemos obtenido el estado fundamental y su energía usando la representación de momento.

### Parte 2. Solución en representación de coordenadas

Ahora resolvemos el mismo problema utilizando:

$$
\hat H
=
-\frac{\hbar^2}{2m}\frac{d^2}{dx^2}
+
c\delta(x).
$$

La ecuación de Schrödinger es:

$$
-\frac{\hbar^2}{2m}
\frac{d^2\Psi}{dx^2}
+
c\delta(x)\Psi(x)
=
E\Psi(x).
$$

**Paso 1. Resolver para $x\neq0$.**

Cuando $x\neq0$:

$$
\delta(x)=0.
$$

Por tanto:

$$
-\frac{\hbar^2}{2m}
\frac{d^2\Psi}{dx^2}
=
E\Psi(x).
$$

Como buscamos un estado ligado, sabemos que:

$$
E<0.
$$

Escribimos:

$$
E=-\frac{\hbar^2\kappa^2}{2m},
$$

donde:

$$
\kappa>0.
$$

Sustituimos:

$$
-\frac{\hbar^2}{2m}\Psi''
=
-\frac{\hbar^2\kappa^2}{2m}\Psi.
$$

Simplificando:

$$
\boxed{\Psi''=\kappa^2\Psi.}
$$

La solución general es:

$$
\Psi(x)=Ae^{\kappa x}+Be^{-\kappa x}.
$$

Pero la función de onda debe ser normalizable. Por tanto:

- Cuando $x>0$, conservamos el término que decrece para $x\to+\infty$.
- Cuando $x<0$, conservamos el término que decrece para $x\to-\infty$.

Así:

$$
\Psi(x)=
\begin{cases}
A_+e^{-\kappa x},&x>0,\\
A_-e^{\kappa x},&x<0.
\end{cases}
$$

Para un potencial delta, la función de onda debe ser continua en el origen:

$$
A_+=A_-=A.
$$

Por consiguiente:

$$
\boxed{
\Psi(x)=Ae^{-\kappa|x|}.
}
$$

**Paso 2. Obtener la condición de salto de la derivada.**

La función tiene una derivada discontinua en $x=0$.

Para determinar esa discontinuidad integramos la ecuación de Schrödinger alrededor del origen:

$$
\int_{-\epsilon}^{+\epsilon}
\left[
-\frac{\hbar^2}{2m}\Psi''(x)
+c\delta(x)\Psi(x)
\right]dx
=
\int_{-\epsilon}^{+\epsilon}E\Psi(x)\,dx.
$$

Cuando $\epsilon\to0$, el término de la derecha tiende a cero.

La integral de la segunda derivada es:

$$
\int_{-\epsilon}^{+\epsilon}
\Psi''(x)dx
=
\Psi'(0^+)-\Psi'(0^-).
$$

Además, por la propiedad de la delta:

$$
\int_{-\epsilon}^{+\epsilon}
\delta(x)\Psi(x)dx=\Psi(0).
$$

Entonces:

$$
-\frac{\hbar^2}{2m}
\left[\Psi'(0^+)-\Psi'(0^-)\right]
+
c\Psi(0)=0.
$$

Despejando:

$$
\boxed{
\Psi'(0^+)-\Psi'(0^-)
=
\frac{2mc}{\hbar^2}\Psi(0).
}
$$

Esta es la condición de salto característica de un potencial delta.

**Paso 3. Aplicar la condición a nuestra función de onda.**

Tenemos:

$$
\Psi(x)=Ae^{-\kappa|x|}.
$$

Para $x>0$:

$$
\Psi'(x)=-\kappa Ae^{-\kappa x}.
$$

Por tanto:

$$
\Psi'(0^+)=-\kappa A.
$$

Para $x<0$:

$$
\Psi'(x)=\kappa Ae^{\kappa x}.
$$

Entonces:

$$
\Psi'(0^-)=\kappa A.
$$

La diferencia es:

$$
\Psi'(0^+)-\Psi'(0^-)
=
-2\kappa A.
$$

Aplicamos la condición de salto:

$$
-2\kappa A
=
\frac{2mc}{\hbar^2}A.
$$

Dividimos entre $2A$:

$$
-\kappa=\frac{mc}{\hbar^2}.
$$

Así:

$$
\boxed{
\kappa=-\frac{mc}{\hbar^2}
=
\frac{m|c|}{\hbar^2}.
}
$$

**Paso 4. Encontrar la energía.**

Sabemos que:

$$
E=-\frac{\hbar^2\kappa^2}{2m}.
$$

Sustituimos:

$$
E=-\frac{\hbar^2}{2m}
\left(\frac{m|c|}{\hbar^2}\right)^2.
$$

Finalmente:

$$
\boxed{
E_0=-\frac{mc^2}{2\hbar^2}.
}
$$

Obtenemos exactamente la misma energía que en la representación de momento.

**Paso 5. Normalizar la función de onda.**

La función es:

$$
\Psi_0(x)=Ae^{-\kappa|x|}.
$$

La normalización exige:

$$
\int_{-\infty}^{\infty}
|\Psi_0(x)|^2dx=1.
$$

Sustituimos:

$$
A^2
\int_{-\infty}^{\infty}
e^{-2\kappa|x|}dx=1.
$$

Como la función es par:

$$
2A^2\int_0^\infty e^{-2\kappa x}dx=1.
$$

Integramos:

$$
2A^2
\left[
-\frac{1}{2\kappa}e^{-2\kappa x}
\right]_0^\infty
=1.
$$

Por tanto:

$$
2A^2\frac{1}{2\kappa}=1.
$$

Obtenemos:

$$
\frac{A^2}{\kappa}=1.
$$

Así:

$$
A^2=\kappa.
$$

Elegimos la constante real positiva:

$$
A=\sqrt{\kappa}.
$$

La solución normalizada en coordenadas es:

$$
\boxed{
\Psi_0(x)=\sqrt{\kappa}e^{-\kappa|x|},
\qquad
\kappa=\frac{m|c|}{\hbar^2}.
}
$$

### Parte 3. Comparación de las soluciones

Hemos obtenido:

**Representación de coordenadas:**

$$
\boxed{
\Psi_0(x)=\sqrt{\kappa}e^{-\kappa|x|}.
}
$$

**Representación de momento:**

$$
\boxed{
\Phi_0(p)
=
\sqrt{\frac{2P^3}{\pi}}
\frac{1}{p^2+P^2},
\qquad P=\hbar\kappa.
}
$$

Ambas soluciones corresponden al mismo estado físico.

Para comprobarlo podemos transformar la función de onda de coordenadas a momento:

$$
\Phi_0(p)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\Psi_0(x)e^{-ipx/\hbar}\,dx.
$$

Sustituimos:

$$
\Phi_0(p)
=
\frac{\sqrt{\kappa}}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
e^{-\kappa|x|}e^{-ipx/\hbar}\,dx.
$$

Como la función exponencial es par, podemos escribir:

$$
\Phi_0(p)
=
\frac{2\sqrt{\kappa}}{\sqrt{2\pi\hbar}}
\int_0^\infty
e^{-\kappa x}
\cos\left(\frac{px}{\hbar}\right)dx.
$$

Utilizamos:

$$
\int_0^\infty e^{-ax}\cos(bx)\,dx
=
\frac{a}{a^2+b^2},
\qquad a>0.
$$

Entonces:

$$
\Phi_0(p)
=
\frac{2\sqrt{\kappa}}{\sqrt{2\pi\hbar}}
\frac{\kappa}
{\kappa^2+(p/\hbar)^2}.
$$

Multiplicamos numerador y denominador por $\hbar^2$:

$$
\Phi_0(p)
=
\frac{2\hbar^2\kappa^{3/2}}
{\sqrt{2\pi\hbar}}
\frac{1}{p^2+\hbar^2\kappa^2}.
$$

Definimos:

$$
P=\hbar\kappa.
$$

Por tanto:

$$
\boxed{
\Phi_0(p)
=
\sqrt{\frac{2P^3}{\pi}}
\frac{1}{p^2+P^2}.
}
$$

Esta es exactamente la solución encontrada mediante la representación de momento.

### ¿Qué podemos concluir?

Las dos representaciones describen el mismo estado cuántico, pero ofrecen información diferente sobre él:

- En coordenadas, la función de onda presenta una forma exponencial y decae al alejarnos del origen.
- En momento, la función de onda presenta una forma racional, proporcional a $1/(p^2+P^2)$.
- Ambas conducen a la misma energía del estado fundamental.

La conclusión principal es:

$$
\boxed{
\text{Las representaciones de posición y momento están relacionadas por Fourier.}
}
$$

No son soluciones físicas distintas. Son dos formas matemáticas de representar un mismo estado.

Además, para este potencial atractivo en una dimensión existe exactamente un estado ligado. La energía negativa encontrada corresponde a ese estado, que es por tanto el estado fundamental.

---

## Ejercicio 12. Función de onda gaussiana: momentos estadísticos

**Enunciado.**

El estado de una partícula está representado por:

$$
\Psi(x)=ce^{iqx-\alpha x^2},
$$

donde $c$ es una constante de normalización y $q,\alpha$ son parámetros reales.

Se pide:

(a) Calcular $\langle\hat p\rangle$ en representación de coordenadas.

(b) Obtener la distribución de probabilidad de momento y calcular nuevamente $\langle\hat p\rangle$.

(c) Calcular $\langle\hat p^2\rangle$ utilizando ambos métodos.

### Concepto y razón de ser

Este último ejercicio reúne varios resultados de la lista:

- Representación del momento en coordenadas.
- Transformadas de Fourier.
- Normalización de funciones de onda.
- Distribuciones de probabilidad.
- Valores esperados de observables.

La función de onda tiene dos factores:

$$
\Psi(x)=ce^{iqx}e^{-\alpha x^2}.
$$

El factor:

$$
e^{iqx}
$$

es una onda plana. Su presencia indica que el estado tiene un momento central relacionado con $q$.

Por otra parte:

$$
e^{-\alpha x^2}
$$

es una envolvente gaussiana que hace que la función de onda esté localizada espacialmente.

Esta combinación representa un paquete de onda gaussiano.

Para que sea normalizable necesitamos:

$$
\boxed{\alpha>0.}
$$

Además, $q$ tiene dimensiones de inverso de longitud, mientras que $\alpha$ tiene dimensiones de inverso de longitud al cuadrado.

### Paso preliminar. Normalizar la función de onda

Tenemos:

$$
\Psi(x)=ce^{iqx-\alpha x^2}.
$$

La condición de normalización es:

$$
\int_{-\infty}^{\infty}
|\Psi(x)|^2dx=1.
$$

Primero calculamos el módulo al cuadrado:

$$
\Psi^*(x)=c^*e^{-iqx-\alpha x^2}.
$$

Por tanto:

$$
|\Psi(x)|^2
=
|c|^2e^{-2\alpha x^2}.
$$

La normalización exige:

$$
|c|^2
\int_{-\infty}^{\infty}
e^{-2\alpha x^2}dx=1.
$$

Utilizamos la integral gaussiana:

$$
\int_{-\infty}^{\infty}e^{-ax^2}dx
=
\sqrt{\frac{\pi}{a}},
\qquad a>0.
$$

Entonces:

$$
|c|^2\sqrt{\frac{\pi}{2\alpha}}=1.
$$

Despejando:

$$
|c|^2=\sqrt{\frac{2\alpha}{\pi}}.
$$

Podemos elegir $c$ real y positivo, ya que una fase global no cambia las probabilidades:

$$
\boxed{
c=\left(\frac{2\alpha}{\pi}\right)^{1/4}.
}
$$

De esta forma:

$$
\boxed{
|\Psi(x)|^2
=
\sqrt{\frac{2\alpha}{\pi}}
e^{-2\alpha x^2}.
}
$$

### Apartado (a). Calcular $\langle\hat p\rangle$ en coordenadas

El valor esperado del momento es:

$$
\langle\hat p\rangle
=
\int_{-\infty}^{\infty}
\Psi^*(x)\hat p\Psi(x)\,dx.
$$

En representación de coordenadas:

$$
\hat p=-i\hbar\frac{\partial}{\partial x}.
$$

Por tanto:

$$
\boxed{
\langle\hat p\rangle
=
\int_{-\infty}^{\infty}
\Psi^*(x)
\left(-i\hbar\frac{\partial}{\partial x}\right)
\Psi(x)\,dx.
}
$$

**Paso 1. Derivar la función de onda.**

Tenemos:

$$
\Psi(x)=ce^{iqx-\alpha x^2}.
$$

Aplicamos la regla de la cadena:

$$
\frac{d\Psi}{dx}
=
c(iq-2\alpha x)e^{iqx-\alpha x^2}.
$$

Como el factor exponencial junto con $c$ es precisamente $\Psi(x)$:

$$
\boxed{
\frac{d\Psi}{dx}
=
(iq-2\alpha x)\Psi(x).
}
$$

**Paso 2. Aplicar el operador momento.**

$$
\hat p\Psi(x)
=
-i\hbar(iq-2\alpha x)\Psi(x).
$$

Distribuimos:

$$
\boxed{
\hat p\Psi(x)
=
(\hbar q+2i\hbar\alpha x)\Psi(x).
}
$$

**Paso 3. Sustituir en el valor esperado.**

Tenemos:

$$
\langle\hat p\rangle
=
\int_{-\infty}^{\infty}
\Psi^*(x)
(\hbar q+2i\hbar\alpha x)
\Psi(x)\,dx.
$$

Reagrupamos:

$$
\langle\hat p\rangle
=
\int_{-\infty}^{\infty}
(\hbar q+2i\hbar\alpha x)
|\Psi(x)|^2dx.
$$

Distribuimos la integral:

$$
\langle\hat p\rangle
=
\hbar q
\int_{-\infty}^{\infty}|\Psi(x)|^2dx
+
2i\hbar\alpha
\int_{-\infty}^{\infty}
x|\Psi(x)|^2dx.
$$

La primera integral vale 1 por normalización:

$$
\int_{-\infty}^{\infty}|\Psi(x)|^2dx=1.
$$

La segunda integral se anula porque:

- $x$ es una función impar.
- $|\Psi(x)|^2$ es una función par.

El producto es impar, y su integral en todo el eje real es cero:

$$
\int_{-\infty}^{\infty}
x|\Psi(x)|^2dx=0.
$$

Por tanto:

$$
\boxed{
\langle\hat p\rangle=\hbar q.
}
$$

### Apartado (b). Distribución de probabilidad de momento

Ahora debemos cambiar de representación.

La función de onda en momento es:

$$
\Phi(p)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\Psi(x)e^{-ipx/\hbar}dx.
$$

Sustituimos:

$$
\Phi(p)
=
\frac{c}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
e^{iqx-\alpha x^2}
e^{-ipx/\hbar}dx.
$$

Agrupamos los exponentes:

$$
\Phi(p)
=
\frac{c}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
e^{-\alpha x^2}
e^{-i(p/\hbar-q)x}dx.
$$

Esta es una transformada de Fourier de una gaussiana.

Utilizamos la identidad:

$$
\int_{-\infty}^{\infty}
e^{-\alpha x^2}e^{-ikx}dx
=
\sqrt{\frac{\pi}{\alpha}}
e^{-k^2/(4\alpha)}.
$$

En nuestro caso:

$$
k=\frac{p}{\hbar}-q.
$$

Entonces:

$$
\Phi(p)
=
\frac{c}{\sqrt{2\pi\hbar}}
\sqrt{\frac{\pi}{\alpha}}
e^{-(p/\hbar-q)^2/(4\alpha)}.
$$

La representación de momento es:

$$
\boxed{
\Phi(p)
=
\frac{c}{\sqrt{2\pi\hbar}}
\sqrt{\frac{\pi}{\alpha}}
e^{-(p/\hbar-q)^2/(4\alpha)}.
}
$$

**Paso 2. Calcular la distribución de probabilidad.**

La distribución de probabilidad de momento es:

$$
P(p)=|\Phi(p)|^2.
$$

Como $c$ es real y positivo:

$$
P(p)
=
\frac{c^2}{2\pi\hbar}
\frac{\pi}{\alpha}
e^{-(p/\hbar-q)^2/(2\alpha)}.
$$

Utilizamos:

$$
c^2=\sqrt{\frac{2\alpha}{\pi}}.
$$

Por tanto:

$$
P(p)
=
\frac{1}{2\pi\hbar\alpha}
\sqrt{\frac{2\alpha}{\pi}}
e^{-(p/\hbar-q)^2/(2\alpha)}.
$$

Simplificando:

$$
\boxed{
P(p)
=
\frac{1}{\sqrt{2\pi}\hbar\sqrt{\alpha}}
\exp\left[
-\frac{(p-\hbar q)^2}{2\alpha\hbar^2}
\right].
}
$$

Esta es una distribución gaussiana de probabilidad en momento.

La comparamos con la distribución normal:

$$
P(p)
=
\frac{1}{\sqrt{2\pi}\sigma_p}
e^{-(p-\mu_p)^2/(2\sigma_p^2)}.
$$

Identificamos:

$$
\boxed{\mu_p=\hbar q}
$$

y:

$$
\boxed{\sigma_p^2=\alpha\hbar^2.}
$$

Es decir, la distribución tiene:

- Media: $\hbar q$.
- Varianza: $\alpha\hbar^2$.
- Desviación estándar: $\hbar\sqrt{\alpha}$.

**Paso 3. Calcular el valor esperado del momento.**

Por definición:

$$
\langle p\rangle
=
\int_{-\infty}^{\infty}pP(p)\,dp.
$$

Tenemos:

$$
\langle p\rangle
=
\int_{-\infty}^{\infty}
p
\frac{1}{\sqrt{2\pi}\hbar\sqrt{\alpha}}
e^{-(p-\hbar q)^2/(2\alpha\hbar^2)}
dp.
$$

Definimos una nueva variable:

$$
u=p-\hbar q.
$$

Por tanto:

$$
p=u+\hbar q.
$$

Sustituimos:

$$
\langle p\rangle
=
\int_{-\infty}^{\infty}
(u+\hbar q)
\frac{1}{\sqrt{2\pi}\hbar\sqrt{\alpha}}
e^{-u^2/(2\alpha\hbar^2)}
du.
$$

Distribuimos:

$$
\langle p\rangle
=
\int_{-\infty}^{\infty}
uP(u)\,du
+
\hbar q
\int_{-\infty}^{\infty}P(u)\,du.
$$

La primera integral es cero porque el integrando es impar.

La segunda integral vale 1 por normalización.

Entonces:

$$
\boxed{
\langle p\rangle=\hbar q.
}
$$

Hemos obtenido el mismo resultado que en el apartado (a).

### Apartado (c). Calcular $\langle\hat p^2\rangle$

Ahora queremos encontrar el valor esperado del cuadrado del momento:

$$
\langle\hat p^2\rangle.
$$

Lo haremos utilizando las dos representaciones.

### Método 1. Representación de coordenadas

Partimos de:

$$
\langle\hat p^2\rangle
=
\int_{-\infty}^{\infty}
\Psi^*(x)\hat p^2\Psi(x)\,dx.
$$

Como:

$$
\hat p=-i\hbar\frac{d}{dx},
$$

entonces:

$$
\hat p^2
=
-\hbar^2\frac{d^2}{dx^2}.
$$

Por tanto:

$$
\langle\hat p^2\rangle
=
-\hbar^2
\int_{-\infty}^{\infty}
\Psi^*(x)\frac{d^2\Psi}{dx^2}dx.
$$

**Paso 1. Calcular la segunda derivada.**

Ya sabemos que:

$$
\Psi'(x)
=
(iq-2\alpha x)\Psi(x).
$$

Derivamos nuevamente:

$$
\Psi''(x)
=
-2\alpha\Psi(x)
+
(iq-2\alpha x)\Psi'(x).
$$

Sustituimos la primera derivada:

$$
\Psi''(x)
=
-2\alpha\Psi(x)
+
(iq-2\alpha x)^2\Psi(x).
$$

Desarrollamos el cuadrado:

$$
(iq-2\alpha x)^2
=
-q^2-4iq\alpha x+4\alpha^2x^2.
$$

Por tanto:

$$
\boxed{
\Psi''(x)
=
\left(
-q^2-4iq\alpha x+4\alpha^2x^2-2\alpha
\right)\Psi(x).
}
$$

**Paso 2. Sustituir en el valor esperado.**

Tenemos:

$$
\begin{aligned}
\langle\hat p^2\rangle
=&-\hbar^2\int_{-\infty}^{\infty}
\Psi^*(x)\\
&\times
\left(
-q^2-4iq\alpha x
+4\alpha^2x^2-2\alpha
\right)
\Psi(x)\,dx.
\end{aligned}
$$

Multiplicamos por el signo negativo:

$$
\begin{aligned}
\langle\hat p^2\rangle
=
\hbar^2\int_{-\infty}^{\infty}
\big(
&q^2+4iq\alpha x\\
&-4\alpha^2x^2+2\alpha
\big)|\Psi(x)|^2dx.
\end{aligned}
$$

Separamos las integrales:

$$
\begin{aligned}
\langle\hat p^2\rangle
=
\hbar^2\bigg[
&q^2\int|\Psi|^2dx\\
&+4iq\alpha\int x|\Psi|^2dx\\
&-4\alpha^2\int x^2|\Psi|^2dx\\
&+2\alpha\int|\Psi|^2dx
\bigg].
\end{aligned}
$$

Ya sabemos que:

$$
\int|\Psi|^2dx=1
$$

y:

$$
\int x|\Psi|^2dx=0.
$$

Nos falta calcular:

$$
\langle x^2\rangle
=
\int x^2|\Psi(x)|^2dx.
$$

Como:

$$
|\Psi(x)|^2
=
\sqrt{\frac{2\alpha}{\pi}}e^{-2\alpha x^2},
$$

utilizamos la integral gaussiana:

$$
\int_{-\infty}^{\infty}
x^2e^{-ax^2}dx
=
\frac{\sqrt{\pi}}{2a^{3/2}}.
$$

Con $a=2\alpha$:

$$
\langle x^2\rangle
=
\sqrt{\frac{2\alpha}{\pi}}
\frac{\sqrt{\pi}}{2(2\alpha)^{3/2}}.
$$

Simplificamos:

$$
\boxed{
\langle x^2\rangle=\frac{1}{4\alpha}.
}
$$

Regresamos al valor esperado del cuadrado del momento:

$$
\langle\hat p^2\rangle
=
\hbar^2
\left[
q^2
-4\alpha^2\left(\frac{1}{4\alpha}\right)
+2\alpha
\right].
$$

Simplificando:

$$
=
\hbar^2[q^2-\alpha+2\alpha].
$$

Finalmente:

$$
\boxed{
\langle\hat p^2\rangle
=
\hbar^2(q^2+\alpha).
}
$$

### Método 2. Representación de momento

En esta representación:

$$
\hat p=p.
$$

Por tanto:

$$
\boxed{
\langle\hat p^2\rangle
=
\int_{-\infty}^{\infty}
p^2P(p)\,dp.
}
$$

Recordemos que:

$$
P(p)
=
\frac{1}{\sqrt{2\pi}\hbar\sqrt{\alpha}}
e^{-(p-\hbar q)^2/(2\alpha\hbar^2)}.
$$

Esta es una distribución gaussiana con media:

$$
\mu_p=\hbar q
$$

y varianza:

$$
\sigma_p^2=\alpha\hbar^2.
$$

Una propiedad de las distribuciones de probabilidad es:

$$
\operatorname{Var}(p)
=
\langle p^2\rangle-\langle p\rangle^2.
$$

Despejamos:

$$
\langle p^2\rangle
=
\operatorname{Var}(p)+\langle p\rangle^2.
$$

Sustituimos:

$$
\langle p^2\rangle
=
\alpha\hbar^2+(\hbar q)^2.
$$

Por tanto:

$$
\boxed{
\langle\hat p^2\rangle
=
\hbar^2(q^2+\alpha).
}
$$

### Comparación de los métodos

Los resultados son:

| Magnitud | Representación de coordenadas | Representación de momento |
|---|---|---|
| $\langle\hat p\rangle$ | $\hbar q$ | $\hbar q$ |
| $\langle\hat p^2\rangle$ | $\hbar^2(q^2+\alpha)$ | $\hbar^2(q^2+\alpha)$ |

Ambos métodos producen exactamente los mismos resultados, como debe suceder porque describen el mismo estado físico.

### Interpretación adicional: incertidumbre en el momento

Podemos utilizar los resultados anteriores para calcular la incertidumbre del momento.

Por definición:

$$
(\Delta p)^2
=
\langle\hat p^2\rangle
-
\langle\hat p\rangle^2.
$$

Sustituimos:

$$
(\Delta p)^2
=
\hbar^2(q^2+\alpha)-(\hbar q)^2.
$$

Por tanto:

$$
\boxed{
\Delta p=\hbar\sqrt{\alpha}.
}
$$

Análogamente:

$$
\langle x\rangle=0,
$$

$$
\langle x^2\rangle=\frac{1}{4\alpha}.
$$

Entonces:

$$
\Delta x=\frac{1}{2\sqrt{\alpha}}.
$$

Multiplicamos las incertidumbres:

$$
\Delta x\Delta p
=
\frac{1}{2\sqrt{\alpha}}\hbar\sqrt{\alpha}.
$$

Finalmente:

$$
\boxed{
\Delta x\Delta p=\frac{\hbar}{2}.
}
$$

El estado gaussiano considerado satura la desigualdad de incertidumbre de Heisenberg:

$$
\Delta x\Delta p\geq\frac{\hbar}{2}.
$$

Es decir, es un estado de mínima incertidumbre.

---

# 3. Conexión general entre los doce ejercicios

La lista no está formada por doce problemas independientes. Existe una secuencia conceptual bastante clara.

## Bloque I. Traslaciones y relaciones de conmutación

1. **Ejercicio 1.** Se estudia cómo interactúan posición y traslación.
2. **Ejercicio 2.** Se obtiene el conmutador fundamental entre posición y momento.
3. **Ejercicio 3.** Se demuestra que las componentes del momento conmutan.
4. **Ejercicio 4.** Se construye el operador de traslación finita mediante una exponencial.
5. **Ejercicio 5.** Se comprueba que el operador transforma correctamente los estados de posición.

## Bloque II. Representaciones de los operadores

6. **Ejercicio 6.** Se deriva la representación diferencial del momento en coordenadas.
7. **Ejercicio 7.** Se estudian los estados generalizados de posición y momento y su relación de Fourier.

## Bloque III. Estados, mediciones y valores esperados

8. **Ejercicio 8.** Se estudian superposiciones de estados propios y probabilidades de medición.
9. **Ejercicio 9.** Se aplican esos conceptos al oscilador armónico.

## Bloque IV. Aplicaciones físicas

10. **Ejercicio 10.** Se aplican las traslaciones a un potencial periódico y a la simetría de los cristales.
11. **Ejercicio 11.** Se resuelve un problema ligado en las dos representaciones.
12. **Ejercicio 12.** Se calculan distribuciones y valores esperados mediante coordenadas y momento.

---

# 4. Fórmulas que conviene dominar para resolver la lista

Estas son las herramientas matemáticas y físicas que aparecen repetidamente.

| Concepto | Relación |
|---|---|
| Conmutador | $[\hat A,\hat B]=\hat A\hat B-\hat B\hat A$ |
| Posición-momento | $[\hat x,\hat p]=i\hbar\hat 1$ |
| Momento en coordenadas | $\hat p=-i\hbar\partial_x$ |
| Posición en momento | $\hat x=i\hbar\partial_p$ |
| Traslación infinitesimal | $\hat T(dx)\simeq\hat 1-i\hat p\,dx/\hbar$ |
| Traslación finita | $\hat T(a)=e^{-i\hat p a/\hbar}$ |
| Fourier directo | $\Phi(p)=\frac{1}{\sqrt{2\pi\hbar}}\int\Psi(x)e^{-ipx/\hbar}dx$ |
| Fourier inverso | $\Psi(x)=\frac{1}{\sqrt{2\pi\hbar}}\int\Phi(p)e^{ipx/\hbar}dp$ |
| Normalización | $\int|\Psi(x)|^2dx=1$ |
| Valor esperado | $\langle A\rangle=\langle\Psi|\hat A|\Psi\rangle$ |
| Probabilidad de un estado propio | $P(E_n)=|c_n|^2$ |
| Incertidumbre | $(\Delta A)^2=\langle A^2\rangle-\langle A\rangle^2$ |

**La idea más importante de toda la lista:** una función de onda en coordenadas y otra en momento no son dos estados distintos, sino dos representaciones del mismo estado cuántico. Por eso, una transformación de Fourier permite pasar de una a otra y los valores esperados de los observables deben coincidir independientemente de la representación utilizada.

Conviene prestar especial atención a los ejercicios 2, 6, 7, 8 y 11: entre ellos construyen buena parte de las herramientas que luego se reutilizan en el resto de la lista.