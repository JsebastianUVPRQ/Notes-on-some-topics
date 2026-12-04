
# 0. PRERREQUISITOS Y CONCEPTOS FUNDAMENTALES


Antes de resolver los ejercicios, conviene establecer algunos conceptos
que aparecen repetidamente. La mayoría de los problemas de esta lista
se apoyan en cuatro ideas:

1. El álgebra de operadores y los conmutadores.
2. Las funciones de operadores y sus representaciones espectrales.
3. La derivación de operadores y las exponenciales de operadores.
4. Los observables, sus valores propios y las bases de estados propios.

--------------------------------------------------
0.1. Operadores y espacio de Hilbert
--------------------------------------------------

En mecánica cuántica, los estados físicos se representan mediante kets
$|\psi\rangle$ pertenecientes a un espacio de Hilbert.

Un espacio de Hilbert es un espacio vectorial complejo dotado de un
producto interno y que, además, es completo respecto a la norma
inducida por dicho producto interno.

Los operadores lineales actúan sobre los estados. Si $\hat A$ es un
operador, entonces:

$$
\hat A|\psi\rangle=|\phi\rangle.
$$

En general, dos operadores no tienen por qué producir el mismo
resultado cuando se aplican en distinto orden. Es decir:

$$
\hat A\hat B|\psi\rangle
\neq
\hat B\hat A|\psi\rangle.
$$

Esta diferencia es particularmente importante en mecánica cuántica,
donde el orden de las operaciones puede tener significado físico.

--------------------------------------------------
0.2. Conmutador
--------------------------------------------------

El conmutador de dos operadores se define como:

$$
[\hat A,\hat B]
=
\hat A\hat B-\hat B\hat A.
$$

Dos operadores conmutan cuando:

$$
[\hat A,\hat B]=\hat 0.
$$

Aquí $\hat 0$ representa el operador nulo.

IMPORTANTE: En el enunciado de varios ejercicios aparece el símbolo
$\emptyset$ para indicar que el conmutador se anula. Interpretaremos
esa notación como $[\hat A,\hat B]=\hat 0$, que es la notación
matemática apropiada.

La conmutatividad permite intercambiar el orden de los operadores:

$$
[\hat A,\hat B]=\hat 0
\quad\Longrightarrow\quad
\hat A\hat B=\hat B\hat A.
$$

Sin embargo, esta propiedad no debe suponerse automáticamente para
operadores arbitrarios.

Una identidad fundamental es:

$$
[\hat A,\hat B\hat C]
=
[\hat A,\hat B]\hat C
+
\hat B[\hat A,\hat C].
$$

Se obtiene directamente:

$$
[\hat A,\hat B\hat C]
=
\hat A\hat B\hat C-\hat B\hat C\hat A.
$$

Sumando y restando $\hat B\hat A\hat C$:

$$
=
\hat A\hat B\hat C
-\hat B\hat A\hat C
+\hat B\hat A\hat C
-\hat B\hat C\hat A.
$$

Agrupando:

$$
=
(\hat A\hat B-\hat B\hat A)\hat C
+
\hat B(\hat A\hat C-\hat C\hat A).
$$

Por tanto:

$$
\boxed{
[\hat A,\hat B\hat C]
=
[\hat A,\hat B]\hat C
+
\hat B[\hat A,\hat C]
}
$$

Esta propiedad se utilizará en los ejercicios 2, 4 y 10.

--------------------------------------------------
0.3. Operadores hermíticos y observables
--------------------------------------------------

Un operador hermítico satisface:

$$
\hat A^\dagger=\hat A.
$$

El símbolo $\dagger$ representa el adjunto del operador.

En mecánica cuántica, los observables físicos se representan mediante
operadores autoadjuntos. En los casos matriciales de dimensión finita,
esto equivale a exigir que la matriz sea hermítica.

Si un operador hermítico tiene un ket propio $|a_i\rangle$, entonces:

$$
\hat A|a_i\rangle=a_i|a_i\rangle.
$$

Sus valores propios son reales:

$$
a_i\in\mathbb R.
$$

Además, bajo las condiciones habituales del teorema espectral, sus
estados propios proporcionan una base ortonormal del espacio.

La relación de ortonormalidad es:

$$
\langle a_i|a_j\rangle=\delta_{ij}.
$$

Aquí $\delta_{ij}$ es la delta de Kronecker:

$$
\delta_{ij}
=
\begin{cases}
1,&i=j,\\
0,&i\neq j.
\end{cases}
$$

Si el conjunto de estados propios es completo, podemos expresar la
identidad como:

$$
\boxed{
\hat I=\sum_i|a_i\rangle\langle a_i|
}
$$

Esta igualdad se conoce como relación de completitud.

--------------------------------------------------
0.4. Representación matricial de un operador
--------------------------------------------------

Dada una base ortonormal $\{|b_i\rangle\}$, los elementos de matriz
de un operador $\hat A$ son:

$$
A_{ij}=\langle b_i|\hat A|b_j\rangle.
$$

La matriz que representa al operador se escribe:

$$
\mathbb A=(A_{ij}).
$$

El primer índice corresponde al bra y el segundo al ket.

En esta representación, la composición de operadores se convierte
en multiplicación matricial:

$$
\widehat{AB}
\longleftrightarrow
\mathbb A\mathbb B.
$$

Por tanto, el conmutador tiene la representación:

$$
[\hat A,\hat B]
\longleftrightarrow
\mathbb A\mathbb B-\mathbb B\mathbb A.
$$

Esto permite trasladar muchos problemas de operadores a problemas
de álgebra matricial.

--------------------------------------------------
0.5. Funciones de operadores
--------------------------------------------------

Si conocemos un operador $\hat A$, podemos construir otros operadores
mediante funciones de $\hat A$.

Por ejemplo:

$$
\hat A^2,\qquad
\hat A^3,\qquad
e^{\hat A},\qquad
\sin(\hat A).
$$

Para un polinomio:

$$
F(x)=f_0+f_1x+f_2x^2+\cdots+f_nx^n,
$$

definimos:

$$
F(\hat A)
=
f_0\hat I
+f_1\hat A
+f_2\hat A^2
+\cdots
+f_n\hat A^n.
$$

La definición se extiende a funciones representables mediante
series de potencias convergentes. Por ejemplo:

$$
e^{\hat A}
=
\sum_{n=0}^{\infty}\frac{\hat A^n}{n!}.
$$

Es decir:

$$
\boxed{
e^{\hat A}
=
\hat I+\hat A+\frac{\hat A^2}{2!}
+\frac{\hat A^3}{3!}+\cdots
}
$$

En dimensión finita, esta serie converge para cualquier matriz
cuadrada $\mathbb A$.

Para operadores de dimensión infinita o no acotados, la definición
requiere mayor cuidado: deben especificarse el dominio del operador
y las condiciones de convergencia o utilizarse el cálculo funcional
del teorema espectral.

--------------------------------------------------
0.6. Representación espectral
--------------------------------------------------

Si $\hat A$ es un observable con espectro discreto y una base completa
de estados propios, tenemos:

$$
\hat A|a_i\rangle=a_i|a_i\rangle.
$$

Podemos escribir:

$$
\boxed{
\hat A=\sum_i a_i|a_i\rangle\langle a_i|
}
$$

Esta expresión permite construir una función de $\hat A$:

$$
\boxed{
F(\hat A)
=
\sum_iF(a_i)|a_i\rangle\langle a_i|
}
$$

La idea es sencilla: cada estado propio de $\hat A$ continúa siendo
estado propio de cualquier función de $\hat A$, y su valor propio
se transforma de $a_i$ a $F(a_i)$.

En particular:

$$
e^{\hat A}
=
\sum_i e^{a_i}|a_i\rangle\langle a_i|.
$$

Esta propiedad será fundamental en los ejercicios 5, 8, 9 y 13.


======================================================================
1. DERIVADA DE UN ELEMENTO DE MATRIZ
======================================================================

ENUNCIADO:

Enuncie las condiciones bajo las cuales es válida la igualdad:

$$
\left\langle b_i\left|
\frac{d\hat A(t)}{dt}
\right|b_j\right\rangle
=
\frac{d}{dt}
\langle b_i|\hat A(t)|b_j\rangle
=
\frac{dA_{ij}(t)}{dt}.
$$

JUSTIFICACIÓN:

1.1. ¿Qué significa cada expresión?

La primera expresión:

$$
\left\langle b_i\left|
\frac{d\hat A(t)}{dt}
\right|b_j\right\rangle
$$

representa el elemento de matriz del operador derivada
$d\hat A(t)/dt$.

La segunda:

$$
\frac{d}{dt}\langle b_i|\hat A(t)|b_j\rangle
$$

representa la derivada temporal del elemento de matriz de
$\hat A(t)$.

La tercera:

$$
\frac{dA_{ij}(t)}{dt}
$$

es simplemente la derivada temporal del elemento matricial
$A_{ij}(t)$, pues por definición:

$$
A_{ij}(t)=\langle b_i|\hat A(t)|b_j\rangle.
$$

1.2. Condición fundamental: base independiente del tiempo

La igualdad propuesta es válida si los estados de la base
$|b_i\rangle$ y $|b_j\rangle$ no dependen explícitamente del tiempo.

Es decir:

$$
\frac{d}{dt}|b_j\rangle=0
$$

y

$$
\frac{d}{dt}\langle b_i|=0.
$$

Bajo esta condición, podemos derivar el elemento de matriz:

$$
\frac{d}{dt}
\langle b_i|\hat A(t)|b_j\rangle.
$$

Aplicando la regla del producto:

$$
=
\left(\frac{d}{dt}\langle b_i|\right)
\hat A(t)|b_j\rangle
+
\langle b_i|
\frac{d\hat A(t)}{dt}
|b_j\rangle
+
\langle b_i|\hat A(t)
\left(\frac{d}{dt}|b_j\rangle\right).
$$

Como los estados de la base son independientes del tiempo, los
primeros y terceros términos desaparecen:

$$
=
\langle b_i|
\frac{d\hat A(t)}{dt}
|b_j\rangle.
$$

Por consiguiente:

$$
\boxed{
\left\langle b_i\left|
\frac{d\hat A(t)}{dt}
\right|b_j\right\rangle
=
\frac{d}{dt}
\langle b_i|\hat A(t)|b_j\rangle
}
$$

Finalmente, por la definición del elemento matricial:

$$
A_{ij}(t)=\langle b_i|\hat A(t)|b_j\rangle,
$$

obtenemos:

$$
\boxed{
\left\langle b_i\left|
\frac{d\hat A(t)}{dt}
\right|b_j\right\rangle
=
\frac{dA_{ij}(t)}{dt}
}
$$

1.3. ¿Qué ocurre si la base depende del tiempo?

En ese caso, la igualdad no es válida en general.

La derivada contiene términos adicionales:

$$
\begin{aligned}
\frac{d}{dt}
\langle b_i(t)|\hat A(t)|b_j(t)\rangle
={}&
\langle\dot b_i(t)|\hat A(t)|b_j(t)\rangle\\
&+
\langle b_i(t)|\dot{\hat A}(t)|b_j(t)\rangle\\
&+
\langle b_i(t)|\hat A(t)|\dot b_j(t)\rangle.
\end{aligned}
$$

Por tanto, para que la igualdad original sea válida basta, en
particular, con que la base sea independiente del tiempo.

También se necesita que los elementos matriciales sean diferenciables
y que las operaciones estén bien definidas. Si se trabaja con
operadores no acotados, los estados involucrados deben pertenecer
a los dominios apropiados.

RESPUESTA FINAL:

La igualdad es válida cuando:

- La base $\{|b_i\rangle\}$ es independiente del tiempo.
- El operador $\hat A(t)$ tiene una derivada bien definida.
- Los elementos matriciales correspondientes existen y son
  diferenciables.
- En el caso de operadores no acotados, se cumplen las condiciones
  de dominio necesarias.

La independencia temporal de la base es la condición esencial.


======================================================================
2. CONMUTACIÓN ENTRE FUNCIONES DE OPERADORES
======================================================================

ENUNCIADO:

Demuestre que si:

$$
[\hat A,\hat B]=\hat 0,
$$

entonces:

$$
[\hat A,F(\hat B)]=\hat 0
$$

y

$$
[\hat B,F(\hat A)]=\hat 0.
$$

Utilice:

$$
F(\hat B)=\sum_n f_n\hat B^n.
$$

Finalmente, demuestre que:

$$
[F(\hat A),G(\hat B)]=\hat 0.
$$

2.1. Idea fundamental

El resultado se basa en una propiedad importante:

Si dos operadores conmutan, entonces cada operador conmuta con
cualquier potencia del otro.

En efecto, si:

$$
[\hat A,\hat B]=\hat 0,
$$

tenemos:

$$
\hat A\hat B=\hat B\hat A.
$$

La pregunta es si esta propiedad continúa siendo válida para:

$$
\hat B^2,\quad \hat B^3,\quad \ldots
$$

La respuesta es afirmativa.

2.2. Demostración de que $[\hat A,\hat B^n]=\hat 0$

Para $n=1$:

$$
[\hat A,\hat B]=\hat 0.
$$

Supongamos ahora que:

$$
[\hat A,\hat B^n]=\hat 0.
$$

Queremos demostrar que:

$$
[\hat A,\hat B^{n+1}]=\hat 0.
$$

Utilizamos la identidad:

$$
[\hat A,\hat B\hat C]
=
[\hat A,\hat B]\hat C
+
\hat B[\hat A,\hat C].
$$

Entonces:

$$
[\hat A,\hat B^{n+1}]
=
[\hat A,\hat B^n\hat B].
$$

Por la identidad anterior:

$$
=
[\hat A,\hat B^n]\hat B
+
\hat B^n[\hat A,\hat B].
$$

Ambos conmutadores son nulos por la hipótesis y el caso inicial:

$$
=
\hat 0\hat B+\hat B^n\hat 0.
$$

Por tanto:

$$
\boxed{
[\hat A,\hat B^n]=\hat 0
}
$$

para todo entero $n\geq 0$.

2.3. Demostración de $[\hat A,F(\hat B)]=\hat 0$

Por definición:

$$
F(\hat B)=\sum_n f_n\hat B^n.
$$

Calculamos el conmutador:

$$
[\hat A,F(\hat B)]
=
\left[\hat A,\sum_n f_n\hat B^n\right].
$$

Como el conmutador es lineal y los coeficientes $f_n$ son
escalares:

$$
=
\sum_n f_n[\hat A,\hat B^n].
$$

Pero acabamos de demostrar que:

$$
[\hat A,\hat B^n]=\hat 0.
$$

Así que:

$$
[\hat A,F(\hat B)]
=
\sum_n f_n\hat 0.
$$

Finalmente:

$$
\boxed{
[\hat A,F(\hat B)]=\hat 0
}
$$

2.4. Demostración de $[\hat B,F(\hat A)]=\hat 0$

El razonamiento es análogo.

Partimos de:

$$
[\hat A,\hat B]=\hat 0.
$$

Por la propiedad antisimétrica del conmutador:

$$
[\hat B,\hat A]=-[\hat A,\hat B]=\hat 0.
$$

Aplicando el resultado anterior:

$$
[\hat B,\hat A^n]=\hat 0.
$$

Como:

$$
F(\hat A)=\sum_n f_n\hat A^n,
$$

obtenemos:

$$
[\hat B,F(\hat A)]
=
\sum_n f_n[\hat B,\hat A^n].
$$

Por tanto:

$$
\boxed{
[\hat B,F(\hat A)]=\hat 0
}
$$

2.5. Demostración de $[F(\hat A),G(\hat B)]=\hat 0$

Escribimos:

$$
F(\hat A)=\sum_n f_n\hat A^n
$$

y

$$
G(\hat B)=\sum_m g_m\hat B^m.
$$

Entonces:

$$
[F(\hat A),G(\hat B)]
=
\left[
\sum_n f_n\hat A^n,
\sum_m g_m\hat B^m
\right].
$$

Usando la linealidad:

$$
=
\sum_n\sum_m
f_ng_m[\hat A^n,\hat B^m].
$$

Como $\hat A$ y $\hat B$ conmutan, también conmutan todas sus
potencias:

$$
[\hat A^n,\hat B^m]=\hat 0.
$$

Por consiguiente:

$$
\boxed{
[F(\hat A),G(\hat B)]=\hat 0
}
$$

Y, evidentemente:

$$
\boxed{
[G(\hat B),F(\hat A)]=\hat 0
}
$$

porque el conmutador de ambos operadores también es nulo.

CONCLUSIÓN:

$$
\boxed{
[\hat A,\hat B]=\hat 0
\Longrightarrow
[F(\hat A),G(\hat B)]=\hat 0
}
$$

El resultado se obtiene directamente para polinomios. Para series
infinitas, además deben cumplirse las condiciones de convergencia
y dominio que permitan definir las funciones de operadores y
manipular sus series.


======================================================================
3. FÓRMULA BAKER-CAMPBELL-HAUSDORFF
======================================================================

ENUNCIADO:

Demuestre que si:

$$
[\hat A,\hat B]\neq\hat 0,
$$

pero:

$$
[\hat A,[\hat A,\hat B]]
=
[\hat B,[\hat A,\hat B]]
=
\hat 0,
$$

entonces:

$$
\boxed{
e^{\hat A}e^{\hat B}
=
e^{\hat A+\hat B}
e^{\frac12[\hat A,\hat B]}
}
$$

3.1. ¿Qué es la fórmula Baker-Campbell-Hausdorff?

En general, para operadores $\hat A$ y $\hat B$ no conmutativos,
no podemos escribir:

$$
e^{\hat A}e^{\hat B}
=
e^{\hat A+\hat B}.
$$

La razón es que las exponenciales contienen potencias de los
operadores, y estas potencias no necesariamente se pueden reorganizar
como si los operadores fueran números.

La fórmula Baker-Campbell-Hausdorff (BCH) permite expresar el producto
de dos exponenciales mediante una sola exponencial:

$$
e^{\hat A}e^{\hat B}
=
e^{\hat C},
$$

donde, formalmente:

$$
\begin{aligned}
\hat C={}&
\hat A+\hat B
+\frac12[\hat A,\hat B]\\
&+\frac1{12}[\hat A,[\hat A,\hat B]]\\
&+\frac1{12}[\hat B,[\hat B,\hat A]]
+\cdots
\end{aligned}
$$

La expresión completa puede contener infinitos conmutadores
anidados.

El ejercicio impone condiciones especiales: los conmutadores
anidados de segundo orden desaparecen. Esto simplifica enormemente
la fórmula.

3.2. Definimos un nuevo operador

Sea:

$$
\hat C=[\hat A,\hat B].
$$

Las hipótesis del ejercicio se convierten en:

$$
[\hat A,\hat C]=\hat 0
$$

y

$$
[\hat B,\hat C]=\hat 0.
$$

Es decir, $\hat C$ conmuta tanto con $\hat A$ como con $\hat B$.

Por la linealidad del conmutador:

$$
[\hat A+\hat B,\hat C]
=
[\hat A,\hat C]+[\hat B,\hat C]
=
\hat 0.
$$

Esta propiedad permitirá separar ciertas exponenciales.

3.3. Introducimos un parámetro auxiliar

Definamos:

$$
P(t)=e^{t\hat A}e^{t\hat B}.
$$

Derivamos respecto a $t$:

$$
\frac{dP(t)}{dt}
=
\hat A e^{t\hat A}e^{t\hat B}
+
e^{t\hat A}\hat B e^{t\hat B}.
$$

Ahora queremos expresar ambos términos como un operador multiplicando
a $P(t)$ por la izquierda.

El primer término ya tiene esa forma:

$$
\hat A e^{t\hat A}e^{t\hat B}
=
\hat A P(t).
$$

Para el segundo, multiplicamos y dividimos por $e^{t\hat A}$:

$$
e^{t\hat A}\hat B e^{t\hat B}
=
\left(e^{t\hat A}\hat B e^{-t\hat A}\right)P(t).
$$

Necesitamos calcular:

$$
e^{t\hat A}\hat B e^{-t\hat A}.
$$

Utilizando la expansión de conjugación de operadores:

$$
e^{t\hat A}\hat B e^{-t\hat A}
=
\hat B+t[\hat A,\hat B]
+\frac{t^2}{2!}[\hat A,[\hat A,\hat B]]
+\cdots
$$

Pero, por hipótesis:

$$
[\hat A,[\hat A,\hat B]]=\hat 0.
$$

Todos los términos posteriores también se anulan. Por tanto:

$$
e^{t\hat A}\hat B e^{-t\hat A}
=
\hat B+t\hat C.
$$

Sustituyendo:

$$
\frac{dP(t)}{dt}
=
\hat A P(t)+(\hat B+t\hat C)P(t).
$$

Así:

$$
\boxed{
\frac{dP(t)}{dt}
=
(\hat A+\hat B+t\hat C)P(t)
}
$$

3.4. Construimos una segunda expresión

Definamos:

$$
Q(t)=
e^{t(\hat A+\hat B)}
e^{\frac{t^2}{2}\hat C}.
$$

Queremos demostrar que $P(t)=Q(t)$.

Como:

$$
[\hat A+\hat B,\hat C]=\hat 0,
$$

los operadores que aparecen en las dos exponenciales conmutan.

Por tanto, podemos derivar utilizando directamente la regla
del producto:

$$
\begin{aligned}
\frac{dQ(t)}{dt}
={}&
(\hat A+\hat B)e^{t(\hat A+\hat B)}
e^{\frac{t^2}{2}\hat C}\\
&+
e^{t(\hat A+\hat B)}
\left(t\hat C\right)e^{\frac{t^2}{2}\hat C}.
\end{aligned}
$$

Puesto que $\hat C$ conmuta con $\hat A+\hat B$, podemos reorganizar
los factores:

$$
\frac{dQ(t)}{dt}
=
(\hat A+\hat B)Q(t)+t\hat C Q(t).
$$

Es decir:

$$
\boxed{
\frac{dQ(t)}{dt}
=
(\hat A+\hat B+t\hat C)Q(t)
}
$$

3.5. Comparamos las dos expresiones

Hemos obtenido:

$$
\frac{dP(t)}{dt}
=
(\hat A+\hat B+t\hat C)P(t)
$$

y:

$$
\frac{dQ(t)}{dt}
=
(\hat A+\hat B+t\hat C)Q(t).
$$

Además, en $t=0$:

$$
P(0)=e^{0}e^{0}=\hat I
$$

y

$$
Q(0)=e^{0}e^{0}=\hat I.
$$

Ambas funciones satisfacen la misma ecuación diferencial y la
misma condición inicial. Por unicidad de la solución:

$$
P(t)=Q(t).
$$

Finalmente, evaluamos en $t=1$:

$$
e^{\hat A}e^{\hat B}
=
e^{\hat A+\hat B}
e^{\frac12\hat C}.
$$

Recordando que $\hat C=[\hat A,\hat B]$:

$$
\boxed{
e^{\hat A}e^{\hat B}
=
e^{\hat A+\hat B}
e^{\frac12[\hat A,\hat B]}
}
$$

DEMOSTRACIÓN COMPLETADA.


======================================================================
4. CONMUTADOR ENTRE EL MOMENTO Y UNA FUNCIÓN DE LA POSICIÓN
======================================================================

ENUNCIADO:

Demuestre que:

$$
\boxed{
[\hat p,f(\hat q)]
=
-i\hbar f'(\hat q)
}
$$

4.1. Prerrequisitos físicos y matemáticos

En mecánica cuántica, la posición y el momento son operadores
fundamentales.

Su relación de conmutación canónica es:

$$
\boxed{
[\hat q,\hat p]=i\hbar\hat I
}
$$

Equivalentemente:

$$
\boxed{
[\hat p,\hat q]=-i\hbar\hat I
}
$$

Esta relación expresa que posición y momento no son observables
compatibles en general.

En la representación de posición:

$$
\hat q\psi(q)=q\psi(q)
$$

y

$$
\hat p\psi(q)
=
-i\hbar\frac{d\psi(q)}{dq}.
$$

Por tanto, $\hat q$ actúa multiplicando por $q$, mientras que
$\hat p$ actúa como un operador diferencial.

4.2. Demostración para potencias de $\hat q$

Comencemos con:

$$
[\hat p,\hat q]=-i\hbar\hat I.
$$

Queremos calcular:

$$
[\hat p,\hat q^n].
$$

Utilizamos la identidad del conmutador:

$$
[\hat A,\hat B\hat C]
=
[\hat A,\hat B]\hat C
+
\hat B[\hat A,\hat C].
$$

Para $n=2$:

$$
[\hat p,\hat q^2]
=
[\hat p,\hat q]\hat q
+
\hat q[\hat p,\hat q].
$$

Sustituyendo:

$$
=
-i\hbar\hat q-i\hbar\hat q.
$$

Por tanto:

$$
[\hat p,\hat q^2]
=
-2i\hbar\hat q.
$$

Para $n=3$:

$$
[\hat p,\hat q^3]
=
[\hat p,\hat q^2]\hat q
+
\hat q^2[\hat p,\hat q].
$$

Entonces:

$$
=
-2i\hbar\hat q^2-i\hbar\hat q^2.
$$

Obtenemos:

$$
[\hat p,\hat q^3]
=
-3i\hbar\hat q^2.
$$

Se observa el patrón:

$$
[\hat p,\hat q^n]
=
-ni\hbar\hat q^{n-1}.
$$

Podemos demostrarlo por inducción.

Supongamos que:

$$
[\hat p,\hat q^n]
=
-ni\hbar\hat q^{n-1}.
$$

Entonces:

$$
\begin{aligned}
[\hat p,\hat q^{n+1}]
&=
[\hat p,\hat q^n]\hat q
+\hat q^n[\hat p,\hat q]\\
&=
-ni\hbar\hat q^n-i\hbar\hat q^n\\
&=
-(n+1)i\hbar\hat q^n.
\end{aligned}
$$

Por tanto:

$$
\boxed{
[\hat p,\hat q^n]
=
-i\hbar n\hat q^{n-1}
}
$$

4.3. Extendemos el resultado a funciones polinomiales

Sea:

$$
f(\hat q)
=
\sum_{n=0}^{N}f_n\hat q^n.
$$

Calculamos:

$$
[\hat p,f(\hat q)]
=
\left[
\hat p,\sum_{n=0}^{N}f_n\hat q^n
\right].
$$

Por linealidad:

$$
=
\sum_{n=0}^{N}f_n[\hat p,\hat q^n].
$$

Sustituimos el resultado anterior:

$$
=
-i\hbar
\sum_{n=1}^{N}nf_n\hat q^{n-1}.
$$

Pero la derivada de $f(\hat q)$ es:

$$
f'(\hat q)
=
\sum_{n=1}^{N}nf_n\hat q^{n-1}.
$$

Por consiguiente:

$$
\boxed{
[\hat p,f(\hat q)]
=
-i\hbar f'(\hat q)
}
$$

4.4. Interpretación mediante la representación de posición

También podemos verificar el resultado actuando sobre una función
de onda arbitraria $\psi(q)$.

Por definición:

$$
[\hat p,f(\hat q)]\psi(q)
=
\hat p f(\hat q)\psi(q)
-
f(\hat q)\hat p\psi(q).
$$

Usando la representación diferencial:

$$
=
-i\hbar\frac{d}{dq}[f(q)\psi(q)]
+
i\hbar f(q)\frac{d\psi(q)}{dq}.
$$

Aplicamos la regla del producto:

$$
=
-i\hbar
\left[
f'(q)\psi(q)+f(q)\psi'(q)
\right]
+i\hbar f(q)\psi'(q).
$$

Los términos que contienen $\psi'(q)$ se cancelan:

$$
=
-i\hbar f'(q)\psi(q).
$$

Por tanto:

$$
[\hat p,f(\hat q)]\psi(q)
=
-i\hbar f'(\hat q)\psi(q).
$$

Como la igualdad vale sobre los estados del dominio común apropiado:

$$
\boxed{
[\hat p,f(\hat q)]
=
-i\hbar f'(\hat q)
}
$$

El resultado vale para polinomios y se extiende a funciones
suficientemente regulares para las cuales el cálculo funcional y
los dominios involucrados estén bien definidos.


======================================================================
5. REPRESENTACIÓN MATRICIAL DE LA EXPONENCIAL DE UN OPERADOR
======================================================================

ENUNCIADO:

Suponga que el espectro de $\hat A$ es discreto. Muestre que la
representación matricial de:

$$
F(\hat A)=e^{\hat A}
$$

en la base de kets propios de $\hat A$ se puede expresar como:

$$
\mathbb I+\mathbb A
+\frac{1}{2!}\mathbb A^2+\cdots
$$

y obtenga la matriz resultante.

5.1. Concepto fundamental: base de estados propios

Como $\hat A$ tiene espectro discreto, podemos considerar sus estados
propios:

$$
\hat A|a_n\rangle=a_n|a_n\rangle.
$$

Supongamos que estos estados forman una base ortonormal completa:

$$
\langle a_m|a_n\rangle=\delta_{mn}.
$$

Queremos representar a $\hat A$ y a $e^{\hat A}$ utilizando esta
misma base.

5.2. Matriz de $\hat A$ en su propia base

Los elementos matriciales son:

$$
A_{mn}
=
\langle a_m|\hat A|a_n\rangle.
$$

Como:

$$
\hat A|a_n\rangle=a_n|a_n\rangle,
$$

entonces:

$$
A_{mn}
=
a_n\langle a_m|a_n\rangle.
$$

Usando la ortonormalidad:

$$
\boxed{
A_{mn}=a_n\delta_{mn}
}
$$

Por tanto, la representación matricial de $\hat A$ es diagonal:

$$
\mathbb A=
\begin{pmatrix}
a_1&0&0&\cdots\\
0&a_2&0&\cdots\\
0&0&a_3&\cdots\\
\vdots&\vdots&\vdots&\ddots
\end{pmatrix}.
$$

5.3. Potencias de la matriz

La matriz identidad es:

$$
\mathbb I=
\begin{pmatrix}
1&0&0&\cdots\\
0&1&0&\cdots\\
0&0&1&\cdots\\
\vdots&\vdots&\vdots&\ddots
\end{pmatrix}.
$$

Como $\mathbb A$ es diagonal, sus potencias también son diagonales:

$$
\mathbb A^2=
\begin{pmatrix}
a_1^2&0&0&\cdots\\
0&a_2^2&0&\cdots\\
0&0&a_3^2&\cdots\\
\vdots&\vdots&\vdots&\ddots
\end{pmatrix}.
$$

De manera general:

$$
\mathbb A^n=
\begin{pmatrix}
a_1^n&0&0&\cdots\\
0&a_2^n&0&\cdots\\
0&0&a_3^n&\cdots\\
\vdots&\vdots&\vdots&\ddots
\end{pmatrix}.
$$

5.4. Desarrollamos la exponencial

Por definición:

$$
e^{\hat A}
=
\hat I+\hat A+\frac{\hat A^2}{2!}
+\frac{\hat A^3}{3!}+\cdots
$$

La representación matricial conserva las sumas y los productos:

$$
e^{\mathbb A}
=
\mathbb I+\mathbb A
+\frac{\mathbb A^2}{2!}
+\frac{\mathbb A^3}{3!}
+\cdots
$$

Sustituyendo las matrices diagonales:

$$
\begin{aligned}
e^{\mathbb A}
={}&
\begin{pmatrix}
1&0&\cdots\\
0&1&\cdots\\
\vdots&\vdots&\ddots
\end{pmatrix}
+
\begin{pmatrix}
a_1&0&\cdots\\
0&a_2&\cdots\\
\vdots&\vdots&\ddots
\end{pmatrix}\\
&+
\frac{1}{2!}
\begin{pmatrix}
a_1^2&0&\cdots\\
0&a_2^2&\cdots\\
\vdots&\vdots&\ddots
\end{pmatrix}
+\cdots
\end{aligned}
$$

Las entradas diagonales son las correspondientes series
exponenciales:

$$
e^{\mathbb A}
=
\begin{pmatrix}
1+a_1+\dfrac{a_1^2}{2!}+\cdots&0&\cdots\\
0&1+a_2+\dfrac{a_2^2}{2!}+\cdots&\cdots\\
\vdots&\vdots&\ddots
\end{pmatrix}.
$$

Recordando que:

$$
e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!},
$$

obtenemos:

$$
\boxed{
e^{\mathbb A}
=
\begin{pmatrix}
e^{a_1}&0&0&\cdots\\
0&e^{a_2}&0&\cdots\\
0&0&e^{a_3}&\cdots\\
\vdots&\vdots&\vdots&\ddots
\end{pmatrix}
}
$$

5.5. Interpretación espectral

El resultado también se obtiene directamente de:

$$
\hat A=\sum_n a_n|a_n\rangle\langle a_n|.
$$

Aplicando la función exponencial:

$$
\boxed{
e^{\hat A}
=
\sum_n e^{a_n}|a_n\rangle\langle a_n|
}
$$

La exponencial de un operador diagonal consiste simplemente en
aplicar la función exponencial a cada uno de sus valores propios.

RESPUESTA FINAL:

$$
\boxed{
\mathbb{e^{\mathbb A}}
=
\operatorname{diag}(e^{a_1},e^{a_2},e^{a_3},\ldots)
}
$$

La expresión matricial anterior presupone que la base de estados
propios es completa. Si existen valores propios degenerados, estos
aparecen repetidos en la diagonal.


======================================================================
6. DERIVADA TOTAL DE UN PRODUCTO DE EXPONENCIALES
======================================================================

ENUNCIADO:

Calcule:

$$
\frac{d}{dt}
\left(e^{\hat A t}e^{\hat B t}\right).
$$

¿Qué condiciones deben cumplirse para que dicha derivada sea igual a:

$$
(\hat A+\hat B)e^{\hat A t}e^{\hat B t}?
$$

6.1. Prerrequisitos

Para un operador $\hat A$ independiente del tiempo:

$$
\frac{d}{dt}e^{\hat A t}
=
\hat A e^{\hat A t}
=
e^{\hat A t}\hat A.
$$

Esta igualdad se puede obtener derivando su serie:

$$
e^{\hat A t}
=
\sum_{n=0}^{\infty}
\frac{\hat A^n t^n}{n!}.
$$

Derivando término a término:

$$
\frac{d}{dt}e^{\hat A t}
=
\sum_{n=1}^{\infty}
\frac{\hat A^n t^{n-1}}{(n-1)!}.
$$

Sacando $\hat A$:

$$
=
\hat A
\sum_{n=1}^{\infty}
\frac{\hat A^{n-1}t^{n-1}}{(n-1)!}.
$$

Por tanto:

$$
\boxed{
\frac{d}{dt}e^{\hat A t}
=
\hat A e^{\hat A t}
}
$$

6.2. Derivación del producto

Definimos:

$$
P(t)=e^{\hat A t}e^{\hat B t}.
$$

Aplicamos la regla del producto:

$$
\frac{dP(t)}{dt}
=
\frac{d}{dt}e^{\hat A t}\,e^{\hat B t}
+
e^{\hat A t}\frac{d}{dt}e^{\hat B t}.
$$

Utilizando la propiedad de las exponenciales:

$$
=
\hat A e^{\hat A t}e^{\hat B t}
+
e^{\hat A t}\hat B e^{\hat B t}.
$$

Por tanto:

$$
\boxed{
\frac{d}{dt}
\left(e^{\hat A t}e^{\hat B t}\right)
=
\hat A e^{\hat A t}e^{\hat B t}
+
e^{\hat A t}\hat B e^{\hat B t}
}
$$

6.3. ¿Cuándo podemos obtener la expresión propuesta?

Queremos que:

$$
\frac{dP(t)}{dt}
=
(\hat A+\hat B)P(t).
$$

Es decir:

$$
\hat A e^{\hat A t}e^{\hat B t}
+
e^{\hat A t}\hat B e^{\hat B t}
=
(\hat A+\hat B)e^{\hat A t}e^{\hat B t}.
$$

El término con $\hat A$ ya coincide en ambos lados.

Por tanto, necesitamos:

$$
e^{\hat A t}\hat B e^{\hat B t}
=
\hat B e^{\hat A t}e^{\hat B t}.
$$

Multiplicamos por $e^{-\hat B t}$ a la derecha:

$$
e^{\hat A t}\hat B
=
\hat B e^{\hat A t}.
$$

Equivalente a:

$$
\boxed{
[e^{\hat A t},\hat B]=\hat 0
}
$$

Si queremos que esto sea cierto para todo $t$, una condición
suficiente y, para operadores acotados o en el contexto analítico
habitual, necesaria es:

$$
\boxed{
[\hat A,\hat B]=\hat 0
}
$$

En efecto, si $\hat A$ y $\hat B$ conmutan, entonces también conmuta
con $\hat B$ toda potencia de $\hat A$:

$$
[\hat A^n,\hat B]=\hat 0.
$$

Por tanto:

$$
[e^{\hat A t},\hat B]
=
\left[
\sum_{n=0}^{\infty}
\frac{\hat A^n t^n}{n!},
\hat B
\right]
=
\hat 0.
$$

Y finalmente:

$$
\boxed{
\frac{d}{dt}
\left(e^{\hat A t}e^{\hat B t}\right)
=
(\hat A+\hat B)e^{\hat A t}e^{\hat B t}
}
$$

si:

$$
\boxed{
[\hat A,\hat B]=\hat 0.
}
$$

OBSERVACIÓN:

La conclusión supone que $\hat A$ y $\hat B$ son independientes
del tiempo.

Si únicamente se exige la igualdad en un instante particular,
la condición exacta es $[e^{\hat A t},\hat B]=\hat 0$ en ese
instante. La conmutatividad $[\hat A,\hat B]=\hat 0$ garantiza
la igualdad para todo $t$.


======================================================================
7. SUMA, PRODUCTO Y COMPOSICIÓN DE FUNCIONES DE UN OPERADOR
======================================================================

ENUNCIADO:

Para el caso de funciones polinomiales, demuestre que:

1. La suma de dos funciones de un operador es otra función del
   mismo operador.
2. El producto de dos funciones de un operador es otra función
   del mismo operador.
3. Una función de una función de un operador también es una
   función de dicho operador.

7.1. Idea fundamental

Una función polinomial de un operador $\hat A$ es una expresión
construida mediante potencias de ese mismo operador:

$$
F(\hat A)=f_0\hat I+f_1\hat A+\cdots+f_n\hat A^n.
$$

Queremos demostrar que las operaciones algebraicas habituales no
nos sacan de esta clase de expresiones.

7.2. Suma de dos funciones de un operador

Sean:

$$
F(\hat A)=\sum_{n=0}^{N}f_n\hat A^n
$$

y:

$$
G(\hat A)=\sum_{n=0}^{M}g_n\hat A^n.
$$

Entonces:

$$
F(\hat A)+G(\hat A)
=
\sum_{n=0}^{N}f_n\hat A^n
+
\sum_{n=0}^{M}g_n\hat A^n.
$$

Podemos reagrupar los términos con igual potencia:

$$
=
\sum_{n=0}^{\max(N,M)}
(f_n+g_n)\hat A^n,
$$

entendiendo que los coeficientes que no aparecen en uno de los
polinomios son cero.

Definamos:

$$
H(x)=F(x)+G(x).
$$

Entonces:

$$
\boxed{
F(\hat A)+G(\hat A)=H(\hat A)
}
$$

La suma es otra función polinomial de $\hat A$.

7.3. Producto de dos funciones de un operador

Ahora consideremos:

$$
F(\hat A)G(\hat A).
$$

Sustituyendo las definiciones:

$$
=
\left(\sum_{n=0}^{N}f_n\hat A^n\right)
\left(\sum_{m=0}^{M}g_m\hat A^m\right).
$$

Distribuyendo:

$$
=
\sum_{n=0}^{N}\sum_{m=0}^{M}
f_ng_m\hat A^n\hat A^m.
$$

Como las potencias corresponden al mismo operador:

$$
\hat A^n\hat A^m=\hat A^{n+m}.
$$

Entonces:

$$
=
\sum_{n=0}^{N}\sum_{m=0}^{M}
f_ng_m\hat A^{n+m}.
$$

Agrupamos términos que contienen la misma potencia:

$$
=
\sum_{k=0}^{N+M}
\left(
\sum_{n+m=k}f_ng_m
\right)\hat A^k.
$$

Definimos los nuevos coeficientes:

$$
h_k=\sum_{n+m=k}f_ng_m.
$$

Así:

$$
H(x)=F(x)G(x)
=
\sum_{k=0}^{N+M}h_kx^k.
$$

Por tanto:

$$
\boxed{
F(\hat A)G(\hat A)=H(\hat A)
}
$$

El producto también es una función polinomial del operador.

Es importante observar que aquí ambos factores son funciones del
mismo operador. Por eso las potencias se pueden combinar sin
problemas.

7.4. Composición de funciones de un operador

Consideremos ahora una función polinomial:

$$
G(x)=g_0+g_1x+\cdots+g_mx^m.
$$

Sea:

$$
F(\hat A)=f_0\hat I+f_1\hat A+\cdots+f_n\hat A^n.
$$

Queremos calcular:

$$
G(F(\hat A)).
$$

Por definición:

$$
G(F(\hat A))
=
g_0\hat I
+g_1F(\hat A)
+g_2[F(\hat A)]^2
+\cdots
+g_m[F(\hat A)]^m.
$$

Cada potencia de $F(\hat A)$ es, por el resultado anterior, otro
polinomio en $\hat A$.

Por ejemplo:

$$
[F(\hat A)]^2
$$

se obtiene multiplicando dos polinomios en $\hat A$, por lo que
también será un polinomio en $\hat A$.

Lo mismo ocurre con:

$$
[F(\hat A)]^3,\quad
[F(\hat A)]^4,\quad \ldots
$$

En consecuencia, la suma de todos esos términos también será un
polinomio en $\hat A$.

Existe entonces un polinomio $H$ tal que:

$$
\boxed{
G(F(\hat A))=H(\hat A)
}
$$

7.5. Ejemplo ilustrativo

Consideremos:

$$
F(\hat A)=\hat A^2+2\hat A
$$

y:

$$
G(x)=x^2+3x+1.
$$

Entonces:

$$
G(F(\hat A))
=
[F(\hat A)]^2+3F(\hat A)+\hat I.
$$

Sustituimos:

$$
=
(\hat A^2+2\hat A)^2
+3(\hat A^2+2\hat A)+\hat I.
$$

Desarrollando:

$$
=
\hat A^4+4\hat A^3+4\hat A^2
+3\hat A^2+6\hat A+\hat I.
$$

Finalmente:

$$
\boxed{
G(F(\hat A))
=
\hat A^4+4\hat A^3+7\hat A^2+6\hat A+\hat I
}
$$

Es claramente otro polinomio en $\hat A$.

CONCLUSIÓN:

Las funciones polinomiales de un mismo operador son cerradas bajo:

- Suma.
- Producto.
- Composición polinomial.

Esto significa que las operaciones anteriores siempre producen
otro polinomio del mismo operador.


======================================================================
8. ADJUNTO DE UNA FUNCIÓN DE UN OBSERVABLE
======================================================================

ENUNCIADO:

Demuestre que si $\hat A$ es un observable, entonces:

$$
(F(a'))^*=F^*(a')
$$

y:

$$
(F(\hat A))^\dagger=F^*(\hat A).
$$

Si adicionalmente:

$$
\hat F=F(\hat A)
$$

es hermítico, demuestre que:

$$
F^*(\hat A)=F(\hat A).
$$

8.1. Prerrequisitos

Un observable $\hat A$ es autoadjunto:

$$
\hat A^\dagger=\hat A.
$$

Sus valores propios son reales:

$$
a'\in\mathbb R.
$$

Consideremos una función polinomial:

$$
F(x)=\sum_{n=0}^{N}c_nx^n.
$$

Definimos su función conjugada mediante:

$$
\boxed{
F^*(x)=\sum_{n=0}^{N}c_n^*x^n
}
$$

Es decir, la conjugación compleja actúa sobre los coeficientes
de la función.

8.2. Demostración de $(F(a'))^*=F^*(a')$

Partimos de:

$$
F(a')=\sum_{n=0}^{N}c_n(a')^n.
$$

Tomamos el complejo conjugado:

$$
(F(a'))^*
=
\left(
\sum_{n=0}^{N}c_n(a')^n
\right)^*.
$$

Aplicando la conjugación término a término:

$$
=
\sum_{n=0}^{N}c_n^*((a')^n)^*.
$$

Como los valores propios de un observable son reales:

$$
(a')^*=a',
$$

por tanto:

$$
((a')^n)^*=(a')^n.
$$

Obtenemos:

$$
(F(a'))^*
=
\sum_{n=0}^{N}c_n^*(a')^n.
$$

Pero esta es precisamente la definición de $F^*(a')$:

$$
\boxed{
(F(a'))^*=F^*(a')
}
$$

La realidad de $a'$ es esencial para esta igualdad.

8.3. Demostración de $(F(\hat A))^\dagger=F^*(\hat A)$

Partimos de:

$$
F(\hat A)
=
\sum_{n=0}^{N}c_n\hat A^n.
$$

Tomamos el adjunto:

$$
(F(\hat A))^\dagger
=
\left(
\sum_{n=0}^{N}c_n\hat A^n
\right)^\dagger.
$$

Utilizando las propiedades del adjunto:

$$
=
\sum_{n=0}^{N}c_n^*(\hat A^n)^\dagger.
$$

Una propiedad fundamental es:

$$
(\hat A^n)^\dagger=(\hat A^\dagger)^n.
$$

Como $\hat A$ es hermítico:

$$
\hat A^\dagger=\hat A.
$$

Entonces:

$$
(\hat A^n)^\dagger=\hat A^n.
$$

Sustituyendo:

$$
(F(\hat A))^\dagger
=
\sum_{n=0}^{N}c_n^*\hat A^n.
$$

Por definición:

$$
F^*(\hat A)=\sum_{n=0}^{N}c_n^*\hat A^n.
$$

Por tanto:

$$
\boxed{
(F(\hat A))^\dagger=F^*(\hat A)
}
$$

8.4. Si $F(\hat A)$ es hermítico

Supongamos ahora que:

$$
\hat F=F(\hat A)
$$

es hermítico.

Por definición:

$$
\hat F^\dagger=\hat F.
$$

Pero, según lo demostrado:

$$
(F(\hat A))^\dagger=F^*(\hat A).
$$

Por tanto:

$$
F^*(\hat A)=F(\hat A).
$$

La igualdad que debíamos demostrar es:

$$
\boxed{
F^*(\hat A)=F(\hat A)
}
$$

8.5. Interpretación

Si $F$ tiene coeficientes reales, entonces:

$$
F^*(x)=F(x).
$$

Por tanto, si $\hat A$ es hermítico, cualquier polinomio de
coeficientes reales en $\hat A$ también es hermítico:

$$
F(\hat A)^\dagger=F(\hat A).
$$

Por ejemplo:

$$
F(\hat A)=3\hat A^2-2\hat A+\hat I
$$

es hermítico porque todos sus coeficientes son reales.

En cambio:

$$
F(\hat A)=i\hat A
$$

no es hermítico en general, pues:

$$
(i\hat A)^\dagger=-i\hat A.
$$


======================================================================
9. CONJUNTOS COMPLETOS DE OBSERVABLES QUE CONMUTAN
======================================================================

ENUNCIADO:

Sea $\{\hat A,\hat B\}$ un CCOC y:

$$
F(\hat A)=c\hat A^2.
$$

Demuestre que:

$$
\{F(\hat A),\hat A,\hat B\}
$$

es también un CCOC, pero que, en general:

$$
\{F(\hat A),\hat A\}
$$

o:

$$
\{F(\hat A),\hat B\}
$$

no necesariamente definen un CCOC.

¿Bajo qué condiciones podrían ser cada uno un CCOC?

9.1. ¿Qué es un CCOC?

CCOC significa conjunto completo de observables que conmutan.

Un conjunto de observables:

$$
\{\hat A,\hat B\}
$$

es un CCOC cuando cumple dos propiedades:

1. Los operadores conmutan entre sí:

$$
[\hat A,\hat B]=\hat 0.
$$

2. Sus valores propios conjuntos identifican completamente los
   estados del sistema.

En otras palabras, si:

$$
\hat A|a,b\rangle=a|a,b\rangle
$$

y:

$$
\hat B|a,b\rangle=b|a,b\rangle,
$$

el par de valores propios $(a,b)$ debe permitir identificar
unívocamente el estado común, salvo una fase global.

La segunda condición es la que distingue un conjunto meramente
conmutativo de uno completo.

9.2. Representación de los estados comunes

Como $\hat A$ y $\hat B$ conmutan, podemos utilizar una base común:

$$
|a,b\rangle.
$$

Estos estados satisfacen:

$$
\hat A|a,b\rangle=a|a,b\rangle
$$

y:

$$
\hat B|a,b\rangle=b|a,b\rangle.
$$

Como el conjunto es completo, cada par $(a,b)$ identifica un estado
común.

9.3. Demostración de que
$\{F(\hat A),\hat A,\hat B\}$ es un CCOC

Tenemos:

$$
F(\hat A)=c\hat A^2.
$$

Como $F(\hat A)$ es una función de $\hat A$:

$$
[F(\hat A),\hat A]=\hat 0.
$$

Además, como $\hat A$ y $\hat B$ conmutan, por el ejercicio 2:

$$
[F(\hat A),\hat B]=\hat 0.
$$

Y por hipótesis:

$$
[\hat A,\hat B]=\hat 0.
$$

Por tanto, los tres operadores conmutan entre sí.

Ahora observemos que el conjunto original:

$$
\{\hat A,\hat B\}
$$

ya es completo.

El nuevo conjunto contiene ambos operadores y, además, incluye
una función de $\hat A$.

Agregar un operador que es función de otro operador del conjunto
no elimina ninguna información que ya estuviera disponible.

En consecuencia, los valores propios de $\hat A$ y $\hat B$ siguen
identificando por completo los estados comunes.

Por tanto:

$$
\boxed{
\{F(\hat A),\hat A,\hat B\}
\text{ es un CCOC}
}
$$

Estamos suponiendo que $c$ es real si se exige que $F(\hat A)$
también sea un observable. La conclusión de completitud se mantiene
incluso si $c=0$, aunque en ese caso el operador añadido es
simplemente el operador nulo.

9.4. ¿Por qué $\{F(\hat A),\hat A\}$ no necesariamente es un CCOC?

Recordemos que:

$$
F(\hat A)=c\hat A^2.
$$

Si un estado es propio de $\hat A$:

$$
\hat A|a\rangle=a|a\rangle,
$$

entonces:

$$
F(\hat A)|a\rangle
=
c\hat A^2|a\rangle.
$$

Aplicamos el operador dos veces:

$$
\hat A^2|a\rangle=a^2|a\rangle.
$$

Por tanto:

$$
F(\hat A)|a\rangle=ca^2|a\rangle.
$$

Los valores propios del conjunto son:

$$
(a,ca^2).
$$

Pero el segundo valor propio no contiene información independiente
del primero.

En particular, si consideramos los valores propios:

$$
a=+2
$$

y:

$$
a=-2,
$$

obtenemos:

$$
ca^2=4c
$$

en ambos casos.

Es decir, $F(\hat A)$ no distingue entre $+2$ y $-2$.

Sin embargo, el operador $\hat A$ sí los distingue, porque sus
valores propios son diferentes.

La inclusión de $\hat A$ resuelve esa ambigüedad de signo, pero
no resuelve degeneraciones que ya existieran en los estados propios
de $\hat A$.

Por tanto, agregar $F(\hat A)$ a $\hat A$ no aumenta la información
disponible.

¿Cuándo podría ser un CCOC?

El conjunto:

$$
\{F(\hat A),\hat A\}
$$

será completo si $\hat A$ por sí solo ya identifica completamente
los estados del sistema.

Esto ocurre, por ejemplo, si $\hat A$ tiene un espectro no
degenerado y sus estados propios forman una base completa.

Así:

$$
\boxed{
\{F(\hat A),\hat A\}
\text{ es un CCOC si y solo si }
\hat A\text{ por sí solo es completo}
}
$$

Aquí estamos utilizando la definición de completitud basada en
la identificación unívoca de los estados propios.

9.5. ¿Por qué $\{F(\hat A),\hat B\}$ no necesariamente es un CCOC?

Consideremos de nuevo los estados comunes:

$$
|a,b\rangle.
$$

Para el operador $\hat A$:

$$
\hat A|a,b\rangle=a|a,b\rangle.
$$

Para $\hat B$:

$$
\hat B|a,b\rangle=b|a,b\rangle.
$$

Y para $F(\hat A)$:

$$
F(\hat A)|a,b\rangle=ca^2|a,b\rangle.
$$

Por tanto, el nuevo conjunto etiqueta los estados mediante:

$$
(ca^2,b).
$$

El problema aparece cuando dos estados diferentes tienen los
mismos nuevos valores propios.

Por ejemplo, consideremos dos estados:

$$
|+a,b\rangle
$$

y:

$$
|-a,b\rangle.
$$

Para el conjunto original, los valores propios son:

$$
(a,b)
$$

y:

$$
(-a,b).
$$

Son diferentes, por lo que el CCOC original puede distinguirlos.

Pero para el nuevo conjunto:

$$
F(+a)=ca^2
$$

y:

$$
F(-a)=c(-a)^2=ca^2.
$$

Los dos estados quedan identificados mediante el mismo par:

$$
(ca^2,b).
$$

Por tanto, el nuevo conjunto no puede distinguirlos.

¿Cuándo podría ser un CCOC?

El conjunto:

$$
\{F(\hat A),\hat B\}
$$

será completo si los pares:

$$
(ca^2,b)
$$

identifican unívocamente todos los estados comunes.

Si $c\neq 0$, esto equivale a exigir que no existan dos estados
comunes distintos con los mismos valores de $b$ y de $a^2$.

En particular, debe evitarse que existan simultáneamente los estados:

$$
|+a,b\rangle
$$

y:

$$
|-a,b\rangle
$$

para algún $a\neq 0$.

Si $\hat B$ distingue esos estados mediante valores propios
diferentes, la ambigüedad desaparece.

Por ejemplo, si los estados son:

$$
|+a,b_1\rangle
$$

y:

$$
|-a,b_2\rangle,
$$

con:

$$
b_1\neq b_2,
$$

entonces los pares $(ca^2,b_1)$ y $(ca^2,b_2)$ son diferentes.

Así, $\hat B$ puede aportar la información que se pierde al
reemplazar $\hat A$ por $\hat A^2$.

El caso especial $c=0$ merece una mención: entonces $F(\hat A)=0$
y el conjunto se reduce, en términos de información, a $\{\hat B\}$.
Solo será completo si $\hat B$ por sí solo identifica todos los
estados.

RESPUESTA FINAL:

$$
\boxed{
\{F(\hat A),\hat A,\hat B\}
\text{ siempre conserva la completitud de }
\{\hat A,\hat B\}
}
$$

Mientras que:

$$
\boxed{
\{F(\hat A),\hat A\}
\text{ es completo si }\hat A\text{ ya es completo}
}
$$

Y:

$$
\boxed{
\{F(\hat A),\hat B\}
\text{ es completo si }(ca^2,b)
\text{ distingue todos los estados}
}
$$

La diferencia entre ambos casos se encuentra en la pérdida de
información que produce la transformación $a\mapsto ca^2$.

Esta transformación no es inyectiva cuando el espectro contiene
valores propios positivos y negativos de igual magnitud.


======================================================================
10. IDENTIDAD DE CONJUGACIÓN DE OPERADORES
======================================================================

ENUNCIADO:

Pruebe que:

$$
e^{x\hat A}\hat B e^{-x\hat A}
=
\hat B+[\hat A,\hat B]x
+[\hat A,[\hat A,\hat B]]\frac{x^2}{2}
+\cdots
$$

10.1. Idea fundamental

La expresión:

$$
e^{x\hat A}\hat B e^{-x\hat A}
$$

representa una transformación del operador $\hat B$ mediante
conjugación con la exponencial de $\hat A$.

La identidad que queremos demostrar se conoce como lema de
Hadamard.

La idea consiste en desarrollar el lado izquierdo como una serie
de Taylor respecto a $x$.

10.2. Definimos una función auxiliar

Sea:

$$
G(x)=e^{x\hat A}\hat B e^{-x\hat A}.
$$

Queremos obtener su desarrollo alrededor de $x=0$.

La serie de Taylor es:

$$
G(x)=G(0)+G'(0)x+\frac{G''(0)}{2!}x^2
+\frac{G'''(0)}{3!}x^3+\cdots
$$

Necesitamos calcular sus derivadas.

10.3. Primera derivada

Derivamos utilizando la regla del producto:

$$
G'(x)
=
\hat A e^{x\hat A}\hat B e^{-x\hat A}
+
e^{x\hat A}\hat B(-\hat A)e^{-x\hat A}.
$$

Entonces:

$$
G'(x)
=
\hat A e^{x\hat A}\hat B e^{-x\hat A}
-
e^{x\hat A}\hat B\hat A e^{-x\hat A}.
$$

Podemos factorizar:

$$
G'(x)
=
e^{x\hat A}
(\hat A\hat B-\hat B\hat A)
e^{-x\hat A}.
$$

Por definición del conmutador:

$$
\boxed{
G'(x)=e^{x\hat A}[\hat A,\hat B]e^{-x\hat A}
}
$$

10.4. Segunda derivada

Derivamos nuevamente:

$$
G''(x)
=
\hat A e^{x\hat A}[\hat A,\hat B]e^{-x\hat A}
-
e^{x\hat A}[\hat A,\hat B]\hat A e^{-x\hat A}.
$$

Factorizando:

$$
G''(x)
=
e^{x\hat A}
\left[
\hat A,[\hat A,\hat B]
\right]
e^{-x\hat A}.
$$

Por tanto:

$$
\boxed{
G''(x)
=
e^{x\hat A}
[\hat A,[\hat A,\hat B]]
e^{-x\hat A}
}
$$

10.5. Tercera derivada

Aplicando el mismo procedimiento:

$$
G'''(x)
=
e^{x\hat A}
[\hat A,[\hat A,[\hat A,\hat B]]]
e^{-x\hat A}.
$$

Observamos un patrón.

La derivada de orden $n$ es:

$$
\boxed{
G^{(n)}(x)
=
e^{x\hat A}
\underbrace{
[\hat A,[\hat A,\ldots,[\hat A}_{n\text{ veces}},\hat B]\ldots]]
}_{n\text{ conmutadores}}
e^{-x\hat A}
}
$$

10.6. Evaluamos en $x=0$

Como:

$$
e^{0\hat A}=\hat I,
$$

obtenemos:

$$
G(0)=\hat B,
$$

$$
G'(0)=[\hat A,\hat B],
$$

$$
G''(0)=[\hat A,[\hat A,\hat B]],
$$

$$
G'''(0)
=
[\hat A,[\hat A,[\hat A,\hat B]]].
$$

Sustituimos en la serie de Taylor:

$$
\begin{aligned}
G(x)={}&
\hat B
+[\hat A,\hat B]x\\
&+\frac{1}{2!}
[\hat A,[\hat A,\hat B]]x^2\\
&+\frac{1}{3!}
[\hat A,[\hat A,[\hat A,\hat B]]]x^3\\
&+\cdots
\end{aligned}
$$

Recordando que:

$$
G(x)=e^{x\hat A}\hat B e^{-x\hat A},
$$

llegamos al resultado:

$$
\boxed{
\begin{aligned}
e^{x\hat A}\hat B e^{-x\hat A}
={}&
\hat B+[\hat A,\hat B]x\\
&+[\hat A,[\hat A,\hat B]]\frac{x^2}{2!}\\
&+[\hat A,[\hat A,[\hat A,\hat B]]]\frac{x^3}{3!}\\
&+\cdots
\end{aligned}
}
$$

DEMOSTRACIÓN COMPLETADA.

La serie también puede escribirse de forma compacta mediante
el operador adjunto:

$$
e^{x\hat A}\hat B e^{-x\hat A}
=
\sum_{n=0}^{\infty}
\frac{x^n}{n!}\operatorname{ad}_{\hat A}^{n}(\hat B),
$$

donde:

$$
\operatorname{ad}_{\hat A}(\hat B)
=
[\hat A,\hat B].
$$


======================================================================
11. CÁLCULO DEL VALOR ESPERADO DE $\hat R^2$
======================================================================

ENUNCIADO:

Sea:

$$
\mathbb R=
\begin{pmatrix}
6&-2\\
-2&9
\end{pmatrix}
$$

y sea el estado:

$$
\vec\psi=
\begin{pmatrix}
a\\
b
\end{pmatrix},
\qquad
|a|^2+|b|^2=1.
$$

Calcule:

$$
\langle\hat R^2\rangle
$$

de dos maneras.

--------------------------------------------------
11.1. PRIMER MÉTODO: CÁLCULO DIRECTO
--------------------------------------------------

Recordemos que el valor esperado de un operador $\hat O$ en un
estado normalizado $|\psi\rangle$ es:

$$
\langle\hat O\rangle
=
\langle\psi|\hat O|\psi\rangle.
$$

Para nuestro caso:

$$
\langle\hat R^2\rangle
=
\langle\psi|\hat R^2|\psi\rangle.
$$

11.1.1. Construimos el bra correspondiente

El ket es:

$$
|\psi\rangle=
\begin{pmatrix}
a\\
b
\end{pmatrix}.
$$

Por tanto, el bra es:

$$
\langle\psi|=
\begin{pmatrix}
a^*&b^*
\end{pmatrix}.
$$

Es importante utilizar el conjugado complejo, no simplemente
la transpuesta.

11.1.2. Calculamos $\mathbb R^2$

Tenemos:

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

Multiplicamos las matrices:

$$
\mathbb R^2
=
\begin{pmatrix}
6(6)+(-2)(-2)&6(-2)+(-2)(9)\\
(-2)(6)+9(-2)&(-2)(-2)+9(9)
\end{pmatrix}.
$$

Calculamos cada entrada:

$$
=
\begin{pmatrix}
36+4&-12-18\\
-12-18&4+81
\end{pmatrix}.
$$

Por tanto:

$$
\boxed{
\mathbb R^2=
\begin{pmatrix}
40&-30\\
-30&85
\end{pmatrix}
}
$$

11.1.3. Aplicamos $\mathbb R^2$ al estado

$$
\mathbb R^2\vec\psi
=
\begin{pmatrix}
40&-30\\
-30&85
\end{pmatrix}
\begin{pmatrix}
a\\
b
\end{pmatrix}.
$$

Entonces:

$$
=
\begin{pmatrix}
40a-30b\\
-30a+85b
\end{pmatrix}.
$$

11.1.4. Calculamos el producto con el bra

$$
\langle\hat R^2\rangle
=
\begin{pmatrix}
a^*&b^*
\end{pmatrix}
\begin{pmatrix}
40a-30b\\
-30a+85b
\end{pmatrix}.
$$

Distribuyendo:

$$
=
40a^*a-30a^*b-30b^*a+85b^*b.
$$

Utilizando:

$$
a^*a=|a|^2
$$

y:

$$
b^*b=|b|^2,
$$

obtenemos:

$$
\boxed{
\langle\hat R^2\rangle
=
40|a|^2+85|b|^2
-30(a^*b+b^*a)
}
$$

Como:

$$
a^*b+b^*a=2\operatorname{Re}(a^*b),
$$

también podemos escribir:

$$
\boxed{
\langle\hat R^2\rangle
=
40|a|^2+85|b|^2
-60\operatorname{Re}(a^*b)
}
$$

Esta es la respuesta del primer método.

--------------------------------------------------
11.2. SEGUNDO MÉTODO: UTILIZANDO LA BASE PROPIA DE $\hat R$
--------------------------------------------------

Ahora encontraremos los valores propios y los kets propios de
$\hat R$.

11.2.1. Encontramos los valores propios

La ecuación característica es:

$$
\det(\mathbb R-r\mathbb I)=0.
$$

Sustituimos:

$$
\det
\begin{pmatrix}
6-r&-2\\
-2&9-r
\end{pmatrix}
=0.
$$

Calculamos el determinante:

$$
(6-r)(9-r)-4=0.
$$

Desarrollando:

$$
54-15r+r^2-4=0.
$$

Por tanto:

$$
r^2-15r+50=0.
$$

Factorizamos:

$$
(r-10)(r-5)=0.
$$

Los valores propios son:

$$
\boxed{
r_1=10,\qquad r_2=5
}
$$

11.2.2. Encontramos el ket propio asociado a $r_1=10$

Resolvemos:

$$
(\mathbb R-10\mathbb I)\vec r_1=0.
$$

Entonces:

$$
\begin{pmatrix}
-4&-2\\
-2&-1
\end{pmatrix}
\begin{pmatrix}
x\\
y
\end{pmatrix}
=
\begin{pmatrix}
0\\
0
\end{pmatrix}.
$$

La primera ecuación es:

$$
-4x-2y=0.
$$

Despejando:

$$
y=-2x.
$$

Podemos elegir:

$$
\vec r_1=
\begin{pmatrix}
1\\
-2
\end{pmatrix}.
$$

Normalizamos el vector:

$$
\|\vec r_1\|
=
\sqrt{|1|^2+|-2|^2}
=
\sqrt5.
$$

Por tanto:

$$
\boxed{
|r_1\rangle
=
\frac{1}{\sqrt5}
\begin{pmatrix}
1\\
-2
\end{pmatrix}
}
$$

11.2.3. Encontramos el ket propio asociado a $r_2=5$

Resolvemos:

$$
(\mathbb R-5\mathbb I)\vec r_2=0.
$$

Entonces:

$$
\begin{pmatrix}
1&-2\\
-2&4
\end{pmatrix}
\begin{pmatrix}
x\\
y
\end{pmatrix}
=
\begin{pmatrix}
0\\
0
\end{pmatrix}.
$$

La primera ecuación es:

$$
x-2y=0.
$$

Por tanto:

$$
x=2y.
$$

Podemos elegir:

$$
\vec r_2=
\begin{pmatrix}
2\\
1
\end{pmatrix}.
$$

Normalizamos:

$$
\|\vec r_2\|=\sqrt{2^2+1^2}=\sqrt5.
$$

Así:

$$
\boxed{
|r_2\rangle
=
\frac{1}{\sqrt5}
\begin{pmatrix}
2\\
1
\end{pmatrix}
}
$$

11.2.4. Comprobamos la ortogonalidad

Calculamos:

$$
\langle r_1|r_2\rangle
=
\frac{1}{5}
\begin{pmatrix}
1&-2
\end{pmatrix}
\begin{pmatrix}
2\\
1
\end{pmatrix}.
$$

Entonces:

$$
=
\frac15(2-2)=0.
$$

Los estados propios forman una base ortonormal.

11.2.5. Expandimos el estado $|\psi\rangle$

Como los estados propios forman una base completa, podemos escribir:

$$
|\psi\rangle=c_1|r_1\rangle+c_2|r_2\rangle.
$$

Los coeficientes se obtienen mediante proyecciones:

$$
c_1=\langle r_1|\psi\rangle
$$

y:

$$
c_2=\langle r_2|\psi\rangle.
$$

Calculamos el primero:

$$
c_1
=
\frac{1}{\sqrt5}
\begin{pmatrix}
1&-2
\end{pmatrix}
\begin{pmatrix}
a\\
b
\end{pmatrix}.
$$

Por tanto:

$$
\boxed{
c_1=\frac{a-2b}{\sqrt5}
}
$$

Para el segundo:

$$
c_2
=
\frac{1}{\sqrt5}
\begin{pmatrix}
2&1
\end{pmatrix}
\begin{pmatrix}
a\\
b
\end{pmatrix}.
$$

Obtenemos:

$$
\boxed{
c_2=\frac{2a+b}{\sqrt5}
}
$$

11.2.6. Calculamos el valor esperado en la base propia

En la base de estados propios:

$$
\hat R|r_1\rangle=10|r_1\rangle
$$

y:

$$
\hat R|r_2\rangle=5|r_2\rangle.
$$

Por tanto:

$$
\hat R^2|r_1\rangle=100|r_1\rangle
$$

y:

$$
\hat R^2|r_2\rangle=25|r_2\rangle.
$$

Como:

$$
|\psi\rangle=c_1|r_1\rangle+c_2|r_2\rangle,
$$

tenemos:

$$
\langle\hat R^2\rangle
=
\langle\psi|\hat R^2|\psi\rangle.
$$

Expandiendo:

$$
\begin{aligned}
\langle\hat R^2\rangle
={}&
(c_1^*\langle r_1|+c_2^*\langle r_2|)\\
&\times
(100c_1|r_1\rangle+25c_2|r_2\rangle).
\end{aligned}
$$

Distribuyendo:

$$
\begin{aligned}
\langle\hat R^2\rangle
={}&100|c_1|^2\langle r_1|r_1\rangle\\
&+25c_1^*c_2\langle r_1|r_2\rangle\\
&+100c_2^*c_1\langle r_2|r_1\rangle\\
&+25|c_2|^2\langle r_2|r_2\rangle.
\end{aligned}
$$

Por ortonormalidad:

$$
\langle r_1|r_1\rangle
=
\langle r_2|r_2\rangle=1
$$

y:

$$
\langle r_1|r_2\rangle
=
\langle r_2|r_1\rangle=0.
$$

Entonces:

$$
\boxed{
\langle\hat R^2\rangle
=
100|c_1|^2+25|c_2|^2
}
$$

Sustituimos los coeficientes:

$$
=
100\left|\frac{a-2b}{\sqrt5}\right|^2
+
25\left|\frac{2a+b}{\sqrt5}\right|^2.
$$

Simplificando:

$$
=
20|a-2b|^2+5|2a+b|^2.
$$

Desarrollamos los módulos cuadrados:

$$
|a-2b|^2
=
|a|^2+4|b|^2-4\operatorname{Re}(a^*b),
$$

$$
|2a+b|^2
=
4|a|^2+|b|^2+4\operatorname{Re}(a^*b).
$$

Sustituimos:

$$
\begin{aligned}
\langle\hat R^2\rangle
={}&
20\left(
|a|^2+4|b|^2
-4\operatorname{Re}(a^*b)
\right)\\
&+
5\left(
4|a|^2+|b|^2
+4\operatorname{Re}(a^*b)
\right).
\end{aligned}
$$

Agrupando:

$$
=
40|a|^2+85|b|^2
-60\operatorname{Re}(a^*b).
$$

Finalmente:

$$
\boxed{
\langle\hat R^2\rangle
=
40|a|^2+85|b|^2
-60\operatorname{Re}(a^*b)
}
$$

11.3. Comparación de ambos métodos

El primer método produjo:

$$
\langle\hat R^2\rangle
=
40|a|^2+85|b|^2
-60\operatorname{Re}(a^*b).
$$

El segundo método produjo exactamente el mismo resultado.

Por tanto:

$$
\boxed{
\langle\hat R^2\rangle_{\text{directo}}
=
\langle\hat R^2\rangle_{\text{espectral}}
}
$$

La equivalencia no es accidental: ambos métodos calculan el mismo
valor esperado, pero en bases diferentes.

En el primer método usamos la base original. En el segundo utilizamos
la base propia del observable, en la cual $\hat R$ y $\hat R^2$
son diagonales.


======================================================================
12. OPERADOR NO HERMÍTICO CON ESPECTRO REAL
======================================================================

ENUNCIADO:

Considere:

$$
\mathbb M=
\begin{pmatrix}
1&1\\
0&1
\end{pmatrix}.
$$

(a) Muestre que la matriz tiene únicamente autovalores reales,
pero que sus autovectores no forman un conjunto completo.

(b) Encuentre un vector $\vec v$ tal que:

$$
\langle v|\hat M|v\rangle
$$

sea complejo.

--------------------------------------------------
12.1. PARTE (a): VALORES PROPIOS Y AUTOVECTORES
--------------------------------------------------

12.1.1. Encontramos los valores propios

Los valores propios se obtienen resolviendo:

$$
\det(\mathbb M-\lambda\mathbb I)=0.
$$

Sustituimos:

$$
\det
\begin{pmatrix}
1-\lambda&1\\
0&1-\lambda
\end{pmatrix}
=0.
$$

Calculamos el determinante:

$$
(1-\lambda)^2=0.
$$

Por tanto:

$$
\boxed{
\lambda_1=\lambda_2=1
}
$$

El único valor propio es:

$$
\boxed{\lambda=1}
$$

y es real.

Su multiplicidad algebraica es dos, porque aparece dos veces
como raíz del polinomio característico.

12.1.2. Encontramos los autovectores

Resolvemos:

$$
(\mathbb M-\mathbb I)\vec v=0.
$$

Tenemos:

$$
\begin{pmatrix}
0&1\\
0&0
\end{pmatrix}
\begin{pmatrix}
x\\
y
\end{pmatrix}
=
\begin{pmatrix}
0\\
0
\end{pmatrix}.
$$

La primera ecuación es:

$$
y=0.
$$

La segunda no impone ninguna condición adicional.

Por tanto:

$$
\vec v=
\begin{pmatrix}
x\\
0
\end{pmatrix}.
$$

Los autovectores son todos los múltiplos de:

$$
\begin{pmatrix}
1\\
0
\end{pmatrix}.
$$

El espacio propio tiene dimensión uno.

12.1.3. ¿Por qué los autovectores no forman una base completa?

La matriz actúa en un espacio de dimensión dos.

Para construir una base necesitamos dos vectores linealmente
independientes.

Sin embargo, todos sus autovectores son múltiplos del mismo vector:

$$
\begin{pmatrix}
1\\
0
\end{pmatrix}.
$$

Por tanto, únicamente tenemos una dirección independiente.

La multiplicidad geométrica del autovalor es:

$$
m_g=1.
$$

Mientras que la multiplicidad algebraica es:

$$
m_a=2.
$$

Como:

$$
m_g<m_a,
$$

la matriz no es diagonalizable.

Sus autovectores no forman una base completa de $\mathbb C^2$.

En conclusión:

$$
\boxed{
\text{La matriz tiene espectro real, pero no posee una base completa
de autovectores.}
}
$$

--------------------------------------------------
12.2. PARTE (b): VALOR ESPERADO COMPLEJO
--------------------------------------------------

12.2.1. ¿Qué buscamos?

Queremos encontrar un vector normalizado:

$$
|v\rangle=
\begin{pmatrix}
x\\
y
\end{pmatrix}
$$

tal que:

$$
\langle v|\hat M|v\rangle
$$

tenga una parte imaginaria diferente de cero.

El bra correspondiente es:

$$
\langle v|=
\begin{pmatrix}
x^*&y^*
\end{pmatrix}.
$$

12.2.2. Elegimos un vector

Tomemos:

$$
|v\rangle
=
\frac{1}{\sqrt2}
\begin{pmatrix}
1\\
i
\end{pmatrix}.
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
1\\
i
\end{pmatrix}.
$$

Por tanto:

$$
=
\frac12(1+(-i)i).
$$

Como:

$$
(-i)i=1,
$$

obtenemos:

$$
\langle v|v\rangle=1.
$$

El vector está normalizado.

12.2.3. Calculamos $\hat M|v\rangle$

$$
\hat M|v\rangle
=
\frac{1}{\sqrt2}
\begin{pmatrix}
1&1\\
0&1
\end{pmatrix}
\begin{pmatrix}
1\\
i
\end{pmatrix}.
$$

Multiplicando:

$$
=
\frac{1}{\sqrt2}
\begin{pmatrix}
1+i\\
i
\end{pmatrix}.
$$

12.2.4. Calculamos el valor esperado

El bra es:

$$
\langle v|
=
\frac{1}{\sqrt2}
\begin{pmatrix}
1&-i
\end{pmatrix}.
$$

Entonces:

$$
\langle v|\hat M|v\rangle
=
\frac12
\begin{pmatrix}
1&-i
\end{pmatrix}
\begin{pmatrix}
1+i\\
i
\end{pmatrix}.
$$

Desarrollando:

$$
=
\frac12[(1+i)+(-i)i].
$$

Como:

$$
(-i)i=1,
$$

resulta:

$$
=
\frac12(2+i).
$$

Por tanto:

$$
\boxed{
\langle v|\hat M|v\rangle
=
1+\frac{i}{2}
}
$$

Hemos encontrado un valor esperado complejo.

12.3. ¿Qué nos enseña este ejemplo?

La matriz tiene un espectro compuesto únicamente por valores reales,
pero no es hermítica.

En efecto:

$$
\mathbb M^\dagger
=
\begin{pmatrix}
1&0\\
1&1
\end{pmatrix}.
$$

Por tanto:

$$
\mathbb M^\dagger\neq\mathbb M.
$$

Este ejemplo demuestra que tener valores propios reales no es
suficiente para garantizar que una matriz represente un observable
cuántico.

La hermiticidad es una condición más fuerte que la realidad del
espectro.

Para un operador hermítico y un estado normalizado, el valor
esperado debe ser real:

$$
\boxed{
\langle\psi|\hat A|\psi\rangle
\in\mathbb R
}
$$

La matriz $\mathbb M$ incumple esta propiedad, como demuestra
el vector que acabamos de construir.

CONCLUSIÓN:

$$
\boxed{
\text{Espectro real}
\not\Longrightarrow
\text{Operador hermítico}
}
$$

Y, por tanto, no basta con exigir que los valores propios de un
operador sean reales para poder interpretarlo como un observable.


======================================================================
13. PRODUCTO DE FUNCIONES POTENCIA DE UN OPERADOR
======================================================================

ENUNCIADO:

Usando la definición:

$$
f(\hat A)
=
\sum_i f(a_i)|a_i\rangle\langle a_i|,
$$

con:

$$
\hat A|a_i\rangle=a_i|a_i\rangle
$$

y:

$$
\langle a_i|a_j\rangle=\delta_{ij},
$$

pruebe que la función potencia $f_n(\hat A)$ satisface:

$$
\boxed{
(\hat A^n)(\hat A^m)=\hat A^{n+m}
}
$$

13.1. Prerrequisitos

Recordemos que, si $\hat A$ tiene espectro discreto y una base
completa de estados propios:

$$
\hat A|a_i\rangle=a_i|a_i\rangle,
$$

podemos expresar el operador como:

$$
\hat A
=
\sum_i a_i|a_i\rangle\langle a_i|.
$$

La definición general de una función de un operador es:

$$
f(\hat A)
=
\sum_i f(a_i)|a_i\rangle\langle a_i|.
$$

Para una función potencia:

$$
f_n(x)=x^n,
$$

tenemos:

$$
\boxed{
f_n(\hat A)
=
\hat A^n
=
\sum_i a_i^n|a_i\rangle\langle a_i|
}
$$

Análogamente:

$$
\hat A^m
=
\sum_j a_j^m|a_j\rangle\langle a_j|.
$$

13.2. Multiplicamos las dos expresiones

Queremos demostrar:

$$
\hat A^n\hat A^m=\hat A^{n+m}.
$$

Partimos de:

$$
\hat A^n
=
\sum_i a_i^n|a_i\rangle\langle a_i|
$$

y:

$$
\hat A^m
=
\sum_j a_j^m|a_j\rangle\langle a_j|.
$$

Multiplicamos:

$$
\begin{aligned}
\hat A^n\hat A^m
={}&
\left(
\sum_i a_i^n|a_i\rangle\langle a_i|
\right)\\
&\times
\left(
\sum_j a_j^m|a_j\rangle\langle a_j|
\right).
\end{aligned}
$$

Distribuyendo las sumas:

$$
=
\sum_i\sum_j
a_i^na_j^m
|a_i\rangle
\langle a_i|a_j\rangle
\langle a_j|.
$$

13.3. Utilizamos la ortonormalidad

Sabemos que:

$$
\langle a_i|a_j\rangle=\delta_{ij}.
$$

Sustituyendo:

$$
=
\sum_i\sum_j
a_i^na_j^m
|a_i\rangle
\delta_{ij}
\langle a_j|.
$$

La delta de Kronecker elimina los términos con $i\neq j$.

Por tanto, solamente sobreviven los términos para los cuales:

$$
i=j.
$$

Obtenemos:

$$
=
\sum_i
a_i^na_i^m
|a_i\rangle\langle a_i|.
$$

13.4. Simplificamos las potencias

Recordemos la propiedad elemental:

$$
a_i^na_i^m=a_i^{n+m}.
$$

Así:

$$
=
\sum_i
a_i^{n+m}|a_i\rangle\langle a_i|.
$$

Pero, utilizando nuevamente la definición de función de un
operador:

$$
\hat A^{n+m}
=
\sum_i
a_i^{n+m}|a_i\rangle\langle a_i|.
$$

Por tanto:

$$
\boxed{
\hat A^n\hat A^m=\hat A^{n+m}
}
$$

DEMOSTRACIÓN COMPLETADA.

13.5. Interpretación

La identidad es la versión operatorial de la propiedad algebraica:

$$
x^nx^m=x^{n+m}.
$$

La razón por la cual esta propiedad se conserva para operadores
es que ambos factores son potencias del mismo operador.

La representación espectral permite verlo con claridad: cada estado
propio $|a_i\rangle$ recibe un factor $a_i^n$ del primer operador
y un factor $a_i^m$ del segundo. El resultado es el factor:

$$
a_i^{n+m}.
$$

Por tanto, la demostración es una consecuencia directa de la
ortogonalidad de los estados propios y de la propiedad de las
potencias escalares.

La demostración anterior considera $n,m$ enteros no negativos.
Para $n=0$ o $m=0$ se utiliza $\hat A^0=\hat I$.

En caso de valores propios degenerados, se pueden utilizar
proyectores sobre los subespacios propios; el mismo argumento
continúa siendo válido.


======================================================================
RESUMEN GENERAL DE LA LISTA
======================================================================

Los trece ejercicios desarrollan varias propiedades esenciales
del álgebra de operadores utilizada en mecánica cuántica.

1. DERIVACIÓN DE ELEMENTOS MATRICIALES

La derivada de un elemento matricial coincide con el elemento
matricial de la derivada del operador cuando la base es independiente
del tiempo:

$$
\left\langle b_i\left|
\frac{d\hat A}{dt}
\right|b_j\right\rangle
=
\frac{dA_{ij}}{dt}.
$$

2. CONMUTACIÓN Y FUNCIONES DE OPERADORES

Si dos operadores conmutan, también conmutan las funciones
polinomiales o las series de potencias bien definidas de ellos:

$$
[\hat A,\hat B]=\hat 0
\Longrightarrow
[F(\hat A),G(\hat B)]=\hat 0.
$$

3. BAKER-CAMPBELL-HAUSDORFF

Cuando los conmutadores anidados de segundo orden desaparecen,
el producto de exponenciales adquiere una expresión simplificada:

$$
e^{\hat A}e^{\hat B}
=
e^{\hat A+\hat B}
e^{\frac12[\hat A,\hat B]}.
$$

4. CONMUTADOR CANÓNICO

La relación de conmutación entre posición y momento implica:

$$
[\hat p,f(\hat q)]
=
-i\hbar f'(\hat q).
$$

5. EXPONENCIALES DE OPERADORES

En la base propia de un operador, su exponencial es diagonal
y sus valores propios son las exponenciales de los valores
propios originales:

$$
\hat A|a_i\rangle=a_i|a_i\rangle
\Longrightarrow
e^{\hat A}|a_i\rangle=e^{a_i}|a_i\rangle.
$$

6. DERIVADA DE UN PRODUCTO DE EXPONENCIALES

Para operadores independientes del tiempo:

$$
\frac{d}{dt}
(e^{\hat A t}e^{\hat B t})
=
\hat A e^{\hat A t}e^{\hat B t}
+
e^{\hat A t}\hat B e^{\hat B t}.
$$

Si conmutan:

$$
[\hat A,\hat B]=\hat 0,
$$

se simplifica a:

$$
\frac{d}{dt}
(e^{\hat A t}e^{\hat B t})
=
(\hat A+\hat B)e^{\hat A t}e^{\hat B t}.
$$

7. ÁLGEBRA DE FUNCIONES POLINOMIALES

Las funciones polinomiales de un mismo operador son cerradas
bajo suma, producto y composición.

8. ADJUNTO DE FUNCIONES DE OBSERVABLES

Si $\hat A$ es hermítico:

$$
(F(\hat A))^\dagger=F^*(\hat A).
$$

Si, además, $F(\hat A)$ es hermítico:

$$
F^*(\hat A)=F(\hat A).
$$

9. COMPLETITUD DE OBSERVABLES QUE CONMUTAN

La completitud no depende únicamente de la conmutatividad.
También importa que los valores propios conjuntos permitan
identificar los estados.

La transformación:

$$
a\longmapsto ca^2
$$

puede hacer indistinguibles los valores propios $+a$ y $-a$.

10. LEMA DE HADAMARD

La conjugación de un operador mediante una exponencial puede
expresarse mediante una serie de conmutadores anidados:

$$
e^{x\hat A}\hat B e^{-x\hat A}
=
\sum_{n=0}^{\infty}
\frac{x^n}{n!}\operatorname{ad}_{\hat A}^{n}(\hat B).
$$

11. VALORES ESPERADOS EN DISTINTAS BASES

El valor esperado de un observable es independiente de la base
utilizada para calcularlo, siempre que se transforme correctamente
el estado y el operador.

12. HERMITICIDAD Y ESPECTRO REAL

Un operador hermítico tiene espectro real, pero tener espectro
real no garantiza que el operador sea hermítico.

13. POTENCIAS DE UN OPERADOR

La representación espectral y la ortonormalidad de los estados
propios conducen directamente a:

$$
\boxed{
\hat A^n\hat A^m=\hat A^{n+m}
}
$$

La idea unificadora de toda la lista es que las propiedades
algebraicas de los operadores se pueden estudiar mediante sus
conmutadores, sus representaciones matriciales y sus
descomposiciones espectrales. Estas herramientas permiten
manipular expresiones que, a diferencia de las expresiones
escalares ordinarias, dependen esencialmente del orden de
multiplicación de los operadores.