
Dame tu respuesta dentro de un bloque de texto que CONSERVE EL FORMATO de látex delimitado por signos $ sencillos para expresiones in-line y dobles para expresiones full-line


Explica los prerrequisitos, los conceptos usados (tanto en general como en particular), la razón de ser, etc; de los ejercicios. Luego resuelve paso a paso
# Lista 5 de ejercicios. Mecánica cuántica I
## Representación en bases continuas

**1.** Sea
$$|\beta\rangle=\int_{-\infty}^{\infty}d\zeta''\,\psi_{\beta}(\zeta'')|\zeta''\rangle$$
y
$$\langle\alpha|=\int_{-\infty}^{\infty}d\zeta'\,\psi_{\alpha}^{*}(\zeta')\langle\zeta'|$$
un ket y un bra arbitrarios; obtenga la expresión para el producto interno $\langle\alpha|\beta\rangle$.

**2.** Muestre que el producto escalar para la representación en funciones de onda de los dos estados arbitrarios del punto anterior,
$$(\psi_{\alpha},\psi_{\beta})=\int_{-\infty}^{\infty}d\zeta\,\psi_{\alpha}^{*}(\zeta)\psi_{\beta}(\zeta),$$
es antilineal con respecto al primer argumento $(\psi_{\alpha})$ y lineal con respecto al segundo $(\psi_{\beta})$.

**3.** ¿Por qué se puede afirmar que el subespacio $\mathcal{E}_C$ (el subespacio de espectro continuo) es el complemento ortogonal de $\mathcal{E}_D$ (el subespacio de espectro discreto)?

**4.** Demuestre que la traza de un producto de operadores en una representación continua satisface
$$\mathrm{Tr}[\hat{A}\hat{B}]=\mathrm{Tr}[\hat{B}\hat{A}].$$

**5.** Sea el observable $\hat{\zeta}$ un CCOC en sí mismo cuyo espectro es discreto y continuo, y sea $\hat{A}$ un observable compatible con $\hat{\zeta}$. Justifique mediante un argumento que emplee conceptos ya definidos que $\hat{A}$ es diagonal en la base de $\hat{\zeta}$, hecho que se puede expresar de manera general por:
$$\langle\zeta_i|\hat{A}|\zeta_j\rangle=c_i\delta_{ij}
\quad\text{y}\quad
\langle\zeta'|\hat{A}|\zeta''\rangle=c'\delta(\zeta'-\zeta'').$$

**6.** Considere un sistema de dos grados de libertad y el CCOC $\{\hat{A},\hat{F}\}$, donde el primer observable posee espectro discreto y finito mientras que el segundo posee espectro continuo. Encuentre la representación de cualquier ket arbitrario en la base de kets propios simultáneos del CCOC. Exprese la representación de los operadores $\{\hat{A},\hat{F}\}$ en su base de kets propios. ¿Cómo quedaría representado otro operador arbitrario no compatible con los operadores $\{\hat{A},\hat{F}\}$? Justifique.

**7.** Demuestre las siguientes propiedades de la función de distribución delta de Dirac:

(a) $\delta(x)=\delta(-x)$

(b) $\delta(ax)=\frac{1}{|a|}\delta(x)$

(c) $x\delta(x)=0$

(d) $\int_{-\infty}^{\infty}dx\,f(x)\delta(x-x')=f(x')$

(e) $f(x)\delta(x-x')=f(x')\delta(x-x')$

**8.** El producto de Kronecker entre dos matrices $M=A\otimes B$ está definido en términos de los elementos matriciales como $M_{ij,kl}=A_{ik}B_{jl}$; las filas de $M$ están indexadas por la pareja $ij$ y sus columnas por $kl$. Muestre que las trazas de las matrices $A$ y $B$ satisfacen la relación
$$\mathrm{Tr}[[M]]=(\mathrm{Tr}[[A]])(\mathrm{Tr}[[B]]).$$

---

Dame tu respuesta dentro de un bloque de texto que CONSERVE EL FORMATO de látex delimitado por signos $ sencillos para expresiones in-line y dobles para expresiones full-line


Explica los prerrequisitos, los conceptos usados (tanto en general como en particular), la razón de ser, etc; de los ejercicios. Luego resuelve paso a paso

# Lista 6 de ejercicios


**1.** Enuncie las condiciones bajo las cuales es válida la siguiente igualdad. Justifique.
$$\left\langle b_i\left|\frac{d\hat{A}(t)}{dt}\right|b_j\right\rangle=\frac{d}{dt}\langle b_i|\hat{A}(t)|b_j\rangle=\frac{dA_{ij}(t)}{dt}.$$

**2.** Demuestre que si $[\hat{A},\hat{B}]=\emptyset$ entonces $[\hat{A},F(\hat{B})]=\emptyset$ y $[\hat{B},F(\hat{A})]=\emptyset$. Use $F(\hat{B})=\sum_n f_n\hat{B}^n$. Muestre que $[F(\hat{A}),G(\hat{B})]=\emptyset=[G(\hat{B}),F(\hat{A})]$ también es válido.

**3.** Demuestre que si $[\hat{A},\hat{B}]\neq\emptyset$ pero los operadores sí conmutan con su conmutador $[\hat{A},[\hat{A},\hat{B}]]=[\hat{B},[\hat{A},\hat{B}]]=\emptyset$, entonces la fórmula Baker-Campbell-Hausdorff se cumple:
$$e^{\hat{A}}e^{\hat{B}}=e^{\hat{A}+\hat{B}}e^{\frac{1}{2}[\hat{A},\hat{B}]}.$$

**4.** Demuestre que
$$[\hat{p},f(\hat{q})]=-i\hbar f'(\hat{q}).$$

**5.** Suponga que el espectro de $\hat{A}$ es discreto. Muestre que la representación matricial de $F(\hat{A})=e^{\hat{A}}$ en la base de kets propios de $\hat{A}$ se puede expresar como la serie de potencias
$$1+\frac{1}{1!}\mathbb{A}+\frac{1}{2!}\mathbb{A}^2+\dots$$
y obtenga la matriz resultante.

**6.** Calcule la derivada total respecto al tiempo de la función $e^{\hat{A}t}e^{\hat{B}t}$. ¿Qué condiciones se deben cumplir para que dicha derivada sea igual a $(\hat{A}+\hat{B})e^{\hat{A}t}e^{\hat{B}t}$?

**7.** Para el caso de funciones polinomiales, demuestre que la suma o el producto de dos funciones de un operador es otra función del operador, y que una función de una función de un operador también es función de dicho operador.

**8.** Demuestre que si $\hat{A}$ es un observable, entonces $(F(a'))^*=F^*(a')$ y $(F(\hat{A}))^{\dagger}=F^*(\hat{A})$, y si adicionalmente $\hat{F}=F(\hat{A})$ es hermítico, entonces $\hat{F}^{\dagger}(\hat{A})=F(\hat{A})$.

**9.** Sea $\{\hat{A},\hat{B}\}$ un CCOC y $F(\hat{A})=c\hat{A}^2$. Demuestre que $\{F(\hat{A}),\hat{A},\hat{B}\}$ es también un CCOC, pero que en general $\{F(\hat{A}),\hat{A}\}$ o $\{F(\hat{A}),\hat{B}\}$ no necesariamente definen un CCOC. ¿Bajo qué condiciones podrían ser cada uno un CCOC? Justifique. (Nota: considere el caso en que $\hat{A}$ posee valores propios positivos y negativos).

**10.** Pruebe la siguiente identidad, en la cual $\hat{A}$ y $\hat{B}$ son operadores y $x$ es un parámetro:
$$e^{x\hat{A}}\hat{B}e^{-x\hat{A}}=\hat{B}+[\hat{A},\hat{B}]x+[\hat{A},[\hat{A},\hat{B}]]\frac{x^2}{2}+[\hat{A},[\hat{A},[\hat{A},\hat{B}]]]\frac{x^3}{6}+\dots$$

**11.** Sea la representación matricial del operador $\hat{R}$ la matriz
$$\mathbb{R}=\begin{pmatrix}6&-2\\-2&9\end{pmatrix}$$
y sea la representación del ket arbitrario
$$|\psi\rangle,\quad \vec{\psi}=\begin{pmatrix}a\\b\end{pmatrix}
\quad \text{con } |a|^2+|b|^2=1.$$
Calcule $\langle\hat{R}^2\rangle$ de dos maneras:

(a) Evalúe $\langle\hat{R}^2\rangle=\langle\psi|\hat{R}^2|\psi\rangle$ directamente.

(b) Encuentre los kets propios y los valores propios de $\hat{R}$, esto es $\hat{R}|r_n\rangle=r_n|r_n\rangle$, expanda el estado $|\psi\rangle$ como una combinación lineal de los kets propios de $\hat{R}$, esto es $|\psi\rangle=c_1|r_1\rangle+c_2|r_2\rangle$, y evalúe $\langle\hat{R}^2\rangle$ pero usando $|\psi\rangle$ escrito en la base de $\hat{R}$.

**12.** (a) Muestre que la matriz no hermítica
$$M=\begin{pmatrix}1&1\\0&1\end{pmatrix}$$
tiene únicamente autovalores reales, pero sus autovectores no forman un conjunto completo.

(b) Siendo no hermítica, dicha matriz viola el hecho que todo valor esperado es real. Encuentre un vector $\vec{v}$ tal que $\langle v|\hat{M}|v\rangle$ es complejo.

Nota: este ejemplo ilustra la necesidad de representar observables por operadores herméticos y no simplemente por operadores con espectro real. Ya que $\langle\hat{M}\rangle=\langle v|\hat{M}|v\rangle$ puede ser complejo, claramente no puede ser interpretado como un promedio o suma pesada de los autovalores de $\hat{M}$.

**13.** Usando la definición de una función de un operador,
$$f(\hat{A})=\sum_i f(a_i)|a_i\rangle\langle a_i|,$$
con $\hat{A}|a_i\rangle=a_i|a_i\rangle$ y $\langle a_i|a_j\rangle=\delta_{ij}$, pruebe que la función potencia $f_n(\hat{A})$
satisface la relaci´on (Aˆn)(Aˆm) = Aˆn+m.


# Lista 7 de ejercicios. Mecánica cuántica I
## Representación en coordenadas y momento

**1.** Muestre que con base en $\hat{T}(d\vec{r})|\vec{r}\rangle=|\vec{r}+d\vec{r}\rangle$, a primer orden en $d\vec{r}$, se satisface
$$[\hat{r},\hat{T}(d\vec{r})]\sim\hat{1}\,d\vec{r}.$$

**2.** A través del conmutador del ítem anterior, es posible llegar a las relaciones de conmutación de las componentes cartesianas de los observables de posición y momento:
$$[\hat{x}_i,\hat{p}_j]=i\hbar\delta_{ij}\hat{1},\quad i,j=1,2,3.$$

**3.** Muestre que para que $\hat{T}(d\vec{r})$ satisfaga que
$$\hat{T}(d\vec{r}_2)\hat{T}(d\vec{r}_1)=\hat{T}(d\vec{r}_1)\hat{T}(d\vec{r}_2)$$
es necesario que
$$[\hat{p}_i,\hat{p}_j]=0,\quad i,j=1,2,3.$$

**4.** Muestre que el operador de translación finita $\hat{T}(\vec{r}_0)$, el cual se puede ver como una sucesión de $N$ translaciones infinitesimales con diferencial $d\vec{r}=\vec{r}_0/N$, está dado por:
$$\begin{align}
\hat{T}(\vec{r}_0)
&=\lim_{N\to\infty}\left(\hat{1}-\frac{i}{\hbar}\hat{p}\cdot\frac{\vec{r}_0}{N}\right)^N\nonumber\\
&=e^{-(i/\hbar)\hat{p}\cdot\vec{r}_0},\tag{1}
\end{align}$$
explícitamente esto es:
$$\begin{align}
\hat{T}(\vec{r}_0)=\hat{T}(x_{01},x_{02},x_{03})
&=e^{-(i/\hbar)\hat{p}_1 x_{01}}e^{-(i/\hbar)\hat{p}_2 x_{02}}e^{-(i/\hbar)\hat{p}_3 x_{03}}\nonumber\\
&=\hat{T}(x_{01})\hat{T}(x_{02})\hat{T}(x_{03}).\tag{2}
\end{align}$$

**5.** Teniendo que
$$[\hat{x}_i,\hat{f}(\hat{p})]=i\hbar\frac{\partial}{\partial p_i}\hat{f}(\hat{p}),\quad i=1,2,3,$$
se demuestra que
$$\hat{T}^{\dagger}(\vec{r}_0)\hat{r}\hat{T}(\vec{r}_0)
=e^{(i/\hbar)\hat{p}\cdot\vec{r}_0}\hat{r}e^{-(i/\hbar)\hat{p}\cdot\vec{r}_0}
=\hat{r}+\vec{r}_0\hat{1}$$
y en consecuencia $\hat{T}(\vec{r}_0)|\vec{r}\rangle=|\vec{r}+\vec{r}_0\rangle$.

**6.** Usando el operador de translaciones finitas $\hat{T}(\vec{r}_0)$ y haciendo el mismo procedimiento hecho en clase, obtenga la representación en coordenadas del operador $\hat{p}^n$ y muestre que para el caso en que $n=1$ encuentra el resultado de clase:
$$\langle x|\hat{p}|\alpha\rangle=-i\hbar\partial_x\Psi_\alpha(x).$$

**7.** Considere las funciones $\phi(x)=\delta(x-x')\in\mathcal{F}(\mathbb{R}_x)$ y $\psi(p)=\delta(p-p')\in\mathcal{F}(\mathbb{R}_p)$ para $x'$ y $p'$ fijos. Determine la representación de momento de $\phi(x)$ y la representación de coordenadas de $\psi(p)$. ¿Qué interpretación como estados podría darle a $\phi(x)$ y $\psi(p)$? ¿Dicha interpretación podría ser estados reales?

**8.** Considere un sistema de una partícula con un grado de libertad translacional en el estado representado por la función de onda
$$\Psi_\alpha(x)=3\Psi_1(x)+4\Psi_3(x),$$
donde $\Psi_1(x)$ y $\Psi_3(x)$ son funciones propias del operador hamiltoniano correspondientes a los valores propios $E_1$ y $E_3$.

(a) Normalizar $\Psi_\alpha(x)$.

(b) ¿Es $\Psi_\alpha(x)$ estado propio del operador hamiltoniano?

(c) ¿Qué valores espera obtener para la energía de la partícula cuando se encuentra en $\Psi_\alpha(x)$? ¿Con qué probabilidad?

(d) ¿Cuál es el valor esperado para la energía de la partícula?

**9.** El operador hamiltoniano de una partícula con un grado de libertad translacional está dado por
$$\hat{H}=\frac{\hat{p}^2}{2m}+\frac{m\omega^2}{2}\hat{x}^2.$$
La partícula se encuentra en el estado
$$\Psi_\alpha(x)=\frac{1}{\sqrt{2}}\left(\Psi_0(x)-\Psi_1(x)\right),$$
donde
$$\Psi_0=\left(\frac{\lambda}{\pi}\right)^{1/4}e^{-(\lambda/2)x^2}$$
y
$$\Psi_1=\left(\frac{\lambda}{\pi}\right)^{1/4}\sqrt{2\lambda}\,x\,e^{-(\lambda/2)x^2},$$
son funciones propias del operador hamiltoniano correspondientes a los valores propios $E_0$ y $E_1$.

(a) Encontrar el valor esperado para la energía de la partícula en el estado $\Psi_\alpha(x)$, donde $\lambda=m\omega/\hbar$.

(b) Encontrar los valores propios $E_0$ y $E_1$.

(c) Demostrar por cálculo directo que el valor esperado hallado en el ítem 9a es igual a la suma del producto de la probabilidad de obtener cada valor propio por su correspondiente valor propio.

**10.** El hamiltoniano de un electrón en un cristal está dado por
$$\hat{H}=\frac{\hat{p}^2}{2m}+W(x),$$
donde el potencial $W(x)$ tiene las simetrías de la red cristalina; en particular es invariante bajo desplazamientos del vector $\vec{R}_n$, esto es $W(x)=W(x+\vec{R}_n)$. Escriba la ecuación de valores y estados propios de $\hat{H}$ en la representación de momento. Muestre que la función de onda
$$\Psi(x-\vec{R}_n)=\exp\left(-\frac{i}{\hbar}\hat{p}\cdot\vec{R}_n\right)\Psi(x)$$
es función propia de $\hat{H}$.

**11.** Use la representación de momento para calcular el estado de más baja energía (estado base) de una partícula en una dimensión con potencial atractivo $V(x)=c\delta(x)$ con $c<0$. Ahora utilice la representación de coordenadas para solucionar el problema y compare sus dos soluciones. ¿Qué puede concluir de su comparación? ¿De qué manera puede relacionar sus dos soluciones?

**12.** El estado de una partícula está representado por la función
$$\Psi(x)=c\,e^{iqx-\alpha x^2},$$
donde $c$ es una constante de normalización, con $q$ y $\alpha$ parámetros reales. Calcule el valor esperado de momento (el momento promedio) $\langle\hat{p}\rangle$ de dos maneras:

(a) Usando la representación de coordenadas:
$$\langle\hat{p}\rangle=\int\Psi^*(x)(-i\hbar\partial_x)\Psi(x)\,dx.$$

(b) Use la representación de momento para obtener la distribución de probabilidad de momento, y luego calcule el momento promedio $\langle\hat{p}\rangle$ usando dicha distribución.

(c) Por último, calcule $\langle\hat{p}^2\rangle$ usando generalizaciones apropiadas de los métodos de los ítems 12a y 12b.




Dame tu respuesta dentro de un bloque de texto que CONSERVE EL FORMATO de látex delimitado por signos $ sencillos para expresiones in-line y dobles para expresiones full-line


Explica los prerrequisitos, los conceptos usados (tanto en general como en particular), la razón de ser, etc; de los ejercicios. Luego resuelve paso a paso


# Lista 8 de ejercicios. Mecánica cuántica I  
## Aplicaciones de las representaciones en coordenadas y momento

**1.** Encuentre la expresión de los siguientes observables como función de los operadores posición y momento, considerando el sistema de una partícula con tres grados de libertad translacionales.

(a) Las componentes cartesianas del operador momento angular.

(b) El cuadrado del momento angular.

(c) El hamiltoniano de la partícula en un campo central de fuerzas.

(d) El hamiltoniano de una partícula cargada en presencia de un campo magnético generado por un vector potencial $\vec{A}(\vec{r})$.

(e) El operador hamiltoniano de la partícula cargada, en presencia de un campo central de fuerzas e interactuando con un campo electromagnético.

Determinar la representación en coordenadas y momento para las ecuaciones de valores propios de cada uno de los operadores determinados. Esto es, determinar las ecuaciones diferenciales definidas que representan las ecuaciones de valores propios, ecuaciones diferenciales definidas sobre los espacios $\mathcal{F}(\mathbb{R}_x)$ y $\mathcal{F}(\mathbb{R}_p)$, que representan las ecuaciones de valores propios de los observables.

**2.** Obtenga la solución de la ecuación
$$\frac{\hat{p}^2}{2m}|E\rangle=E|E\rangle$$
en representación de momento y, con base en su resultado, encuentre la solución en coordenadas.

**3.** Considere una función de onda
$$\Psi(k)=N\exp\left(-\frac{(k-k_0)^2d^2}{2}\right),$$
donde $k=p/\hbar$ y $p=\sqrt{2mE}$. Normalícela y luego aplique la transformada de Fourier para obtener la correspondiente función de onda en representación de coordenadas; muestre que esta última está normalizada. Grafique la distribución de probabilidad (o densidad de probabilidad) para el momento $|\Psi(k)|^2$ y para la posición $|\Psi(x)|^2$.

La dispersión o incertidumbre $\Delta k$ alrededor del valor promedio $k_0$ es igual a la mitad de ancho de la distribución, el cual se suele definir igual a la diferencia de aquellos valores de $k$ para los cuales la distribución es igual a $1/e$ veces su valor evaluado en $k_0$. Muestre que esto es $\Delta k=1/d$, con lo que la incertidumbre en el momento es $\Delta p=\hbar/d$. De igual manera es posible determinar la incertidumbre en la posición, teniendo en cuenta la diferencia de los valores de la densidad de probabilidad cuando ha decaído a $1/e$; muestre que esto es $\Delta x=d$. Finalmente, el producto $\Delta x\,\Delta p=\hbar$.

Obtenga los valores esperados de los operadores $\hat{x}$, $\hat{x}^2$, $\hat{p}$ y $\hat{p}^2$, usando la función de onda $\Psi$ normalizada, ¿las incertidumbres en $\Delta x$ y $\Delta p$ son las anteriormente encontradas? Use que $\Delta\mathcal{O}=\sqrt{\langle\hat{O}^2\rangle-\langle\hat{O}\rangle^2}$. Obtenga también el producto $\Delta x\,\Delta p$.

## Potenciales discontinuos, 1 grado de libertad translacional

**4.** Resuelva el problema de valores propios del operador hamiltoniano de una partícula en un potencial:
$$V(x)=\begin{cases}
\infty & x<-\frac{a}{2}\\
0 & x\in\left[-\frac{a}{2},\frac{a}{2}\right]\\
\infty & x>\frac{a}{2}
\end{cases}
\quad
\begin{array}{l}
\text{región I}\\
\text{región II}\\
\text{región III}
\end{array}$$
Asegúrese que las condiciones de empalme en las dos fronteras se satisfagan, esto es, que las funciones y sus primeras derivadas sean continuas y por tanto satisfacen:
$$\begin{align*}
x &= -\frac{a}{2} & x &= \frac{a}{2} \\
\psi_I\left(-\frac{a}{2}\right) &= \psi_{II}\left(-\frac{a}{2}\right) &
\psi_{II}\left(\frac{a}{2}\right) &= \psi_{III}\left(\frac{a}{2}\right) \\
\partial_x\psi_I(x)\Big|_{x=-\frac{a}{2}} &= \partial_x\psi_{II}(x)\Big|_{x=-\frac{a}{2}} &
\partial_x\psi_{II}(x)\Big|_{x=\frac{a}{2}} &= \partial_x\psi_{III}(x)\Big|_{x=\frac{a}{2}}
\end{align*}$$
Haga el diagrama de las primeras 3 funciones propias y analice la probabilidad de localizar la partícula en las diferentes regiones del espacio, los ceros de las funciones propias y analice la paridad de éstas.

**5.** (a) Considere una barrera de potencial, esto es un potencial de la forma:
$$V(x)=\begin{cases}
V_0 & x\in[-a,a]\\
0 & \text{else}
\end{cases}$$
Solucione el problema de valores propios para los casos:

i. $E<V_0$.

ii. $E>V_0$.

No es necesario ortonormalizarla, pero utilice las condiciones de empalme para determinar los coeficientes de transmisión y reflexión por la barrera. ¿Cuál sería la probabilidad de localizar la partícula en las diferentes regiones del espacio?

(b) Ahora considere el caso atractivo, esto es que el valor del potencial en el intervalo $[-a,a]$ es negativo $V(x)=-V_0$, fuera de dicho intervalo el potencial se anula. Calcule los coeficientes de transmisión y reflexión. Explique cualitativamente por qué el coeficiente de reflexión se anula para ciertas energías.

**6.** Considere una partícula restringida a una región de movimiento como el caso del potencial 4. Suponga que el estado de la partícula es justamente el primer estado estacionario.

(a) Haga un diagrama de las funciones de distribución de posición y momento.

(b) Determine los valores esperados de posición y momento, ¿qué representan estos valores esperados?

(c) Calcular las incertidumbres en la posición y momento y mostrar que satisfacen el principio de incertidumbre.

(d) Responder los ítems a, b, c cuando la partícula se encuentra en el segundo estado estacionario.

**7.** El modelo más simple para el potencial que experimenta un electrón en la superficie de un metal es una función paso: $V(x)=-V_0$ para $x<0$, a lo cual llamaremos dentro del metal, y $V(x)=0$ para $x>0$, a lo cual llamaremos fuera del metal. Para un electrón que se aproxima a la superficie desde el interior, con momento $\hbar k$ moviéndose en la dirección positiva de $\hat{e}_x$, calcule la probabilidad que éste escape.

**8.** (a) Solucione el problema de valores propios cuando el potencial es una función delta $V(x)=c\delta(x)$. Nota: esto puede ser solucionado directamente usando las propiedades de la función delta de Dirac. Pero de manera alternativa puede considerar el potencial como la función $V(x)=c/\epsilon$ para $|x|<\epsilon/2$, tomando el límite cuando $\epsilon\to0$, y $V(x)=0$ para $|x|>\epsilon/2$.

(b) Calcule el estado base de la partícula para el caso atractivo de $V(x)=c\delta(x)$ con $c<0$.

**9.** Potencial continuo, 1 grado de libertad translacional.

(a) Solucionar el problema de valores propios de una partícula en un potencial lineal ($V(x)=Kx$, con $K>0$) en representación de momento. Una vez determinadas las soluciones, mediante el cambio de representación de momento a coordenadas, demostrar que las funciones propias están dadas por
$$\psi(x)=\frac{a}{\sqrt{K}}A_i\left(a\left(x-\frac{E}{K}\right)\right),$$
donde $a=(2mK/\hbar^2)^{1/3}$ y $A_i(z)$ son las funciones de Airy.

(b) Demuestre la relación de completez de las funciones propias de energía para una partícula en un potencial lineal en representación de coordenada.

## Potenciales discontinuos, 2 grados de libertad translacionales

**10.** Una partícula con dos grados de libertad se encuentra en una caja de potencial $V(x_1,x_2)=V(x_1)+V(x_2)$, donde:
$$V(x_i)=\begin{cases}
0 & x_i\in[-a/2,a/2]\\
\infty & \text{else,}
\end{cases}
\quad i=1,2.$$

(a) Resuelva el problema de valores propios de energía para la partícula en representación de coordenadas (puede emplear los resultados obtenidos para un grado de libertad, ejercicio 4). En la separación de variables, asocie a cada grado de libertad un número cuántico diferente. Exprese los valores propios en términos de estos dos números cuánticos y haga un diagrama aproximado de los primeros niveles de energía. ¿Es degenerado el espectro de energía? Determine el degeneramiento de los primeros niveles.

(b) En el espacio de kets de una partícula su operador hamiltoniano se puede expresar como la suma de dos operadores que conmutan:
$$\hat{H}=\frac{\hat{p}_1^2}{2m}+V(\hat{x}_1)+\frac{\hat{p}_2^2}{2m}+V(\hat{x}_2)=\hat{H}_1+\hat{H}_2.$$
En este caso, $\hat{H}_1$ y $\hat{H}_2$ definen un CCOC que permite describir los estados de energía del sistema. Muestre que el conjunto de kets propios simultáneos diagonaliza el operador hamiltoniano de la partícula y que sus valores propios de energía son iguales a la suma de los valores propios de cada observable $\hat{H}_i$. Nota: recuerde que el espectro de un observable es independiente de la representación, y por tanto puede utilizar los resultados de la parte 10a. ¿Cuál será la expresión para las funciones propias de energía de la partícula en la representación de coordenadas?

(c) ¿Qué tipos de simetría tiene el potencial? ¿Qué sucede con el grado de degeneramiento de cada nivel cuando la caja de potencial no es cuadrada sino un rectángulo de lados $a$ y $b$? ¿Cuál sería el primer nivel excitado del sistema?

## Potenciales discontinuos, 3 grados de libertad translacionales

**11.** Resuelva la ecuación de valores propios para la energía para una partícula con tres grados de libertad translacionales, esto es, una partícula en un potencial de la forma:
$$V(\vec{r})=\begin{cases}
0 & x_1\in[-a,a],\\
\infty & \text{else,}
\end{cases}
\quad x_2\in[-b,b],\quad x_3\in[-c,c].$$
Determinar el espectro y las funciones propias correspondientes a cada nivel de energía, especificando el grado de degeneramiento para diferentes valores de $a$, $b$ y $c$. Encuentre la expresión de los estados estacionarios. Justifique. Nota: puede emplear los resultados obtenidos en los ejercicios anteriores.

**12.** Considere una partícula con tres grados de libertad en presencia de un potencial $V(\hat{x}_1)=k\hat{x}_1$. Determine las funciones propias y valores propios de energía y obtenga una expresión para los estados estacionarios de la partícula en representación de coordenadas.

---



Dame tu respuesta dentro de un bloque de texto que CONSERVE EL FORMATO de látex delimitado por signos $ sencillos para expresiones in-line y dobles para expresiones full-line


Explica los prerrequisitos, los conceptos usados (tanto en general como en particular), la razón de ser, etc; de los ejercicios. Luego resuelve paso a paso
# Lista 9 de ejercicios

## A. Producto tensorial

**1.** Escriba los 4 estados de la base del espacio conformado por el producto tensorial de dos partículas de espín $1/2$ en función de los 4 estados de Bell $\{|\Phi_i\rangle\}$ vistos en clase.

**2.** Protocolo de teleportación cuántica: Suponga que Alicia tiene el estado $|\Psi\rangle_C=\alpha|+\rangle_C+\beta|-\rangle_C$, donde $\alpha,\beta\in\mathbb{C}$ y la letra $C$ denota el espacio de kets $E_C$, y lo quiere pasar a su amigo Bob. Por otro lado, Alicia y Bob comparten un estado
$$|\Phi_0\rangle_{AB}=\frac{1}{\sqrt{2}}\left[|+\rangle_A|+\rangle_B+|-\rangle_A|-\rangle_B\right],$$
donde $A,B$ denotan los espacios de kets $E_A$ y $E_B$.

(a) Realice el producto tensorial $|\Phi_0\rangle_{AB}\otimes|\Psi\rangle_C$, reorganice los términos y reescriba el resultado de tal manera que cada uno de los 4 sumandos contenga términos $|\Phi_i\rangle_{AC}\otimes|\Psi\rangle_B$, con $|\Psi_i\rangle$ uno de los 4 estados de Bell; esto es, reorganice todo lo que corresponde a Alicia $A,C$ separado de lo que le corresponde a Bob.

(b) Muestre que si Alicia realiza una medición sobre su sistema, esto es, lo proyecta sobre uno de los estados de la superposición, y:

i. Alicia obtiene $|\Phi_0\rangle_{AC}$ quiere decir que Bob tiene el estado $|\Psi\rangle_B$,

ii. Alicia obtiene $|\Phi_1\rangle_{AC}$ quiere decir que Bob tiene el estado $\hat{s}_1|\Psi\rangle_B$,

iii. Alicia obtiene $|\Phi_2\rangle_{AC}$ quiere decir que Bob tiene el estado $\hat{s}_2|\Psi\rangle_B$,

iv. Alicia obtiene $|\Phi_3\rangle_{AC}$ quiere decir que Bob tiene el estado $\hat{s}_3|\Psi\rangle_B$.

Donde $\hat{s}_i$ con $i=1,2,3$ son las matrices de Pauli con $i=x,y,z$ respectivamente.

## B. Relación de incertidumbre

**3.** Demuestre la relación de incertidumbre de Heisenberg
$$\Delta A\,\Delta B\ge \frac{1}{2}\left|\left\langle[\hat{A},\hat{B}]\right\rangle\right|.$$
Para esto utilice la desigualdad de Schwartz para dos estados $|\alpha\rangle$ y $|\beta\rangle$ en $E$, esto es $\langle\alpha|\alpha\rangle\langle\beta|\beta\rangle\ge |\langle\alpha|\beta\rangle|^2$. Tenga en cuenta que una superposición $|\gamma\rangle=|\alpha\rangle+c|\beta\rangle\in E$ y $c\in\mathbb{C}$ implica que $\langle\gamma|\gamma\rangle\ge 0$.

## C. Oscilador armónico

**4.** Muestre que soluciones
$$\psi(x)=e^{\pm i x^2/2}\phi(x)$$
satisfacen
$$\left[\partial_x^2+(k^2-\lambda^2x^2)\right]\psi(x)=0$$
y obtenga que la ecuación que debe satisfacer $\phi(x)$ es
$$\left[\partial_x^2-2\lambda x\partial_x+(k^2-\lambda)\right]\phi(x)=0.$$

**5.** Considere una partícula sujeta a un potencial tipo oscilador armónico y considere los operadores:
$$\hat{A}=\sqrt{\hbar}\,\hat{a}=\sqrt{\hbar}\left(\frac{\hat{x}}{x_0}+i\hbar\frac{p}{p_0}\right)$$
y
$$\hat{A}^{\dagger}=i\sqrt{\hbar}\,\hat{a}^{\dagger}=i\sqrt{\hbar}\left(\frac{\hat{x}}{x_0}-i\hbar\frac{p}{p_0}\right).$$
Compruebe que estos nuevos operadores se pueden interpretar como las ecuaciones de la transformación canónica $\hat{x}\to\hat{A}$ y $\hat{p}\to\hat{A}^{\dagger}$ que transforma el operador hamiltoniano
$$\hat{H}=\frac{\hat{p}^2}{2m}+\frac{m\omega^2x^2}{2}$$
en el operador
$$\hat{K}=-i\omega\hat{A}^{\dagger}\hat{A}+\frac{\hbar\omega}{2}.$$
Compare sus resultados con los de la transformación canónica clásica $Q=p+iaq$ y $P=(p-iaq)/2ia$ (ver Mecánica clásica de Goldstein, página 526, ejercicio 17).

**6.** Demostrar:
$$\langle n'|\hat{a}|n\rangle=\sqrt{n}\,\delta_{n',n-1}$$
y
$$\langle n'|\hat{a}^{\dagger}|n\rangle=\sqrt{n+1}\,\delta_{n',n+1},$$
y encuentre las matrices que representan los operadores de creación y destrucción en la representación de los kets propios del operador número, i.e. base de Fock.

**7.** Demostrar:
$$\langle n'|\hat{x}|n\rangle=\frac{1}{\sqrt{2\lambda}}\left(\sqrt{n}\,\delta_{n',n-1}+\sqrt{n+1}\,\delta_{n',n+1}\right)$$
y
$$\langle n'|\hat{p}|n\rangle=i\sqrt{\frac{\hbar^2\lambda}{2}}\left(-\sqrt{n}\,\delta_{n',n-1}+\sqrt{n+1}\,\delta_{n',n+1}\right).$$

**8.** Calcule el valor esperado de $\hat{p}^2$ y $\hat{x}^2$ para una partícula que se encuentra en un estado $|n\rangle$. Demuestre que para este caso se satisface la siguiente relación de incertidumbre:
$$\Delta x\,\Delta p=\left(n+\frac{1}{2}\right)\hbar.$$
Analice su respuesta, ¿qué puede concluir para el estado $|0\rangle$?

**9.** Calcule el anticonmutador de los operadores $\hat{a}$ y $\hat{a}^{\dagger}$, esto es $\{\hat{a},\hat{a}^{\dagger}\}$.

## D. Estados coherentes

**10.** Pruebe que los estados coherentes son estados de mínima incertidumbre, $\Delta x\,\Delta p=\hbar/2$.

**11.** Pruebe que un estado coherente normalizado puede ser expandido en la base de estados de Fock $|n\rangle$, con $n=0,1,2,\dots$, y se escribe de la forma:
$$|\alpha\rangle=e^{-\frac{|\alpha|^2}{2}}\sum_{n=0}^{\infty}\frac{\alpha^n}{\sqrt{n!}}|n\rangle.$$

**12.** Pruebe que los estados coherentes no son ortogonales y que el producto interior entre dos estados coherentes está dado por
$$|\langle\alpha|\beta\rangle|^2=e^{-|\alpha-\beta|^2}.$$
Note que $|\alpha\rangle$ y $|\beta\rangle$ son aproximadamente ortogonales cuando la distancia entre ellos en el espacio complejo $|\alpha-\beta|^2$ es significativamente grande.

**13.** Pruebe que los estados coherentes forman una base completa, esto es, cumplen con la relación de completez
$$\frac{1}{\pi}\int d^2\alpha\,|\alpha\rangle\langle\alpha|=1,$$
donde la integración se realiza en el plano complejo; utilice la expresión en coordenadas polares $\alpha=re^{i\phi}$.

**14.** Pruebe que los estados coherentes pueden ser generados desde el estado base bajo la acción del operador de creación $\hat{a}^{\dagger}$, de la forma
$$|\alpha\rangle=e^{-\frac{|\alpha|^2}{2}}e^{\alpha\hat{a}^{\dagger}}|0\rangle,$$
esto es, usted debe obtener la expresión para el estado base $|\alpha\rangle$ como una expansión normalizada en la base de Fock.

---

