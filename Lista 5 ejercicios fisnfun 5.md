
## Representación en bases continuas

La idea central de esta lista es aprender a trabajar con estados y operadores cuando los estados propios de un observable están etiquetados por variables continuas, como la posición, el momento o, en este caso, una variable genérica $\zeta$.

Hay una diferencia matemática importante entre una base discreta y una continua: en la primera aparecen sumas y deltas de Kronecker; en la segunda, integrales y deltas de Dirac. La estructura conceptual es la misma, pero debemos interpretar cuidadosamente los objetos matemáticos involucrados.

## 1. Prerrequisitos y conceptos fundamentales

Antes de resolver los ejercicios, conviene establecer un conjunto de herramientas que utilizaremos repetidamente.

### 1.1. Espacio de Hilbert, kets y bras

En mecánica cuántica, los estados físicos puros se representan mediante vectores de un espacio de Hilbert $\mathcal H$.

Un estado se escribe como un ket:

$$
|\psi\rangle\in\mathcal H.
$$

A cada ket le corresponde un bra, que es un elemento del espacio dual:

$$
\langle\psi|\in\mathcal H^*.
$$

El producto interno entre dos estados es un número complejo:

$$
\langle\phi|\psi\rangle\in\mathbb C.
$$

Adoptaremos la convención usual de Dirac: el producto interno es antilineal en el primer argumento y lineal en el segundo. Esto significa que, para $a,b\in\mathbb C$,

$$
\langle a\phi_1+b\phi_2|\psi\rangle
=
a^*\langle\phi_1|\psi\rangle
+
b^*\langle\phi_2|\psi\rangle,
$$

mientras que

$$
\langle\phi|a\psi_1+b\psi_2\rangle
=
a\langle\phi|\psi_1\rangle
+
b\langle\phi|\psi_2\rangle.
$$

El asterisco denota conjugación compleja.

Esta convención no es arbitraria: es la que permite que la norma de un estado,

$$
\|\psi\|^2=\langle\psi|\psi\rangle,
$$

sea real y no negativa.

### 1.2. Bases discretas: repaso

Supongamos que tenemos un observable con espectro discreto y no degenerado. Sus estados propios forman una base ortonormal:

$$
\hat A|a_n\rangle=a_n|a_n\rangle.
$$

La ortonormalidad se expresa mediante la delta de Kronecker:

$$
\langle a_m|a_n\rangle=\delta_{mn},
$$

donde

$$
\delta_{mn}=
\begin{cases}
1,&m=n,\\
0,&m\ne n.
\end{cases}
$$

La relación de completitud es

$$
\boxed{
\sum_n|a_n\rangle\langle a_n|=\hat I.
}
$$

La palabra *completitud* significa que podemos reconstruir cualquier estado del espacio de Hilbert mediante sus componentes en esa base:

$$
|\psi\rangle
=
\hat I|\psi\rangle
=
\sum_n|a_n\rangle\langle a_n|\psi\rangle.
$$

Definiendo los coeficientes

$$
\psi_n=\langle a_n|\psi\rangle,
$$

obtenemos

$$
|\psi\rangle=\sum_n\psi_n|a_n\rangle.
$$

### 1.3. Bases continuas y estados propios generalizados

Ahora supongamos que el observable tiene un espectro continuo. En lugar de estados propios etiquetados por un índice discreto $n$, tenemos estados propios etiquetados por una variable continua $\zeta$:

$$
\hat\zeta|\zeta\rangle=\zeta|\zeta\rangle.
$$

Su normalización no se expresa mediante una delta de Kronecker, sino mediante la delta de Dirac:

$$
\boxed{
\langle\zeta'|\zeta''\rangle
=
\delta(\zeta'-\zeta'').
}
$$

La relación de completitud se convierte en

$$
\boxed{
\int_{-\infty}^{\infty}d\zeta\,
|\zeta\rangle\langle\zeta|
=
\hat I.
}
$$

Aquí estamos suponiendo, para simplificar la notación, que la variable continua recorre toda la recta real. Si su espectro ocupa otro intervalo o dominio, los límites de integración deben ajustarse a dicho dominio.

Por tanto, cualquier estado puede expresarse como

$$
|\psi\rangle
=
\hat I|\psi\rangle
=
\int_{-\infty}^{\infty}d\zeta\,
|\zeta\rangle\langle\zeta|\psi\rangle.
$$

Si definimos

$$
\boxed{
\psi(\zeta)=\langle\zeta|\psi\rangle,
}
$$

entonces

$$
\boxed{
|\psi\rangle
=
\int_{-\infty}^{\infty}d\zeta\,
\psi(\zeta)|\zeta\rangle.
}
$$

La función $\psi(\zeta)$ es la representación del estado en la base continua. En el caso de la posición, por ejemplo,

$$
\psi(x)=\langle x|\psi\rangle
$$

es la función de onda en el espacio de posiciones.

Una precisión matemática: los estados de una base continua suelen ser estados propios generalizados, no vectores normalizables ordinarios de $\mathcal H$. Por ejemplo, los estados de posición satisfacen formalmente

$$
\langle x|x\rangle=\delta(0),
$$

que no es un número finito. Su tratamiento riguroso se formula mediante espacios de Hilbert equipados (*rigged Hilbert spaces*). En los cálculos habituales de mecánica cuántica se trabaja formalmente con estos estados utilizando las relaciones de ortogonalidad y completitud anteriores.

### 1.4. El producto interno en representación continua

Sean dos estados:

$$
|\alpha\rangle
=
\int_{-\infty}^{\infty}d\zeta\,
\psi_\alpha(\zeta)|\zeta\rangle,
$$

y

$$
|\beta\rangle
=
\int_{-\infty}^{\infty}d\zeta\,
\psi_\beta(\zeta)|\zeta\rangle.
$$

El bra asociado al primer estado es

$$
\langle\alpha|
=
\int_{-\infty}^{\infty}d\zeta\,
\psi_\alpha^*(\zeta)\langle\zeta|.
$$

El producto interno se calcula integrando el producto de las funciones de onda:

$$
\boxed{
\langle\alpha|\beta\rangle
=
\int_{-\infty}^{\infty}
d\zeta\,
\psi_\alpha^*(\zeta)\psi_\beta(\zeta).
}
$$

Esta expresión es el análogo continuo del producto escalar de vectores con un número finito de componentes.

### 1.5. Diccionario entre bases discretas y continuas

Es útil tener presente la siguiente correspondencia:

| Representación discreta | Representación continua |
| ----------------------- | ----------------------- |
| Índice $n$ | Variable $\zeta$ |
| Suma $\sum_n$ | Integral $\int d\zeta$ |
| Delta de Kronecker $\delta_{mn}$ | Delta de Dirac $\delta(\zeta-\zeta')$ |
| Estado propio $|a_n\rangle$ | Estado propio generalizado $|\zeta\rangle$ |
| Coeficiente $\psi_n=\langle a_n|\psi\rangle$ | Función $\psi(\zeta)=\langle\zeta|\psi\rangle$ |
| Completitud $\sum_n|a_n\rangle\langle a_n|=\hat I$ | Completitud $\int d\zeta\,|\zeta\rangle\langle\zeta|=\hat I$ |
| Normalización $\sum_n|\psi_n|^2=1$ | Normalización $\int d\zeta\,|\psi(\zeta)|^2=1$ |

Estas últimas relaciones corresponden a estados normalizados.

---

## 2. Resolución de los ejercicios

### Ejercicio 1

**Enunciado**

Sean

$$
|\beta\rangle=
\int_{-\infty}^{\infty}d\zeta''\,
\psi_\beta(\zeta'')|\zeta''\rangle
$$

y

$$
\langle\alpha|=
\int_{-\infty}^{\infty}d\zeta'\,
\psi_\alpha^*(\zeta')\langle\zeta'|
$$

un ket y un bra arbitrarios. Obtener la expresión para el producto interno

$$
\langle\alpha|\beta\rangle.
$$

### Conceptos necesarios

El producto interno es una operación que recibe un bra y un ket y devuelve un escalar complejo.

En una base continua, la ortogonalidad de los estados de la base está dada por

$$
\langle\zeta'|\zeta''\rangle
=
\delta(\zeta'-\zeta'').
$$

La propiedad fundamental de la delta de Dirac que utilizaremos es

$$
\int_{-\infty}^{\infty}
d\zeta''\,f(\zeta'')\delta(\zeta'-\zeta'')
=
f(\zeta').
$$

Esta propiedad se conoce como propiedad de selección o *sifting property*.

### Resolución paso a paso

**Paso 1.** Escribimos el producto interno:

$$
\langle\alpha|\beta\rangle.
$$

**Paso 2.** Sustituimos las expresiones dadas para el bra y el ket:

$$
\begin{aligned}
\langle\alpha|\beta\rangle
={}&
\left(
\int_{-\infty}^{\infty}
d\zeta'\,
\psi_\alpha^*(\zeta')
\langle\zeta'|
\right)
\\
&\times
\left(
\int_{-\infty}^{\infty}
d\zeta''\,
\psi_\beta(\zeta'')
|\zeta''\rangle
\right).
\end{aligned}
$$

**Paso 3.** Sacamos las funciones de onda fuera del producto interno, pues son escalares:

$$
\langle\alpha|\beta\rangle
=
\int_{-\infty}^{\infty}d\zeta'
\int_{-\infty}^{\infty}d\zeta''\,
\psi_\alpha^*(\zeta')
\psi_\beta(\zeta'')
\langle\zeta'|\zeta''\rangle.
$$

**Paso 4.** Aplicamos la relación de ortogonalidad de la base continua:

$$
\langle\zeta'|\zeta''\rangle
=
\delta(\zeta'-\zeta'').
$$

Por tanto,

$$
\begin{aligned}
\langle\alpha|\beta\rangle
={}&
\int_{-\infty}^{\infty}d\zeta'
\int_{-\infty}^{\infty}d\zeta''\,
\\
&\psi_\alpha^*(\zeta')
\psi_\beta(\zeta'')
\delta(\zeta'-\zeta'').
\end{aligned}
$$

**Paso 5.** Integramos respecto de $\zeta''$, utilizando la propiedad de selección de la delta:

$$
\int_{-\infty}^{\infty}d\zeta''\,
\psi_\beta(\zeta'')
\delta(\zeta'-\zeta'')
=
\psi_\beta(\zeta').
$$

Entonces,

$$
\langle\alpha|\beta\rangle
=
\int_{-\infty}^{\infty}d\zeta'\,
\psi_\alpha^*(\zeta')
\psi_\beta(\zeta').
$$

Renombrando la variable de integración, obtenemos el resultado:

**Resultado**

$$
\boxed{
\langle\alpha|\beta\rangle
=
\int_{-\infty}^{\infty}
d\zeta\,
\psi_\alpha^*(\zeta)\psi_\beta(\zeta).
}
$$

### Interpretación física y matemática

El producto interno entre dos estados no depende de la base elegida. Podemos calcularlo directamente en el espacio abstracto de Hilbert o mediante sus funciones de onda en una base continua.

En particular, si los estados están normalizados,

$$
\int_{-\infty}^{\infty}
d\zeta\,|\psi_\alpha(\zeta)|^2=1,
$$

y

$$
\int_{-\infty}^{\infty}
d\zeta\,|\psi_\beta(\zeta)|^2=1.
$$

Si además son ortogonales,

$$
\int_{-\infty}^{\infty}
d\zeta\,
\psi_\alpha^*(\zeta)\psi_\beta(\zeta)=0.
$$

### Ejercicio 2

**Enunciado**

Mostrar que el producto escalar en la representación de funciones de onda,

$$
(\psi_\alpha,\psi_\beta)
=
\int_{-\infty}^{\infty}d\zeta\,
\psi_\alpha^*(\zeta)\psi_\beta(\zeta),
$$

es antilineal respecto al primer argumento y lineal respecto al segundo.

### Conceptos necesarios

Una función de onda puede interpretarse como un elemento del espacio de funciones cuadrado-integrables:

$$
L^2(\mathbb R).
$$

Esto significa que satisface

$$
\int_{-\infty}^{\infty}
|\psi(\zeta)|^2\,d\zeta<\infty.
$$

El producto interno usual en este espacio es

$$
(\psi_\alpha,\psi_\beta)
=
\int_{-\infty}^{\infty}
\psi_\alpha^*(\zeta)\psi_\beta(\zeta)\,d\zeta.
$$

La antilinealidad y la linealidad describen cómo se comporta el producto interno frente a combinaciones lineales de funciones.

Debemos demostrar dos propiedades.

**Antilinealidad en el primer argumento:**

$$
(a\psi_1+b\psi_2,\psi_3)
=
a^*(\psi_1,\psi_3)+b^*(\psi_2,\psi_3).
$$

**Linealidad en el segundo argumento:**

$$
(\psi_1,a\psi_2+b\psi_3)
=
a(\psi_1,\psi_2)+b(\psi_1,\psi_3).
$$

Aquí $a,b\in\mathbb C$.

### Resolución paso a paso

### A. Antilinealidad respecto al primer argumento

**Paso 1.** Consideremos una combinación lineal de dos funciones:

$$
\psi_\alpha=a\psi_1+b\psi_2.
$$

Queremos calcular

$$
(a\psi_1+b\psi_2,\psi_3).
$$

**Paso 2.** Aplicamos la definición del producto interno:

$$
\begin{aligned}
&(a\psi_1+b\psi_2,\psi_3)
\\
&=
\int_{-\infty}^{\infty}d\zeta\,
(a\psi_1(\zeta)+b\psi_2(\zeta))^*
\psi_3(\zeta).
\end{aligned}
$$

**Paso 3.** Utilizamos la propiedad de conjugación compleja:

$$
(a\psi_1+b\psi_2)^*
=
a^*\psi_1^*+b^*\psi_2^*.
$$

Así,

$$
\begin{aligned}
&(a\psi_1+b\psi_2,\psi_3)
\\
&=
\int_{-\infty}^{\infty}d\zeta\,
\left[
a^*\psi_1^*(\zeta)
+b^*\psi_2^*(\zeta)
\right]\psi_3(\zeta).
\end{aligned}
$$

**Paso 4.** Distribuimos el producto e intercambiamos la suma con la integral:

$$
\begin{aligned}
&(a\psi_1+b\psi_2,\psi_3)
\\
&=
a^*\int_{-\infty}^{\infty}
d\zeta\,\psi_1^*(\zeta)\psi_3(\zeta)
\\
&\quad+
b^*\int_{-\infty}^{\infty}
d\zeta\,\psi_2^*(\zeta)\psi_3(\zeta).
\end{aligned}
$$

Por definición,

$$
\boxed{
(a\psi_1+b\psi_2,\psi_3)
=
a^*(\psi_1,\psi_3)
+
b^*(\psi_2,\psi_3).
}
$$

El primer argumento es, por tanto, antilineal.

### B. Linealidad respecto al segundo argumento

**Paso 1.** Consideremos ahora

$$
\psi_\beta=a\psi_2+b\psi_3.
$$

Queremos calcular

$$
(\psi_1,a\psi_2+b\psi_3).
$$

**Paso 2.** Aplicamos la definición:

$$
\begin{aligned}
&(\psi_1,a\psi_2+b\psi_3)
\\
&=
\int_{-\infty}^{\infty}d\zeta\,
\psi_1^*(\zeta)
\left[
a\psi_2(\zeta)+b\psi_3(\zeta)
\right].
\end{aligned}
$$

**Paso 3.** Distribuimos:

$$
\begin{aligned}
&(\psi_1,a\psi_2+b\psi_3)
\\
&=
a\int_{-\infty}^{\infty}
d\zeta\,\psi_1^*(\zeta)\psi_2(\zeta)
\\
&\quad+
b\int_{-\infty}^{\infty}
d\zeta\,\psi_1^*(\zeta)\psi_3(\zeta).
\end{aligned}
$$

Por definición,

$$
\boxed{
(\psi_1,a\psi_2+b\psi_3)
=
a(\psi_1,\psi_2)
+
b(\psi_1,\psi_3).
}
$$

El segundo argumento es lineal.

**Conclusión**

$$
\boxed{
\begin{aligned}
(a\psi_1+b\psi_2,\psi_3)
&=a^*(\psi_1,\psi_3)+b^*(\psi_2,\psi_3),
\\[2mm]
(\psi_1,a\psi_2+b\psi_3)
&=a(\psi_1,\psi_2)+b(\psi_1,\psi_3).
\end{aligned}
}
$$

### ¿Por qué es importante esta propiedad?

Porque la mecánica cuántica trabaja con amplitudes de probabilidad complejas. El producto interno debe cumplir, entre otras propiedades,

$$
(\psi,\psi)\geq 0,
$$

y

$$
(\psi,\psi)\in\mathbb R.
$$

Para comprobarlo, observemos que

$$
\begin{aligned}
(\psi,\psi)
&=
\int_{-\infty}^{\infty}
d\zeta\,\psi^*(\zeta)\psi(\zeta)
\\
&=
\int_{-\infty}^{\infty}
d\zeta\,|\psi(\zeta)|^2.
\end{aligned}
$$

La conjugación en el primer argumento garantiza que el resultado sea real y no negativo.

Esto también permite interpretar

$$
|\psi(\zeta)|^2
$$

como densidad de probabilidad en la variable continua $\zeta$, cuando la base representa los posibles resultados de una medición.

### Ejercicio 3

**Enunciado**

¿Por qué se puede afirmar que el subespacio de espectro continuo es el complemento ortogonal del subespacio de espectro discreto?

### Conceptos necesarios

Para resolver este ejercicio debemos comprender tres conceptos:

- Espectro de un operador.
- Ortogonalidad de estados propios de un operador autoadjunto.
- Descomposición ortogonal del espacio de Hilbert.

### A. Espectro de un observable

Recordemos que un observable físico se representa mediante un operador autoadjunto:

$$
\hat A=\hat A^\dagger.
$$

Sus estados propios satisfacen

$$
\hat A|a\rangle=a|a\rangle.
$$

El espectro de un operador contiene los valores para los cuales el operador no tiene un inverso acotado y definido en todo el espacio de Hilbert.

En el contexto de la mecánica cuántica, acostumbramos distinguir entre:

**Espectro discreto o puntual:** está asociado a estados propios normalizables:

$$
\hat A|a_n\rangle=a_n|a_n\rangle.
$$

Los estados propios normalizables correspondientes a valores propios diferentes son ortogonales:

$$
\langle a_m|a_n\rangle=0,
\qquad a_m\ne a_n.
$$

**Espectro continuo:** está asociado, en la representación generalizada, a estados propios que no son normalizables en el sentido usual:

$$
\hat A|a\rangle=a|a\rangle,
$$

con normalización formal

$$
\langle a'|a''\rangle=\delta(a'-a'').
$$

Un ejemplo familiar es el operador de posición, cuyo espectro es continuo.

### B. ¿Por qué los estados propios de valores propios diferentes son ortogonales?

Esta es la propiedad fundamental que necesitamos.

Consideremos un operador autoadjunto y dos estados propios:

$$
\hat A|a_m\rangle=a_m|a_m\rangle,
\qquad
\hat A|a_n\rangle=a_n|a_n\rangle.
$$

Queremos demostrar que, si $a_m\ne a_n$, entonces

$$
\langle a_m|a_n\rangle=0.
$$

**Paso 1.** Partimos de

$$
\langle a_m|\hat A|a_n\rangle.
$$

Utilizando la ecuación de valores propios de $|a_n\rangle$:

$$
\langle a_m|\hat A|a_n\rangle
=
a_n\langle a_m|a_n\rangle.
$$

**Paso 2.** Como $\hat A$ es autoadjunto, podemos trasladarlo al bra:

$$
\langle a_m|\hat A
=
a_m\langle a_m|.
$$

Aquí utilizamos que los valores propios de un operador autoadjunto son reales. Por tanto,

$$
\langle a_m|\hat A|a_n\rangle
=
a_m\langle a_m|a_n\rangle.
$$

**Paso 3.** Igualamos ambas expresiones:

$$
a_m\langle a_m|a_n\rangle
=
a_n\langle a_m|a_n\rangle.
$$

Reorganizando:

$$
(a_m-a_n)\langle a_m|a_n\rangle=0.
$$

Si los valores propios son diferentes,

$$
a_m-a_n\ne0,
$$

necesariamente

$$
\boxed{
\langle a_m|a_n\rangle=0.
}
$$

Hemos demostrado que los estados propios correspondientes a valores propios diferentes de un operador autoadjunto son ortogonales.

### C. ¿Qué significa que dos subespacios sean complementos ortogonales?

Consideremos dos subespacios de un espacio de Hilbert:

$$
\mathcal E_D,\qquad \mathcal E_C.
$$

Decimos que son ortogonales si todos los vectores de uno son ortogonales a todos los vectores del otro:

$$
\boxed{
\langle\phi_D|\phi_C\rangle=0
}
$$

para todo

$$
|\phi_D\rangle\in\mathcal E_D,
\qquad
|\phi_C\rangle\in\mathcal E_C.
$$

El complemento ortogonal de $\mathcal E_D$ se define como

$$
\boxed{
\mathcal E_D^\perp
=
\left\{
|\phi\rangle\in\mathcal H:
\langle\psi_D|\phi\rangle=0
\quad
\forall |\psi_D\rangle\in\mathcal E_D
\right\}.
}
$$

Por definición,

$$
\mathcal E_C=\mathcal E_D^\perp
$$

significa que:

- Todos los vectores de $\mathcal E_C$ son ortogonales a los de $\mathcal E_D$.
- $\mathcal E_C$ contiene todos los vectores que son ortogonales a $\mathcal E_D$.

La segunda condición es importante: no basta con que dos subespacios sean ortogonales; para que sean complementos ortogonales deben agotar el espacio de Hilbert cuando se consideran conjuntamente.

### Resolución paso a paso

**Paso 1.** Consideremos un observable autoadjunto cuyo espacio de Hilbert admite una descomposición en un sector de espectro puntual y un sector espectral continuo.

El subespacio puntual, denotado por $\mathcal E_D$, está generado por todos los estados propios normalizables del operador y sus combinaciones lineales. Si es necesario, se toma su clausura.

Un estado perteneciente a ese subespacio puede expresarse formalmente como

$$
|\psi_D\rangle
=
\sum_n c_n|a_n\rangle.
$$

Un estado del subespacio continuo puede representarse formalmente como

$$
|\psi_C\rangle
=
\int_{\sigma_C}da\,c(a)|a\rangle,
$$

donde $\sigma_C$ representa el sector continuo del espectro. Esta expresión es una representación generalizada; su interpretación rigurosa se obtiene mediante el teorema espectral.

**Paso 2.** Calculamos el producto interno entre ambos estados:

$$
\langle\psi_D|\psi_C\rangle.
$$

Sustituyendo las expresiones anteriores:

$$
\langle\psi_D|\psi_C\rangle
=
\sum_n\int_{\sigma_C}da\,
c_n^*c(a)\langle a_n|a\rangle.
$$

Si la base generalizada continua se construye en el sector ortogonal al subespacio puntual, se cumple

$$
\langle a_n|a\rangle=0.
$$

Por tanto,

$$
\langle\psi_D|\psi_C\rangle=0.
$$

**Paso 3.** La descomposición espectral permite separar cualquier estado en sus componentes puntual y continua:

$$
\boxed{
|\psi\rangle
=
|\psi_D\rangle+|\psi_C\rangle.
}
$$

La descomposición es ortogonal y única. Por ello,

$$
\mathcal H=\mathcal E_D\oplus\mathcal E_C.
$$

En consecuencia,

$$
\boxed{
\mathcal E_C=\mathcal E_D^\perp.
}
$$

### Interpretación mediante proyectores

También podemos expresar esta descomposición mediante operadores de proyección:

$$
\hat P_D+\hat P_C=\hat I,
$$

con

$$
\hat P_D\hat P_C
=
\hat P_C\hat P_D
=
0.
$$

Todo estado puede escribirse como

$$
|\psi\rangle
=
\hat P_D|\psi\rangle
+
\hat P_C|\psi\rangle.
$$

Donde

$$
|\psi_D\rangle=\hat P_D|\psi\rangle,
\qquad
|\psi_C\rangle=\hat P_C|\psi\rangle.
$$

Los proyectores seleccionan las componentes del estado pertenecientes a cada sector espectral.

### Una precisión matemática importante

La afirmación del ejercicio requiere una convención sobre qué se entiende por subespacio de espectro discreto y subespacio de espectro continuo.

En la descomposición espectral por tipo de medida, el subespacio puntual está generado por todos los estados propios normalizables. Su complemento ortogonal es el subespacio espectral continuo, que puede incluir tanto el sector absolutamente continuo como el singular continuo.

Sin embargo, en teoría espectral rigurosa, el *espectro discreto* suele definirse de manera más restrictiva: valores propios aislados y de multiplicidad finita. Puede haber valores propios incrustados dentro del soporte del espectro continuo. En ese caso, si se utiliza la definición estricta de espectro discreto, su complemento ortogonal no debe identificarse automáticamente con el conjunto de todo lo que se denomina espectro continuo.

La separación correcta para el argumento del ejercicio es la siguiente: se considera el subespacio generado por todos los estados propios normalizables y su complemento ortogonal, que constituye el sector espectral continuo en la descomposición por tipo espectral.

**Respuesta que conviene recordar:**

$$
\boxed{
\mathcal H=\mathcal E_D\oplus\mathcal E_C,
\qquad
\mathcal E_D\perp\mathcal E_C,
\qquad
\mathcal E_C=\mathcal E_D^\perp.
}
$$

La razón fundamental es el teorema espectral para operadores autoadjuntos, que permite descomponer el espacio de Hilbert en subespacios espectrales ortogonales.

### Ejercicio 4

**Enunciado**

Demuestre que la traza de un producto de operadores en una representación continua satisface

$$
\boxed{
\operatorname{Tr}[\hat A\hat B]
=
\operatorname{Tr}[\hat B\hat A].
}
$$

### Conceptos necesarios

Este ejercicio introduce dos conceptos:

- La representación de un operador en una base continua mediante su núcleo integral.
- La propiedad cíclica de la traza.

### A. ¿Qué es la traza de un operador?

En una representación matricial discreta, la traza de un operador se define como la suma de sus elementos diagonales:

$$
\operatorname{Tr}[\hat A]
=
\sum_n\langle n|\hat A|n\rangle.
$$

En una representación continua, el análogo formal es

$$
\boxed{
\operatorname{Tr}[\hat A]
=
\int_{-\infty}^{\infty}
dx\,\langle x|\hat A|x\rangle.
}
$$

La idea no cambia: sumamos las componentes diagonales, pero la suma se sustituye por una integral.

Esta expresión requiere que la traza exista. En particular, para un operador de clase traza y una representación continua adecuada, la integral de su núcleo diagonal permite calcularla. En otros casos, la expresión debe interpretarse formalmente o regularizarse.

### B. ¿Cómo representamos un operador mediante sus elementos matriciales?

En una base discreta:

$$
A_{mn}=\langle m|\hat A|n\rangle.
$$

En una base continua:

$$
\boxed{
A(x,x')=\langle x|\hat A|x'\rangle.
}
$$

La función $A(x,x')$ se denomina núcleo integral del operador.

Para cualquier estado,

$$
|\psi\rangle=\int dx'\,\psi(x')|x'\rangle,
$$

podemos calcular

$$
\begin{aligned}
\langle x|\hat A|\psi\rangle
&=
\int dx'\,\langle x|\hat A|x'\rangle\psi(x')
\\
&=
\int dx'\,A(x,x')\psi(x').
\end{aligned}
$$

Por tanto, el operador actúa sobre la función de onda mediante una integral:

$$
\boxed{
(\hat A\psi)(x)
=
\int dx'\,A(x,x')\psi(x').
}
$$

### Resolución paso a paso

Queremos demostrar

$$
\operatorname{Tr}[\hat A\hat B]
=
\operatorname{Tr}[\hat B\hat A].
$$

**Paso 1.** Aplicamos la definición de la traza en una base continua:

$$
\operatorname{Tr}[\hat A\hat B]
=
\int dx\,\langle x|\hat A\hat B|x\rangle.
$$

**Paso 2.** Introducimos la relación de completitud entre los dos operadores:

$$
\hat I=\int dy\,|y\rangle\langle y|.
$$

De esta manera,

$$
\begin{aligned}
\operatorname{Tr}[\hat A\hat B]
={}&
\int dx\,
\left\langle x\left|
\hat A
\left(\int dy\,|y\rangle\langle y|\right)
\hat B
\right|x\right\rangle.
\end{aligned}
$$

**Paso 3.** Sacamos la integral:

$$
\operatorname{Tr}[\hat A\hat B]
=
\int dx\int dy\,
\langle x|\hat A|y\rangle
\langle y|\hat B|x\rangle.
$$

Introduciendo la notación de núcleos,

$$
A(x,y)=\langle x|\hat A|y\rangle,
\qquad
B(y,x)=\langle y|\hat B|x\rangle,
$$

tenemos

$$
\boxed{
\operatorname{Tr}[\hat A\hat B]
=
\int dx\int dy\,A(x,y)B(y,x).
}
$$

**Paso 4.** Ahora calculamos la expresión del otro lado:

$$
\operatorname{Tr}[\hat B\hat A]
=
\int dy\,\langle y|\hat B\hat A|y\rangle.
$$

Introducimos nuevamente la relación de completitud:

$$
\operatorname{Tr}[\hat B\hat A]
=
\int dy\int dx\,
\langle y|\hat B|x\rangle
\langle x|\hat A|y\rangle.
$$

Es decir,

$$
\operatorname{Tr}[\hat B\hat A]
=
\int dy\int dx\,B(y,x)A(x,y).
$$

**Paso 5.** Como las entradas de los operadores son números complejos y la multiplicación de escalares es conmutativa,

$$
A(x,y)B(y,x)=B(y,x)A(x,y).
$$

Además, podemos intercambiar el orden de las variables de integración, siempre que las integrales estén bien definidas y se cumplan las condiciones de convergencia necesarias:

$$
\int dx\int dy
=
\int dy\int dx.
$$

Por tanto,

$$
\boxed{
\operatorname{Tr}[\hat A\hat B]
=
\operatorname{Tr}[\hat B\hat A].
}
$$

### Interpretación y significado

La propiedad que acabamos de demostrar se conoce como **propiedad cíclica de la traza**.

En general,

$$
\boxed{
\operatorname{Tr}[\hat A\hat B\hat C]
=
\operatorname{Tr}[\hat B\hat C\hat A]
=
\operatorname{Tr}[\hat C\hat A\hat B].
}
$$

Importante: la traza es cíclica, pero esto no significa que los operadores conmuten.

En general,

$$
\hat A\hat B\ne\hat B\hat A,
$$

aunque sí se cumple

$$
\operatorname{Tr}[\hat A\hat B]
=
\operatorname{Tr}[\hat B\hat A].
$$

**Nota matemática:** la propiedad requiere que las trazas existan. Una condición suficiente es que ambos operadores sean de Hilbert-Schmidt, de manera que sus productos sean operadores de clase traza. También se cumple, por ejemplo, cuando uno de los operadores es acotado y el otro es de clase traza. En los cálculos formales de mecánica cuántica se suelen asumir las condiciones de convergencia necesarias.

### Ejercicio 5

**Enunciado**

Sea $\hat\zeta$ un observable que constituye por sí solo un CCOC, es decir, un conjunto completo de observables compatibles. Su espectro puede ser discreto y continuo. Sea $\hat A$ otro observable compatible con $\hat\zeta$.

Justifique que $\hat A$ es diagonal en la base de kets propios de $\hat\zeta$, hecho que se puede expresar de manera general mediante

$$
\langle\zeta_i|\hat A|\zeta_j\rangle
=
c_i\delta_{ij}
$$

y

$$
\langle\zeta'|\hat A|\zeta''\rangle
=
c(\zeta')\delta(\zeta'-\zeta'').
$$

### Conceptos necesarios

Este ejercicio utiliza los conceptos de:

- Observables compatibles.
- Conmutadores.
- Conjuntos completos de observables compatibles (CCOC).
- Matrices diagonales.
- Espacios propios y degeneración.

Vamos por partes.

### A. Observables compatibles

Dos observables $\hat A$ y $\hat\zeta$ son compatibles cuando sus operadores conmutan:

$$
\boxed{
[\hat A,\hat\zeta]=0.
}
$$

Donde

$$
[\hat A,\hat\zeta]
=
\hat A\hat\zeta-\hat\zeta\hat A.
$$

La compatibilidad tiene una interpretación física: bajo las condiciones matemáticas apropiadas, podemos construir estados propios simultáneos de ambos observables. Es decir, podemos encontrar estados que satisfagan

$$
\hat A|\psi\rangle=a|\psi\rangle
$$

y

$$
\hat\zeta|\psi\rangle=\zeta|\psi\rangle.
$$

Esto permite realizar mediciones compatibles sin que la medición de uno impida conocer el resultado del otro.

### B. ¿Qué significa que $\hat\zeta$ sea un CCOC en sí mismo?

CCOC significa conjunto completo de observables compatibles.

La palabra *completo* significa que los observables del conjunto permiten identificar unívocamente los estados propios mediante sus valores propios.

Si $\hat\zeta$ constituye por sí solo un CCOC, entonces no hay degeneración sin resolver: sus subespacios propios son unidimensionales, en el sentido apropiado para la representación considerada.

En otras palabras, conocer el valor propio identifica completamente el estado propio correspondiente.

Esta condición será esencial para demostrar que $\hat A$ es diagonal.

### C. ¿Qué significa que un operador sea diagonal en una base?

En una base discreta, un operador es diagonal cuando

$$
\langle\zeta_i|\hat A|\zeta_j\rangle=0
\qquad \text{si }i\ne j.
$$

Por tanto, su representación matricial tiene la forma

$$
\begin{pmatrix}
c_1&0&0&\cdots\\
0&c_2&0&\cdots\\
0&0&c_3&\cdots\\
\vdots&\vdots&\vdots&\ddots
\end{pmatrix}.
$$

En una base continua, la diagonalidad se expresa mediante una delta de Dirac:

$$
\langle\zeta'|\hat A|\zeta''\rangle
=
c(\zeta')\delta(\zeta'-\zeta'').
$$

La delta obliga a que las dos etiquetas coincidan. El núcleo del operador no tiene elementos que conecten estados con etiquetas diferentes.

### Resolución paso a paso

Primero demostraremos la diagonalidad para el espectro discreto. Después generalizaremos al continuo.

### A. Demostración para el espectro discreto

**Paso 1.** Consideramos los estados propios de $\hat\zeta$:

$$
\hat\zeta|\zeta_i\rangle
=
\zeta_i|\zeta_i\rangle.
$$

**Paso 2.** Puesto que $\hat A$ es compatible con $\hat\zeta$,

$$
[\hat A,\hat\zeta]=0.
$$

Por tanto,

$$
\hat A\hat\zeta
=
\hat\zeta\hat A.
$$

**Paso 3.** Actuamos con ambos lados sobre el estado propio $|\zeta_i\rangle$:

$$
\hat A\hat\zeta|\zeta_i\rangle
=
\hat\zeta\hat A|\zeta_i\rangle.
$$

Utilizando que

$$
\hat\zeta|\zeta_i\rangle
=
\zeta_i|\zeta_i\rangle,
$$

obtenemos

$$
\zeta_i\hat A|\zeta_i\rangle
=
\hat\zeta\hat A|\zeta_i\rangle.
$$

Reorganizando:

$$
\hat\zeta\left(\hat A|\zeta_i\rangle\right)
=
\zeta_i\left(\hat A|\zeta_i\rangle\right).
$$

**Paso 4.** Observamos algo fundamental: el vector

$$
\hat A|\zeta_i\rangle
$$

también es un estado propio de $\hat\zeta$, con el mismo valor propio $\zeta_i$.

Como $\hat\zeta$ constituye por sí solo un CCOC, el estado propio correspondiente a $\zeta_i$ es único, salvo un factor multiplicativo.

Por tanto,

$$
\boxed{
\hat A|\zeta_i\rangle
=
c_i|\zeta_i\rangle.
}
$$

Esto demuestra que los estados propios de $\hat\zeta$ también son estados propios de $\hat A$.

**Paso 5.** Calculamos los elementos matriciales:

$$
\langle\zeta_i|\hat A|\zeta_j\rangle.
$$

Sustituimos el resultado anterior:

$$
\langle\zeta_i|\hat A|\zeta_j\rangle
=
c_j\langle\zeta_i|\zeta_j\rangle.
$$

Como los estados están normalizados ortogonalmente,

$$
\langle\zeta_i|\zeta_j\rangle
=
\delta_{ij}.
$$

Entonces,

$$
\boxed{
\langle\zeta_i|\hat A|\zeta_j\rangle
=
c_j\delta_{ij}.
}
$$

Como la delta de Kronecker solo es distinta de cero cuando $i=j$, también podemos escribir

$$
\boxed{
\langle\zeta_i|\hat A|\zeta_j\rangle
=
c_i\delta_{ij}.
}
$$

### B. Demostración para el espectro continuo

Repetimos esencialmente el mismo argumento.

**Paso 1.** Consideramos los estados propios generalizados:

$$
\hat\zeta|\zeta'\rangle
=
\zeta'|\zeta'\rangle.
$$

**Paso 2.** Utilizamos la compatibilidad:

$$
[\hat A,\hat\zeta]=0.
$$

Así,

$$
\hat A\hat\zeta|\zeta'\rangle
=
\hat\zeta\hat A|\zeta'\rangle.
$$

Sustituyendo la ecuación de valores propios:

$$
\zeta'\hat A|\zeta'\rangle
=
\hat\zeta\hat A|\zeta'\rangle.
$$

Por tanto,

$$
\hat\zeta\left(\hat A|\zeta'\rangle\right)
=
\zeta'\left(\hat A|\zeta'\rangle\right).
$$

**Paso 3.** Como $\hat\zeta$ es un CCOC en sí mismo, el estado propio generalizado correspondiente a $\zeta'$ está determinado unívocamente, salvo un factor multiplicativo.

En consecuencia,

$$
\boxed{
\hat A|\zeta'\rangle
=
c(\zeta')|\zeta'\rangle.
}
$$

**Paso 4.** Calculamos los elementos matriciales:

$$
\langle\zeta'|\hat A|\zeta''\rangle.
$$

Aplicando la ecuación anterior:

$$
\langle\zeta'|\hat A|\zeta''\rangle
=
c(\zeta'')
\langle\zeta'|\zeta''\rangle.
$$

La ortogonalidad de los estados propios generalizados establece que

$$
\langle\zeta'|\zeta''\rangle
=
\delta(\zeta'-\zeta'').
$$

Por tanto,

$$
\boxed{
\langle\zeta'|\hat A|\zeta''\rangle
=
c(\zeta'')\delta(\zeta'-\zeta'').
}
$$

Por la propiedad de selección de la delta,

$$
c(\zeta'')\delta(\zeta'-\zeta'')
=
c(\zeta')\delta(\zeta'-\zeta'').
$$

Finalmente,

$$
\boxed{
\langle\zeta'|\hat A|\zeta''\rangle
=
c(\zeta')\delta(\zeta'-\zeta'').
}
$$

### Interpretación

¿Qué acabamos de demostrar?

Que si $\hat A$ conmuta con $\hat\zeta$ y este último observable es completo por sí solo, entonces ambos operadores comparten su base de estados propios.

En consecuencia, representar $\hat A$ en la base propia de $\hat\zeta$ produce una matriz diagonal en el sector discreto y un núcleo diagonal en el sector continuo.

La diferencia es solamente la forma de expresar la diagonalidad:

$$
\boxed{
\begin{aligned}
\text{Espectro discreto:}\qquad
&A_{ij}=c_i\delta_{ij},
\\[2mm]
\text{Espectro continuo:}\qquad
&A(\zeta',\zeta'')
=c(\zeta')\delta(\zeta'-\zeta'').
\end{aligned}
}
$$

Una precisión: si $\hat\zeta$ tuviera degeneración, la compatibilidad por sí sola no garantizaría que $\hat A$ fuera diagonal en cualquier base de estados propios de $\hat\zeta$. $\hat A$ podría mezclar estados dentro de un mismo subespacio degenerado. La condición de que $\hat\zeta$ sea un CCOC por sí solo es precisamente lo que elimina esa posibilidad.

Para operadores no acotados, como algunos observables de la mecánica cuántica, la afirmación rigurosa requiere además condiciones sobre sus dominios y su conmutación fuerte. En el tratamiento formal habitual se utiliza la condición de conmutación indicada en el enunciado.

### Ejercicio 6

**Enunciado**

Considere un sistema con dos observables compatibles que forman el CCOC

$$
\{\hat A,\hat F\},
$$

donde el primer observable posee espectro discreto y finito, mientras que el segundo posee espectro continuo.

Se pide:

- Encontrar la representación de cualquier ket arbitrario en la base de kets propios simultáneos del CCOC.
- Expresar la representación de los operadores $\hat A$ y $\hat F$ en su base de kets propios.
- Representar otro operador arbitrario no compatible con el CCOC y justificar el resultado.

### Conceptos necesarios

Este es uno de los ejercicios más importantes de la lista porque combina las representaciones discreta y continua en un mismo espacio de estados.

Vamos a utilizar:

- Sistemas con varios grados de libertad.
- Estados propios simultáneos.
- Bases mixtas (discretas-continuas).
- Relaciones de completitud.
- Representaciones matriciales e integrales de operadores.

### A. Dos grados de libertad y dos observables compatibles

Un grado de libertad representa una variable independiente necesaria para describir el estado de un sistema.

Por ejemplo, una partícula tridimensional tiene tres grados de libertad asociados a sus coordenadas espaciales:

$$
(x,y,z).
$$

En este ejercicio tenemos dos observables compatibles, $\hat A$ y $\hat F$, que permiten etiquetar los estados de una base conjunta. El primero tiene un espectro discreto y finito:

$$
\hat A|a_n,f\rangle=a_n|a_n,f\rangle,
$$

con

$$
n=1,2,\ldots,N.
$$

El segundo tiene un espectro continuo:

$$
\hat F|a_n,f\rangle=f|a_n,f\rangle.
$$

Como forman un CCOC, los estados propios simultáneos permiten identificar unívocamente los estados del sistema.

Los denotaremos mediante

$$
\boxed{
|a_n,f\rangle.
}
$$

Estos estados satisfacen

$$
\hat A|a_n,f\rangle
=
a_n|a_n,f\rangle,
$$

y

$$
\hat F|a_n,f\rangle
=
f|a_n,f\rangle.
$$

### B. Ortonormalidad de la base mixta

Como el primer índice es discreto y el segundo continuo, su normalización combina la delta de Kronecker y la delta de Dirac:

$$
\boxed{
\langle a_n,f|a_m,g\rangle
=
\delta_{nm}\delta(f-g).
}
$$

Observemos las dos condiciones que aparecen:

- $\delta_{nm}$ exige que los índices discretos coincidan.
- $\delta(f-g)$ expresa la ortogonalidad generalizada de las etiquetas continuas.

### C. Relación de completitud

En una base puramente discreta teníamos

$$
\sum_n|a_n\rangle\langle a_n|=\hat I.
$$

En una base puramente continua:

$$
\int df\,|f\rangle\langle f|=\hat I.
$$

En una base mixta, combinamos ambas operaciones:

$$
\boxed{
\sum_{n=1}^N
\int_{\sigma_F}df\,
|a_n,f\rangle\langle a_n,f|
=
\hat I.
}
$$

Aquí $\sigma_F$ representa el dominio del espectro continuo de $\hat F$. Si dicho espectro es toda la recta real, se puede sustituir $\sigma_F$ por $(-\infty,\infty)$.

Esta expresión será la herramienta principal de los tres apartados.

### Apartado 1. Representación de un ket arbitrario

Queremos encontrar la representación de un estado arbitrario en la base mixta.

**Paso 1.** Partimos de la relación de completitud:

$$
\hat I
=
\sum_{n=1}^N
\int_{\sigma_F}df\,
|a_n,f\rangle\langle a_n,f|.
$$

**Paso 2.** Aplicamos la identidad sobre el estado:

$$
|\psi\rangle
=
\hat I|\psi\rangle.
$$

Sustituyendo:

$$
|\psi\rangle
=
\sum_{n=1}^N
\int_{\sigma_F}df\,
|a_n,f\rangle
\langle a_n,f|\psi\rangle.
$$

**Paso 3.** Definimos la función de onda correspondiente a la base mixta:

$$
\boxed{
\psi_n(f)
=
\langle a_n,f|\psi\rangle.
}
$$

Esta función depende de una variable continua $f$ y de un índice discreto $n$.

**Paso 4.** Sustituimos:

$$
\boxed{
|\psi\rangle
=
\sum_{n=1}^N
\int_{\sigma_F}df\,
\psi_n(f)|a_n,f\rangle.
}
$$

Este es el resultado del primer apartado.

### Interpretación

En una base discreta, un estado se describe mediante una colección de números:

$$
|\psi\rangle=\sum_n c_n|a_n\rangle.
$$

En una base continua, se describe mediante una función:

$$
|\psi\rangle=\int df\,\psi(f)|f\rangle.
$$

En este ejercicio necesitamos ambas cosas simultáneamente:

$$
\boxed{
|\psi\rangle
=
\sum_n\int_{\sigma_F}df\,
\psi_n(f)|a_n,f\rangle.
}
$$

Por cada valor del índice discreto tenemos una función de onda diferente.

**Normalización del estado**

Si el estado está normalizado,

$$
\langle\psi|\psi\rangle=1,
$$

entonces

$$
\boxed{
\sum_{n=1}^N
\int_{\sigma_F}df\,|\psi_n(f)|^2=1.
}
$$

Esta expresión representa la suma de las probabilidades asociadas a todos los sectores discretos y continuos.

### Apartado 2. Representación de los operadores $\hat A$ y $\hat F$

Queremos encontrar los elementos matriciales

$$
\langle a_n,f|\hat A|a_m,g\rangle
$$

y

$$
\langle a_n,f|\hat F|a_m,g\rangle.
$$

### A. Representación del operador $\hat A$

**Paso 1.** Utilizamos su ecuación de valores propios:

$$
\hat A|a_m,g\rangle
=
a_m|a_m,g\rangle.
$$

**Paso 2.** Calculamos el elemento matricial:

$$
\langle a_n,f|\hat A|a_m,g\rangle.
$$

Sustituimos:

$$
\langle a_n,f|\hat A|a_m,g\rangle
=
a_m\langle a_n,f|a_m,g\rangle.
$$

**Paso 3.** Utilizamos la ortonormalidad:

$$
\langle a_n,f|a_m,g\rangle
=
\delta_{nm}\delta(f-g).
$$

Obtenemos

$$
\boxed{
\langle a_n,f|\hat A|a_m,g\rangle
=
a_m\delta_{nm}\delta(f-g).
}
$$

Como la delta de Kronecker obliga a que $n=m$, podemos expresar el resultado como

$$
\boxed{
\langle a_n,f|\hat A|a_m,g\rangle
=
a_n\delta_{nm}\delta(f-g).
}
$$

### B. Representación del operador $\hat F$

Repetimos el mismo procedimiento.

**Paso 1.** Utilizamos la ecuación de valores propios:

$$
\hat F|a_m,g\rangle
=
g|a_m,g\rangle.
$$

**Paso 2.** Calculamos:

$$
\langle a_n,f|\hat F|a_m,g\rangle
=
g\langle a_n,f|a_m,g\rangle.
$$

**Paso 3.** Sustituimos la normalización:

$$
\langle a_n,f|\hat F|a_m,g\rangle
=
g\delta_{nm}\delta(f-g).
$$

Por la propiedad de selección de la delta,

$$
g\delta(f-g)=f\delta(f-g).
$$

Por tanto,

$$
\boxed{
\langle a_n,f|\hat F|a_m,g\rangle
=
f\delta_{nm}\delta(f-g).
}
$$

### C. Representación conjunta de los dos operadores

Hemos obtenido

$$
\boxed{
A_{nm}(f,g)
=
a_n\delta_{nm}\delta(f-g)
}
$$

y

$$
\boxed{
F_{nm}(f,g)
=
f\delta_{nm}\delta(f-g).
}
$$

Ambos operadores son diagonales en la base de kets propios simultáneos.

Podemos visualizar su estructura de la siguiente forma:

$$
\hat A
\longleftrightarrow
\begin{pmatrix}
a_1&0&\cdots&0\\
0&a_2&\cdots&0\\
\vdots&\vdots&\ddots&\vdots\\
0&0&\cdots&a_N
\end{pmatrix},
$$

donde cada elemento diagonal actúa sobre la variable continua $f$ mediante multiplicación por $a_n$.

En cambio, $\hat F$ actúa multiplicando cada componente por la variable continua:

$$
(\hat F\psi)_n(f)=f\psi_n(f).
$$

Análogamente,

$$
(\hat A\psi)_n(f)=a_n\psi_n(f).
$$

Estas dos expresiones son particularmente útiles: describen cómo actúan los observables directamente sobre las funciones de onda.

### Apartado 3. Representación de un operador arbitrario no compatible

Ahora consideremos un operador arbitrario $\hat O$ que no es compatible con el CCOC formado por $\hat A$ y $\hat F$.

Queremos encontrar su representación en la misma base.

### A. Definición de sus elementos matriciales

Definimos

$$
\boxed{
O_{nm}(f,g)
=
\langle a_n,f|\hat O|a_m,g\rangle.
}
$$

Esta función contiene toda la información sobre el operador en la base mixta.

A diferencia de $\hat A$ y $\hat F$, no podemos suponer que los elementos matriciales sean diagonales.

### B. Desarrollo mediante la relación de completitud

**Paso 1.** Insertamos la identidad a ambos lados del operador:

$$
\hat O=\hat I\hat O\hat I.
$$

**Paso 2.** Sustituimos la relación de completitud:

$$
\begin{aligned}
\hat O
={}&
\left(
\sum_n\int_{\sigma_F}df\,
|a_n,f\rangle\langle a_n,f|
\right)
\\
&\times\hat O
\left(
\sum_m\int_{\sigma_F}dg\,
|a_m,g\rangle\langle a_m,g|
\right).
\end{aligned}
$$

**Paso 3.** Distribuimos las sumas y las integrales:

$$
\begin{aligned}
\hat O
={}&
\sum_{n,m}
\int_{\sigma_F}df\int_{\sigma_F}dg\,
|a_n,f\rangle
\\
&\times
\langle a_n,f|\hat O|a_m,g\rangle
\langle a_m,g|.
\end{aligned}
$$

**Paso 4.** Sustituimos la definición del elemento matricial:

$$
\boxed{
\hat O
=
\sum_{n,m}
\int_{\sigma_F}df\int_{\sigma_F}dg\,
O_{nm}(f,g)
|a_n,f\rangle\langle a_m,g|.
}
$$

Esta es la representación general de un operador arbitrario en la base mixta.

### C. ¿Qué significa que el operador no sea compatible?

Para que $\hat O$ sea compatible con ambos observables tendría que cumplir

$$
[\hat O,\hat A]=0
$$

y

$$
[\hat O,\hat F]=0.
$$

En tal caso, y puesto que $\{\hat A,\hat F\}$ es un CCOC, el operador sería diagonal en la base conjunta:

$$
\boxed{
O_{nm}(f,g)
=
o_n(f)\delta_{nm}\delta(f-g).
}
$$

Pero el enunciado establece que $\hat O$ no es compatible con el CCOC.

Por consiguiente, en general, su núcleo no tendrá la forma diagonal anterior:

$$
\boxed{
O_{nm}(f,g)
\ne
o_n(f)\delta_{nm}\delta(f-g).
}
$$

Esto significa que puede tener elementos que conecten diferentes valores de los índices discretos y/o diferentes valores de las variables continuas.

Por ejemplo, pueden aparecer términos con

$$
n\ne m,
$$

o contribuciones que no estén concentradas en

$$
f=g.
$$

### D. ¿Cómo actúa el operador arbitrario sobre una función de onda?

Tenemos

$$
|\psi\rangle
=
\sum_m\int_{\sigma_F}dg\,
\psi_m(g)|a_m,g\rangle.
$$

Aplicamos $\hat O$:

$$
\hat O|\psi\rangle
=
\sum_m\int_{\sigma_F}dg\,
\psi_m(g)\hat O|a_m,g\rangle.
$$

Para conocer la función de onda resultante, proyectamos sobre $\langle a_n,f|$:

$$
\langle a_n,f|\hat O|\psi\rangle
=
\sum_m\int_{\sigma_F}dg\,
\langle a_n,f|\hat O|a_m,g\rangle
\psi_m(g).
$$

Definiendo

$$
(\hat O\psi)_n(f)
=
\langle a_n,f|\hat O|\psi\rangle,
$$

obtenemos

$$
\boxed{
(\hat O\psi)_n(f)
=
\sum_{m=1}^N
\int_{\sigma_F}dg\,
O_{nm}(f,g)\psi_m(g).
}
$$

Observemos que este operador mezcla, en general, las diferentes componentes de la función de onda.

### Comparación final de las representaciones

| Operador | Elemento matricial en la base mixta |
| -------- | ----------------------------------- |
| $\hat A$ | $a_n\delta_{nm}\delta(f-g)$ |
| $\hat F$ | $f\delta_{nm}\delta(f-g)$ |
| $\hat O$ arbitrario no compatible | $O_{nm}(f,g)$, generalmente no diagonal |

**Conclusión del ejercicio:**

La representación general de cualquier estado es

$$
\boxed{
|\psi\rangle
=
\sum_{n=1}^{N}\int_{\sigma_F}df\,
\psi_n(f)|a_n,f\rangle.
}
$$

Los operadores que constituyen el CCOC son diagonales:

$$
\boxed{
\begin{aligned}
\langle a_n,f|\hat A|a_m,g\rangle
&=
a_n\delta_{nm}\delta(f-g),
\\
\langle a_n,f|\hat F|a_m,g\rangle
&=
f\delta_{nm}\delta(f-g).
\end{aligned}
}
$$

Un operador arbitrario está representado por un núcleo integral general:

$$
\boxed{
\hat O
=
\sum_{n,m}\int_{\sigma_F}df\,dg\,
O_{nm}(f,g)
|a_n,f\rangle\langle a_m,g|.
}
$$

### Ejercicio 7

**Enunciado**

Demuestre las siguientes propiedades de la función de distribución delta de Dirac:

$$
\begin{aligned}
\text{(a)}\quad &\delta(x)=\delta(-x),\\[1mm]
\text{(b)}\quad &\delta(ax)=\frac{1}{|a|}\delta(x),\\[1mm]
\text{(c)}\quad &x\delta(x)=0,\\[1mm]
\text{(d)}\quad &
\int_{-\infty}^{\infty}dx\,
f(x)\delta(x-x')=f(x'),\\[1mm]
\text{(e)}\quad &
f(x)\delta(x-x')=f(x')\delta(x-x').
\end{aligned}
$$

En el apartado (b) se debe asumir $a\ne0$.

### Conceptos necesarios

Este ejercicio requiere comprender qué es la delta de Dirac y por qué se considera una distribución y no una función ordinaria.

### A. ¿Qué es la delta de Dirac?

La delta de Dirac se representa mediante

$$
\delta(x).
$$

Intuitivamente, se piensa como un objeto que cumple:

$$
\delta(x)=0,\qquad x\ne0,
$$

y

$$
\int_{-\infty}^{\infty}\delta(x)\,dx=1.
$$

Una interpretación informal muy utilizada es que se trata de un pico infinitamente estrecho, concentrado en $x=0$, cuya área es igual a uno.

No obstante, matemáticamente la delta no es una función ordinaria. Es una distribución, es decir, un objeto definido por su acción sobre funciones de prueba.

Su propiedad fundamental es

$$
\boxed{
\int_{-\infty}^{\infty}
f(x)\delta(x-x')\,dx=f(x').
}
$$

La delta selecciona el valor de la función en el punto donde está concentrada.

Esta propiedad también permite entender por qué la delta aparece en las bases continuas:

$$
\langle x|x'\rangle=\delta(x-x').
$$

### (a) Demostrar que $\delta(x)=\delta(-x)$

Queremos demostrar que la delta de Dirac es una distribución par.

**Paso 1.** Consideramos la integral

$$
I=
\int_{-\infty}^{\infty}
f(x)\delta(-x)\,dx,
$$

donde $f$ es una función de prueba.

**Paso 2.** Realizamos el cambio de variable

$$
u=-x.
$$

Entonces,

$$
x=-u,
\qquad
dx=-du.
$$

Por tanto,

$$
I=
-\int_{\infty}^{-\infty}
f(-u)\delta(u)\,du.
$$

**Paso 3.** Invertimos los límites de integración:

$$
I=
\int_{-\infty}^{\infty}
f(-u)\delta(u)\,du.
$$

**Paso 4.** Aplicamos la propiedad de selección:

$$
I=f(-0)=f(0).
$$

Pero sabemos que

$$
\int_{-\infty}^{\infty}
f(x)\delta(x)\,dx=f(0).
$$

Por tanto,

$$
\int_{-\infty}^{\infty}
f(x)\delta(-x)\,dx
=
\int_{-\infty}^{\infty}
f(x)\delta(x)\,dx.
$$

Como ambas distribuciones producen el mismo resultado para cualquier función de prueba,

$$
\boxed{
\delta(-x)=\delta(x).
}
$$

**Interpretación:** la delta de Dirac es una distribución par, igual que la función coseno:

$$
\cos(-x)=\cos(x).
$$

### (b) Demostrar que $\delta(ax)=\frac{1}{|a|}\delta(x)$

Esta es la propiedad de escalamiento de la delta.

Debemos asumir que

$$
a\ne0.
$$

**Paso 1.** Consideramos

$$
I=
\int_{-\infty}^{\infty}
f(x)\delta(ax)\,dx.
$$

**Paso 2.** Realizamos el cambio de variable

$$
u=ax.
$$

Entonces,

$$
x=\frac{u}{a}.
$$

Al transformar el elemento diferencial y tener en cuenta la orientación de los límites, aparece el valor absoluto del jacobiano:

$$
dx=\frac{du}{|a|}.
$$

Por tanto,

$$
I=
\frac{1}{|a|}
\int_{-\infty}^{\infty}
f\left(\frac{u}{a}\right)
\delta(u)\,du.
$$

**Paso 3.** Aplicamos la propiedad de selección:

$$
I=
\frac{1}{|a|}
f\left(\frac{0}{a}\right).
$$

Como

$$
f\left(\frac{0}{a}\right)=f(0),
$$

obtenemos

$$
I=\frac{1}{|a|}f(0).
$$

Pero

$$
f(0)=
\int_{-\infty}^{\infty}
f(x)\delta(x)\,dx.
$$

Por tanto,

$$
\int_{-\infty}^{\infty}
f(x)\delta(ax)\,dx
=
\frac{1}{|a|}
\int_{-\infty}^{\infty}
f(x)\delta(x)\,dx.
$$

Así,

$$
\boxed{
\delta(ax)=\frac{1}{|a|}\delta(x),
\qquad a\ne0.
}
$$

### ¿Por qué aparece el valor absoluto?

Porque al realizar el cambio de variable $u=ax$, el signo de $a$ puede invertir los límites de integración.

El elemento de volumen se transforma según el valor absoluto del jacobiano:

$$
dx=\frac{du}{|a|}.
$$

No podemos omitir el valor absoluto.

### (c) Demostrar que $x\delta(x)=0$

**Paso 1.** Consideramos la acción de la distribución sobre una función de prueba:

$$
I=
\int_{-\infty}^{\infty}
f(x)x\delta(x)\,dx.
$$

**Paso 2.** Reorganizamos:

$$
I=
\int_{-\infty}^{\infty}
xf(x)\delta(x)\,dx.
$$

**Paso 3.** Aplicamos la propiedad de selección:

$$
I=0\cdot f(0).
$$

Por tanto,

$$
I=0.
$$

Como esto se cumple para cualquier función de prueba,

$$
\boxed{
x\delta(x)=0.
}
$$

**Interpretación:** la delta está concentrada en $x=0$. Al multiplicarla por $x$, estamos multiplicando su contribución por cero.

Una generalización importante es

$$
\boxed{
g(x)\delta(x)=g(0)\delta(x),
}
$$

siempre que $g$ sea suficientemente regular en el origen.

### (d) Demostrar que

$$
\int_{-\infty}^{\infty}
dx\,f(x)\delta(x-x')=f(x').
$$

Esta propiedad es precisamente la propiedad de selección de la delta de Dirac.

Sin embargo, podemos comprenderla desde la idea de concentración de la distribución.

**Paso 1.** Consideramos

$$
I=
\int_{-\infty}^{\infty}
dx\,f(x)\delta(x-x').
$$

**Paso 2.** La delta de Dirac selecciona el punto donde

$$
x-x'=0.
$$

Por tanto, su contribución está concentrada en

$$
x=x'.
$$

**Paso 3.** En el punto donde está concentrada, la función toma el valor

$$
f(x').
$$

Como el área total de la delta es uno,

$$
I=f(x')\cdot1.
$$

Finalmente,

$$
\boxed{
\int_{-\infty}^{\infty}
dx\,f(x)\delta(x-x')=f(x').
}
$$

Esta propiedad es la más importante de todas las propiedades de la delta.

### (e) Demostrar que

$$
f(x)\delta(x-x')=f(x')\delta(x-x').
$$

En este caso no estamos integrando, sino estableciendo una igualdad entre distribuciones.

**Paso 1.** Consideramos la acción del lado izquierdo sobre una función de prueba $g(x)$:

$$
I_1=
\int_{-\infty}^{\infty}
dx\,g(x)f(x)\delta(x-x').
$$

**Paso 2.** Aplicamos la propiedad de selección:

$$
I_1=g(x')f(x').
$$

**Paso 3.** Consideramos ahora el lado derecho:

$$
I_2=
\int_{-\infty}^{\infty}
dx\,g(x)f(x')\delta(x-x').
$$

Como $f(x')$ es constante respecto a la variable de integración $x$, podemos sacarla:

$$
I_2=
f(x')
\int_{-\infty}^{\infty}
dx\,g(x)\delta(x-x').
$$

**Paso 4.** Nuevamente aplicamos la propiedad de selección:

$$
I_2=f(x')g(x').
$$

Por tanto,

$$
I_1=I_2.
$$

Como ambos lados generan el mismo resultado para cualquier función de prueba,

$$
\boxed{
f(x)\delta(x-x')
=
f(x')\delta(x-x').
}
$$

### Resumen del ejercicio 7

| Propiedad | Significado |
| --------- | ----------- |
| $\delta(-x)=\delta(x)$ | La delta es par. |
| $\delta(ax)=\frac{1}{|a|}\delta(x)$ | La delta cambia con el jacobiano de una transformación de escala. |
| $x\delta(x)=0$ | La delta está concentrada en el origen. |
| $\int dx\,f(x)\delta(x-x')=f(x')$ | La delta selecciona el valor de la función en $x'$. |
| $f(x)\delta(x-x')=f(x')\delta(x-x')$ | Dentro del producto con la delta, la función se puede evaluar en el punto de concentración. |

**Observación:** estas igualdades se entienden en sentido distributivo, no necesariamente como igualdades de funciones ordinarias punto por punto.

### Ejercicio 8

**Enunciado**

El producto de Kronecker entre dos matrices

$$
M=A\otimes B
$$

está definido en términos de los elementos matriciales como

$$
M_{ij,kl}=A_{ik}B_{jl}.
$$

Las filas de $M$ están indexadas por la pareja $(i,j)$ y sus columnas por la pareja $(k,l)$.

Demuestre que

$$
\boxed{
\operatorname{Tr}[M]
=
\operatorname{Tr}[A]\operatorname{Tr}[B].
}
$$

### Conceptos necesarios

Este ejercicio introduce el producto tensorial o producto de Kronecker entre matrices.

Es una operación muy utilizada en mecánica cuántica, especialmente para representar sistemas compuestos y operadores que actúan sobre distintos subsistemas.

### A. ¿Qué es el producto de Kronecker?

Sean dos matrices:

$$
A=
\begin{pmatrix}
a_{11}&a_{12}\\
a_{21}&a_{22}
\end{pmatrix},
\qquad
B=
\begin{pmatrix}
b_{11}&b_{12}\\
b_{21}&b_{22}
\end{pmatrix}.
$$

Su producto de Kronecker se define como

$$
A\otimes B
=
\begin{pmatrix}
a_{11}B&a_{12}B\\
a_{21}B&a_{22}B
\end{pmatrix}.
$$

Es decir, cada elemento de $A$ multiplica a toda la matriz $B$.

El resultado es una matriz de dimensión

$$
(mn)\times(mn),
$$

si $A$ tiene dimensión $m\times m$ y $B$ tiene dimensión $n\times n$.

### B. ¿Qué significa la traza?

La traza de una matriz cuadrada es la suma de sus elementos diagonales:

$$
\boxed{
\operatorname{Tr}[A]
=
\sum_i A_{ii}.
}
$$

Por ejemplo,

$$
A=
\begin{pmatrix}
2&3\\
5&7
\end{pmatrix}
$$

tiene traza

$$
\operatorname{Tr}[A]=2+7=9.
$$

### Resolución paso a paso

Queremos demostrar que

$$
\operatorname{Tr}[A\otimes B]
=
\operatorname{Tr}[A]\operatorname{Tr}[B].
$$

**Paso 1.** Utilizamos la definición de la traza:

$$
\operatorname{Tr}[M]
=
\sum_{\text{índices de fila}}\text{elementos diagonales}.
$$

Como las filas están indexadas por la pareja $(i,j)$, debemos sumar sobre ambos índices:

$$
\operatorname{Tr}[M]
=
\sum_{i,j}M_{ij,ij}.
$$

**Paso 2.** Utilizamos la definición del producto de Kronecker:

$$
M_{ij,kl}=A_{ik}B_{jl}.
$$

Para calcular los elementos de la diagonal, hacemos coincidir los índices de fila y columna:

$$
k=i,
\qquad
l=j.
$$

Por tanto,

$$
M_{ij,ij}=A_{ii}B_{jj}.
$$

**Paso 3.** Sustituimos esta expresión en la traza:

$$
\operatorname{Tr}[M]
=
\sum_{i,j}A_{ii}B_{jj}.
$$

**Paso 4.** Podemos separar las sumas porque cada factor depende de un índice diferente:

$$
\operatorname{Tr}[M]
=
\left(\sum_i A_{ii}\right)
\left(\sum_j B_{jj}\right).
$$

**Paso 5.** Reconocemos las trazas de las matrices originales:

$$
\sum_i A_{ii}=\operatorname{Tr}[A],
$$

$$
\sum_j B_{jj}=\operatorname{Tr}[B].
$$

Finalmente,

$$
\boxed{
\operatorname{Tr}[A\otimes B]
=
\operatorname{Tr}[A]\operatorname{Tr}[B].
}
$$

### Interpretación en mecánica cuántica

El producto de Kronecker aparece naturalmente cuando describimos sistemas compuestos.

Consideremos un sistema compuesto por dos subsistemas, con espacios de Hilbert

$$
\mathcal H=\mathcal H_A\otimes\mathcal H_B.
$$

Un operador que actúa independientemente sobre ambos subsistemas puede representarse como

$$
\hat M=\hat A\otimes\hat B.
$$

Su traza satisface

$$
\boxed{
\operatorname{Tr}_{\mathcal H_A\otimes\mathcal H_B}
[\hat A\otimes\hat B]
=
\operatorname{Tr}_{\mathcal H_A}[\hat A]\,
\operatorname{Tr}_{\mathcal H_B}[\hat B].
}
$$

Esto resulta especialmente útil al estudiar matrices de densidad, sistemas de partículas compuestas y operaciones de traza parcial.

Por ejemplo, para la matriz identidad de un sistema compuesto:

$$
\hat I_{AB}
=
\hat I_A\otimes\hat I_B,
$$

y si las dimensiones de los espacios son $d_A$ y $d_B$, respectivamente,

$$
\operatorname{Tr}[\hat I_{AB}]
=
d_Ad_B.
$$

---

## 3. Resumen general de la lista

La lista completa gira alrededor de una idea: la representación continua conserva la estructura matemática de la representación discreta, pero reemplaza las sumas por integrales y las deltas de Kronecker por deltas de Dirac.

Conviene reunir los resultados principales.

### 3.1. Producto interno

$$
\boxed{
\langle\alpha|\beta\rangle
=
\int_{-\infty}^{\infty}
d\zeta\,\psi_\alpha^*(\zeta)\psi_\beta(\zeta).
}
$$

Este producto es antilineal en el primer argumento y lineal en el segundo.

### 3.2. Descomposición espectral

Bajo la hipótesis de una separación completa entre el subespacio puntual y el subespacio espectral continuo:

$$
\boxed{
\mathcal H=\mathcal E_D\oplus\mathcal E_C.
}
$$

Con

$$
\boxed{
\mathcal E_C=\mathcal E_D^\perp.
}
$$

### 3.3. Traza

En una base continua, bajo las condiciones necesarias para que la traza exista:

$$
\operatorname{Tr}[\hat A]
=
\int dx\,\langle x|\hat A|x\rangle.
$$

Y se conserva la propiedad cíclica:

$$
\boxed{
\operatorname{Tr}[\hat A\hat B]
=
\operatorname{Tr}[\hat B\hat A].
}
$$

### 3.4. Operadores compatibles

Si $\hat A$ conmuta con un observable $\hat\zeta$ que constituye un CCOC por sí mismo, ambos comparten sus estados propios:

$$
[\hat A,\hat\zeta]=0.
$$

Por tanto, en la base propia de $\hat\zeta$, $\hat A$ es diagonal:

$$
A_{ij}=c_i\delta_{ij}
$$

o

$$
A(\zeta',\zeta'')
=
c(\zeta')\delta(\zeta'-\zeta'').
$$

### 3.5. Bases mixtas

Cuando combinamos espectros discretos y continuos:

$$
\boxed{
|\psi\rangle
=
\sum_n\int df\,
\psi_n(f)|a_n,f\rangle.
}
$$

La ortonormalidad es

$$
\langle a_n,f|a_m,g\rangle
=
\delta_{nm}\delta(f-g).
$$

La completitud es

$$
\boxed{
\sum_n\int df\,
|a_n,f\rangle\langle a_n,f|
=
\hat I.
}
$$

### 3.6. Delta de Dirac

Las propiedades fundamentales demostradas son:

$$
\boxed{
\delta(-x)=\delta(x).
}
$$

$$
\boxed{
\delta(ax)=\frac{1}{|a|}\delta(x),
\qquad a\ne0.
}
$$

$$
\boxed{
x\delta(x)=0.
}
$$

$$
\boxed{
\int dx\,f(x)\delta(x-x')=f(x').
}
$$

$$
\boxed{
f(x)\delta(x-x')
=
f(x')\delta(x-x').
}
$$

### 3.7. Producto de Kronecker

Finalmente,

$$
\boxed{
\operatorname{Tr}[A\otimes B]
=
\operatorname{Tr}[A]\operatorname{Tr}[B].
}
$$

### 4. Qué deberías dominar antes de continuar con representación continua

Hay cuatro ideas que te recomiendo tener especialmente claras, porque aparecen constantemente en mecánica cuántica avanzada.

**1. La relación de completitud no es simplemente una identidad algebraica.**

Es la expresión matemática de que una base contiene toda la información necesaria para reconstruir cualquier estado:

$$
\hat I=\sum_n|n\rangle\langle n|
$$

o

$$
\hat I=\int dx\,|x\rangle\langle x|.
$$

**2. La delta de Dirac es la versión continua de la delta de Kronecker.**

No es una sustitución meramente notacional. Su papel matemático es permitir que las integrales reproduzcan las operaciones de selección que, en el caso discreto, realizan las sumas.

**3. La diagonalidad de un operador depende de la base.**

Un operador puede ser diagonal en una base y no serlo en otra. La compatibilidad garantiza que los observables correspondientes admiten una base común de estados propios, bajo las condiciones matemáticas apropiadas; la condición de CCOC evita ambigüedades debidas a degeneraciones no resueltas.

**4. Los operadores en una base continua tienen estructura de núcleos integrales.**

En vez de actuar mediante una multiplicación matricial ordinaria, un operador arbitrario puede actuar como

$$
\boxed{
(\hat A\psi)(x)
=
\int dx'\,A(x,x')\psi(x').
}
$$

Esta idea es fundamental para estudiar operadores de posición y momento, transformadas de Fourier, ecuaciones integrales, propagadores y funciones de Green.