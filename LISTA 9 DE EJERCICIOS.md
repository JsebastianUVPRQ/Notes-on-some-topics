

# 0. PRERREQUISITOS Y CONCEPTOS GENERALES

Antes de resolver los ejercicios conviene establecer la estructura matemática que se utilizará. Los cuatro bloques de la lista están relacionados: primero se estudian los sistemas compuestos mediante productos tensoriales; después se utilizan propiedades generales de los operadores en espacios de Hilbert; finalmente, se aplican esas herramientas al oscilador armónico y a sus estados coherentes.

## 0.1. Espacios de Hilbert y notación de Dirac

En mecánica cuántica, el estado de un sistema se representa mediante un vector de un espacio de Hilbert complejo, que denotaremos por $E$.

Un vector de estado se escribe como un ket:

$$
|\psi\rangle\in E.
$$

A cada ket le corresponde un bra:

$$
\langle\psi|\in E^*.
$$

El producto interior entre dos estados se representa mediante:

$$
\langle\phi|\psi\rangle.
$$

Para estados normalizados se cumple:

$$
\langle\psi|\psi\rangle=1.
$$

Dos estados son ortogonales cuando:

$$
\langle\phi|\psi\rangle=0.
$$

Una base ortonormal discreta $\{|n\rangle\}$ satisface:

$$
\langle n'|n\rangle=\delta_{n'n},
$$

y, si es completa:

$$
\sum_n |n\rangle\langle n|=\hat I.
$$

Esta última expresión se denomina relación de completez. Indica que cualquier estado del espacio puede expresarse como una combinación lineal —o, en bases continuas, como una expansión integral— de los elementos de la base.

## 0.2. Operadores y observables

Los observables físicos se representan mediante operadores lineales hermíticos:

$$
\hat A^\dagger=\hat A.
$$

Un estado propio de un operador $\hat A$ satisface:

$$
\hat A|a\rangle=a|a\rangle.
$$

El número $a$ es el valor propio asociado al estado $|a\rangle$.

El valor esperado de un observable en un estado normalizado $|\psi\rangle$ es:

$$
\langle\hat A\rangle
=
\langle\psi|\hat A|\psi\rangle.
$$

La desviación estándar del observable se define como:

$$
\Delta A=
\sqrt{
\langle\hat A^2\rangle
-
\langle\hat A\rangle^2
}.
$$

Equivalentemente:

$$
(\Delta A)^2
=
\langle(\hat A-\langle\hat A\rangle)^2\rangle.
$$

Esta cantidad mide la dispersión de los resultados que podrían obtenerse al medir repetidamente el observable en sistemas preparados en el mismo estado.

## 0.3. Conmutadores y anticonmutadores

Dados dos operadores $\hat A$ y $\hat B$, su conmutador se define como:

$$
[\hat A,\hat B]
=
\hat A\hat B-\hat B\hat A.
$$

El anticonmutador se define como:

$$
\{\hat A,\hat B\}
=
\hat A\hat B+\hat B\hat A.
$$

El conmutador permite estudiar si dos operadores son compatibles algebraicamente. Si:

$$
[\hat A,\hat B]=0,
$$

entonces ambos operadores conmutan.

En mecánica cuántica, la relación de conmutación fundamental entre posición y momento es:

$$
[\hat x,\hat p]=i\hbar.
$$

Esta relación será esencial para los ejercicios del oscilador armónico.

## 0.4. Producto tensorial

Cuando se estudian dos sistemas cuánticos diferentes, sus espacios de estados no se suman: se combinan mediante el producto tensorial.

Si el primer sistema pertenece al espacio $E_A$ y el segundo al espacio $E_B$, el espacio del sistema compuesto es:

$$
E_{AB}=E_A\otimes E_B.
$$

Si $|a\rangle_A$ y $|b\rangle_B$ son estados individuales, un estado producto del sistema compuesto se escribe:

$$
|a\rangle_A\otimes|b\rangle_B.
$$

Por simplicidad, también se utiliza:

$$
|a\rangle_A|b\rangle_B.
$$

Es importante recordar que el producto tensorial no es simplemente una multiplicación ordinaria. Conserva la información sobre qué estado pertenece a cada subsistema.

Una propiedad fundamental es la bilinealidad:

$$
(|a\rangle+|b\rangle)\otimes|c\rangle
=
|a\rangle\otimes|c\rangle
+
|b\rangle\otimes|c\rangle.
$$

Esta propiedad permite desarrollar los estados compuestos de los ejercicios 1 y 2.

## 0.5. Estados de espín 1/2 y matrices de Pauli

Para una partícula de espín $1/2$, elegimos como base los estados propios de $\hat s_z$:

$$
|+\rangle=
\begin{pmatrix}
1\\
0
\end{pmatrix},
\qquad
|-\rangle=
\begin{pmatrix}
0\\
1
\end{pmatrix}.
$$

Las matrices de Pauli son:

$$
\hat\sigma_x=
\begin{pmatrix}
0&1\\
1&0
\end{pmatrix},
$$

$$
\hat\sigma_y=
\begin{pmatrix}
0&-i\\
i&0
\end{pmatrix},
$$

$$
\hat\sigma_z=
\begin{pmatrix}
1&0\\
0&-1
\end{pmatrix}.
$$

Su acción sobre los estados de la base es:

$$
\hat\sigma_x|+\rangle=|-\rangle,
\qquad
\hat\sigma_x|-\rangle=|+\rangle,
$$

$$
\hat\sigma_y|+\rangle=i|-\rangle,
\qquad
\hat\sigma_y|-\rangle=-i|+\rangle,
$$

$$
\hat\sigma_z|+\rangle=|+\rangle,
\qquad
\hat\sigma_z|-\rangle=-|-\rangle.
$$

En particular, si:

$$
|\Psi\rangle=\alpha|+\rangle+\beta|-\rangle,
$$

entonces:

$$
\hat\sigma_x|\Psi\rangle
=
\beta|+\rangle+\alpha|-\rangle,
$$

$$
\hat\sigma_y|\Psi\rangle
=
-i\beta|+\rangle+i\alpha|-\rangle,
$$

$$
\hat\sigma_z|\Psi\rangle
=
\alpha|+\rangle-\beta|-\rangle.
$$

Estas expresiones serán necesarias para identificar los estados de Bob en el protocolo de teleportación.

---

# A. PRODUCTO TENSORIAL

## Ejercicio 1. Estados de la base producto en función de los estados de Bell

### 1.1. ¿Qué se busca?

El espacio de estados de dos partículas de espín $1/2$ se construye mediante:

$$
E_{AB}=E_A\otimes E_B.
$$

Cada espacio individual tiene dimensión 2. Por tanto:

$$
\dim(E_{AB})
=
\dim(E_A)\dim(E_B)
=
2\cdot2=4.
$$

Una base producto natural es:

$$
\mathcal B=
\{
|+\rangle_A|+\rangle_B,
|+\rangle_A|-\rangle_B,
|-\rangle_A|+\rangle_B,
|-\rangle_A|-\rangle_B
\}.
$$

Por otro lado, existen cuatro estados especiales, llamados estados de Bell, que también forman una base ortonormal del espacio tensorial.

El objetivo es expresar los estados de la base producto utilizando los estados de Bell.

### 1.2. Definición de los estados de Bell

Utilizaremos la siguiente convención:

$$
|\Phi_0\rangle
=
\frac{1}{\sqrt 2}
\left(
|+\rangle|+\rangle+
|-\rangle|-\rangle
\right),
$$

$$
|\Phi_1\rangle
=
\frac{1}{\sqrt 2}
\left(
|+\rangle|-\rangle+
|-\rangle|+\rangle
\right),
$$

$$
|\Phi_2\rangle
=
\frac{i}{\sqrt 2}
\left(
|+\rangle|-\rangle-
|-\rangle|+\rangle
\right),
$$

$$
|\Phi_3\rangle
=
\frac{1}{\sqrt 2}
\left(
|+\rangle|+\rangle-
|-\rangle|-\rangle
\right).
$$

La fase global $i$ introducida en $|\Phi_2\rangle$ es una elección de convención. No cambia las propiedades físicas del estado, pero permitirá que el ejercicio 2 tenga exactamente la forma solicitada, sin factores de fase adicionales delante de $\hat\sigma_y$.

### 1.3. Despeje de los estados de la base producto

Comenzamos con los estados que contienen dos signos iguales.

Sumamos las expresiones de $|\Phi_0\rangle$ y $|\Phi_3\rangle$:

$$
|\Phi_0\rangle+|\Phi_3\rangle
=
\frac{1}{\sqrt 2}
\left(
|++\rangle+|--\rangle
+
|++\rangle-|--\rangle
\right).
$$

Simplificando:

$$
|\Phi_0\rangle+|\Phi_3\rangle
=
\sqrt 2|++\rangle.
$$

Por tanto:

$$
\boxed{
|++\rangle=
\frac{1}{\sqrt 2}
\left(
|\Phi_0\rangle+|\Phi_3\rangle
\right)
}
$$

Ahora restamos:

$$
|\Phi_0\rangle-|\Phi_3\rangle
=
\sqrt 2|--\rangle.
$$

Así:

$$
\boxed{
|--\rangle=
\frac{1}{\sqrt 2}
\left(
|\Phi_0\rangle-|\Phi_3\rangle
\right)
}
$$

Continuamos con los estados que contienen signos diferentes.

Tenemos:

$$
|\Phi_1\rangle
=
\frac{1}{\sqrt 2}
\left(
|+-\rangle+|-+\rangle
\right),
$$

y:

$$
|\Phi_2\rangle
=
\frac{i}{\sqrt 2}
\left(
|+-\rangle-|-+\rangle
\right).
$$

Dividiendo la segunda expresión entre $i$:

$$
\frac{|\Phi_2\rangle}{i}
=
\frac{1}{\sqrt 2}
\left(
|+-\rangle-|-+\rangle
\right).
$$

Como $1/i=-i$, podemos escribir:

$$
-i|\Phi_2\rangle
=
\frac{1}{\sqrt 2}
\left(
|+-\rangle-|-+\rangle
\right).
$$

Sumando esta expresión a la de $|\Phi_1\rangle$:

$$
|\Phi_1\rangle-i|\Phi_2\rangle
=
\sqrt 2|+-\rangle.
$$

Por consiguiente:

$$
\boxed{
|+-\rangle=
\frac{1}{\sqrt 2}
\left(
|\Phi_1\rangle-i|\Phi_2\rangle
\right)
}
$$

Análogamente, restando:

$$
|\Phi_1\rangle+i|\Phi_2\rangle
=
\sqrt 2|-+\rangle.
$$

De donde:

$$
\boxed{
|-+\rangle=
\frac{1}{\sqrt 2}
\left(
|\Phi_1\rangle+i|\Phi_2\rangle
\right)
}
$$

### 1.4. Resultado final

Los cuatro estados de la base producto expresados en términos de los estados de Bell son:

$$
\boxed{
|++\rangle=
\frac{|\Phi_0\rangle+|\Phi_3\rangle}{\sqrt 2}
}
$$

$$
\boxed{
|+-\rangle=
\frac{|\Phi_1\rangle-i|\Phi_2\rangle}{\sqrt 2}
}
$$

$$
\boxed{
|-+\rangle=
\frac{|\Phi_1\rangle+i|\Phi_2\rangle}{\sqrt 2}
}
$$

$$
\boxed{
|--\rangle=
\frac{|\Phi_0\rangle-|\Phi_3\rangle}{\sqrt 2}
}
$$

**Interpretación:** ambos conjuntos son bases del mismo espacio de Hilbert. La base producto permite describir estados individuales de cada partícula, mientras que la base de Bell resulta especialmente útil para describir correlaciones cuánticas y estados entrelazados.

---

## Ejercicio 2. Protocolo de teleportación cuántica

### 2.1. ¿Qué se busca?

El propósito de la teleportación cuántica es transferir el estado cuántico desconocido de una partícula a otra, utilizando:

1. Un par de partículas entrelazadas compartido entre Alicia y Bob.
2. Una medición conjunta realizada por Alicia.
3. El envío de información clásica desde Alicia hacia Bob.
4. Una operación cuántica correctiva realizada por Bob.

Es importante entender que no se transmite físicamente la partícula original. Lo que se transfiere es la información necesaria para reconstruir su estado cuántico en otro sistema.

El protocolo tampoco permite comunicación más rápida que la luz, porque Bob necesita recibir los resultados clásicos de la medición de Alicia.

### 2.2. Estado inicial

Alicia tiene una partícula $C$ en el estado:

$$
|\Psi\rangle_C
=
\alpha|+\rangle_C+\beta|-\rangle_C.
$$

Supondremos que está normalizado:

$$
|\alpha|^2+|\beta|^2=1.
$$

Además, Alicia y Bob comparten un par entrelazado:

$$
|\Phi_0\rangle_{AB}
=
\frac{1}{\sqrt 2}
\left(
|+\rangle_A|+\rangle_B+
|-\rangle_A|-\rangle_B
\right).
$$

El sistema completo está descrito por el producto tensorial:

$$
|\Phi_0\rangle_{AB}\otimes|\Psi\rangle_C.
$$

Alicia posee los sistemas $A$ y $C$, mientras que Bob posee el sistema $B$.

### 2.3. Apartado (a): desarrollo del producto tensorial

Sustituimos las expresiones de los estados:

$$
|\Phi_0\rangle_{AB}\otimes|\Psi\rangle_C
=
\frac{1}{\sqrt 2}
\left(
|+\rangle_A|+\rangle_B+
|-\rangle_A|-\rangle_B
\right)
\otimes
\left(
\alpha|+\rangle_C+\beta|-\rangle_C
\right).
$$

Distribuimos el producto tensorial:

$$
=
\frac{1}{\sqrt 2}
\left[
\alpha|+\rangle_A|+\rangle_B|+\rangle_C
+
\beta|+\rangle_A|+\rangle_B|-\rangle_C
\right.
$$

$$
\left.
+
\alpha|-\rangle_A|-\rangle_B|+\rangle_C
+
\beta|-\rangle_A|-\rangle_B|-\rangle_C
\right].
$$

El orden de los sistemas todavía es $A,B,C$. Sin embargo, queremos agrupar los sistemas de Alicia, $A,C$, y separar el sistema de Bob, $B$.

Reordenamos los factores:

$$
=
\frac{1}{\sqrt 2}
\left[
\alpha|+\rangle_A|+\rangle_C|+\rangle_B
+
\beta|+\rangle_A|-\rangle_C|+\rangle_B
\right.
$$

$$
\left.
+
\alpha|-\rangle_A|+\rangle_C|-\rangle_B
+
\beta|-\rangle_A|-\rangle_C|-\rangle_B
\right].
$$

Ahora agrupamos los estados de Alicia:

$$
=
\frac{1}{\sqrt 2}
\left[
\left(
\alpha|++\rangle_{AC}
+
\beta|+-\rangle_{AC}
\right)|+\rangle_B
\right.
$$

$$
\left.
+
\left(
\alpha|-+\rangle_{AC}
+
\beta|--\rangle_{AC}
\right)|-\rangle_B
\right].
$$

Utilizamos los resultados del ejercicio 1:

$$
|++\rangle=
\frac{|\Phi_0\rangle+|\Phi_3\rangle}{\sqrt 2},
$$

$$
|+-\rangle=
\frac{|\Phi_1\rangle-i|\Phi_2\rangle}{\sqrt 2},
$$

$$
|-+\rangle=
\frac{|\Phi_1\rangle+i|\Phi_2\rangle}{\sqrt 2},
$$

$$
|--\rangle=
\frac{|\Phi_0\rangle-|\Phi_3\rangle}{\sqrt 2}.
$$

Sustituyendo:

$$
=
\frac{1}{2}
\left[
\left(
\alpha(|\Phi_0\rangle+|\Phi_3\rangle)
+
\beta(|\Phi_1\rangle-i|\Phi_2\rangle)
\right)|+\rangle_B
\right.
$$

$$
\left.
+
\left(
\alpha(|\Phi_1\rangle+i|\Phi_2\rangle)
+
\beta(|\Phi_0\rangle-|\Phi_3\rangle)
\right)|-\rangle_B
\right].
$$

Ahora agrupamos los términos según cada estado de Bell.

**Términos asociados a $|\Phi_0\rangle$:**

$$
|\Phi_0\rangle
\left(
\alpha|+\rangle_B+\beta|-\rangle_B
\right).
$$

**Términos asociados a $|\Phi_1\rangle$:**

$$
|\Phi_1\rangle
\left(
\beta|+\rangle_B+\alpha|-\rangle_B
\right).
$$

**Términos asociados a $|\Phi_2\rangle$:**

$$
|\Phi_2\rangle
\left(
-i\beta|+\rangle_B+i\alpha|-\rangle_B
\right).
$$

**Términos asociados a $|\Phi_3\rangle$:**

$$
|\Phi_3\rangle
\left(
\alpha|+\rangle_B-\beta|-\rangle_B
\right).
$$

Reconocemos que los estados de Bob entre paréntesis son precisamente el estado original y sus transformaciones mediante las matrices de Pauli:

$$
|\Psi\rangle_B
=
\alpha|+\rangle_B+\beta|-\rangle_B,
$$

$$
\hat\sigma_x|\Psi\rangle_B
=
\beta|+\rangle_B+\alpha|-\rangle_B,
$$

$$
\hat\sigma_y|\Psi\rangle_B
=
-i\beta|+\rangle_B+i\alpha|-\rangle_B,
$$

$$
\hat\sigma_z|\Psi\rangle_B
=
\alpha|+\rangle_B-\beta|-\rangle_B.
$$

Por tanto, el estado inicial queda expresado como:

$$
\boxed{
\begin{aligned}
|\Phi_0\rangle_{AB}\otimes|\Psi\rangle_C
=
\frac{1}{2}\big[
&
|\Phi_0\rangle_{AC}\otimes|\Psi\rangle_B
\\
+&
|\Phi_1\rangle_{AC}\otimes
\hat\sigma_x|\Psi\rangle_B
\\
+&
|\Phi_2\rangle_{AC}\otimes
\hat\sigma_y|\Psi\rangle_B
\\
+&
|\Phi_3\rangle_{AC}\otimes
\hat\sigma_z|\Psi\rangle_B
\big].
\end{aligned}
}
$$

Este es el resultado central del protocolo.

### 2.4. Apartado (b): medición de Alicia

Alicia realiza una medición conjunta sobre los sistemas $A$ y $C$, utilizando como base los cuatro estados de Bell.

La expresión obtenida muestra que cada resultado posible de la medición corresponde a un estado diferente de Bob.

Si Alicia obtiene el resultado $|\Phi_i\rangle_{AC}$, el estado de Bob queda condicionado por dicho resultado.

Veamos los cuatro casos.

#### Caso i: Alicia obtiene $|\Phi_0\rangle_{AC}$

De la expansión:

$$
|\Phi_0\rangle_{AC}\otimes|\Psi\rangle_B.
$$

Por tanto, Bob ya posee el estado original:

$$
\boxed{
|\Psi\rangle_B
=
\alpha|+\rangle_B+\beta|-\rangle_B
}
$$

No necesita realizar ninguna operación correctiva.

#### Caso ii: Alicia obtiene $|\Phi_1\rangle_{AC}$

La componente correspondiente es:

$$
|\Phi_1\rangle_{AC}
\otimes
\hat\sigma_x|\Psi\rangle_B.
$$

Por tanto, Bob posee:

$$
\boxed{
|\Psi_1\rangle_B
=
\hat\sigma_x|\Psi\rangle_B
}
$$

Explícitamente:

$$
|\Psi_1\rangle_B
=
\beta|+\rangle_B+\alpha|-\rangle_B.
$$

Bob recupera el estado original aplicando $\hat\sigma_x$, porque:

$$
\hat\sigma_x^2=\hat I.
$$

#### Caso iii: Alicia obtiene $|\Phi_2\rangle_{AC}$

La componente correspondiente es:

$$
|\Phi_2\rangle_{AC}
\otimes
\hat\sigma_y|\Psi\rangle_B.
$$

Por tanto:

$$
\boxed{
|\Psi_2\rangle_B
=
\hat\sigma_y|\Psi\rangle_B
}
$$

Explícitamente:

$$
|\Psi_2\rangle_B
=
-i\beta|+\rangle_B+i\alpha|-\rangle_B.
$$

Como:

$$
\hat\sigma_y^2=\hat I,
$$

Bob recupera el estado original aplicando nuevamente $\hat\sigma_y$.

#### Caso iv: Alicia obtiene $|\Phi_3\rangle_{AC}$

La componente correspondiente es:

$$
|\Phi_3\rangle_{AC}
\otimes
\hat\sigma_z|\Psi\rangle_B.
$$

Así:

$$
\boxed{
|\Psi_3\rangle_B
=
\hat\sigma_z|\Psi\rangle_B
}
$$

Explícitamente:

$$
|\Psi_3\rangle_B
=
\alpha|+\rangle_B-\beta|-\rangle_B.
$$

Como:

$$
\hat\sigma_z^2=\hat I,
$$

Bob recupera el estado original aplicando $\hat\sigma_z$.

### 2.5. Probabilidad de los resultados y significado físico

Cada matriz de Pauli es unitaria. Por tanto:

$$
\langle\Psi|\hat\sigma_i^\dagger
\hat\sigma_i|\Psi\rangle=1.
$$

Como cada componente de la superposición tiene un factor $1/2$, la probabilidad de obtener cualquiera de los cuatro resultados de Alicia es:

$$
P(\Phi_i)=\frac{1}{4}.
$$

En particular:

$$
\sum_{i=0}^{3}P(\Phi_i)=1.
$$

Alicia debe comunicarle a Bob cuál de los cuatro resultados obtuvo. Esta información requiere dos bits clásicos, porque existen cuatro resultados posibles.

Bob utiliza esa información para seleccionar la operación correctiva:

| Resultado de Alicia | Estado de Bob | Operación correctiva |
|---|---|---|
| $|\Phi_0\rangle$ | $|\Psi\rangle$ | $\hat I$ |
| $|\Phi_1\rangle$ | $\hat\sigma_x|\Psi\rangle$ | $\hat\sigma_x$ |
| $|\Phi_2\rangle$ | $\hat\sigma_y|\Psi\rangle$ | $\hat\sigma_y$ |
| $|\Phi_3\rangle$ | $\hat\sigma_z|\Psi\rangle$ | $\hat\sigma_z$ |

**Conclusión:** la teleportación cuántica no requiere conocer los coeficientes $\alpha$ y $\beta$. Alicia nunca necesita determinar el estado desconocido mediante una medición de sus amplitudes. La combinación de entrelazamiento, medición conjunta e información clásica permite reconstruirlo en el sistema de Bob.

**Nota sobre la convención de Bell:** si en clase se definió $|\Phi_2\rangle=(|+-\rangle-|-+\rangle)/\sqrt 2$, sin el factor $i$, el término de Bob correspondiente será $-i\hat\sigma_y|\Psi\rangle$. La diferencia es solamente una fase global y no modifica el resultado físico de la teleportación.

---

# B. RELACIÓN DE INCERTIDUMBRE

## Ejercicio 3. Demostración de la relación de incertidumbre de Heisenberg

Se desea demostrar:

$$
\boxed{
\Delta A\,\Delta B
\geq
\frac{1}{2}
\left|
\langle[\hat A,\hat B]\rangle
\right|
}
$$

### 3.1. Prerrequisitos

Necesitamos tres conceptos:

1. Desviación estándar de un observable.
2. Conmutador de operadores.
3. Desigualdad de Cauchy-Schwarz.

La desigualdad de Cauchy-Schwarz para dos vectores $|\alpha\rangle$ y $|\beta\rangle$ es:

$$
\langle\alpha|\alpha\rangle
\langle\beta|\beta\rangle
\geq
|\langle\alpha|\beta\rangle|^2.
$$

El enunciado sugiere demostrarla a partir de la positividad del producto interior.

### 3.2. Relación entre positividad y desigualdad de Cauchy-Schwarz

Consideremos una combinación lineal:

$$
|\gamma\rangle
=
|\alpha\rangle+c|\beta\rangle,
$$

con $c\in\mathbb C$.

Por la positividad del producto interior:

$$
\langle\gamma|\gamma\rangle\geq0.
$$

Expandiendo:

$$
\begin{aligned}
\langle\gamma|\gamma\rangle
={}&
\langle\alpha|\alpha\rangle
+c\langle\alpha|\beta\rangle
\\
&+
c^*\langle\beta|\alpha\rangle
+
|c|^2\langle\beta|\beta\rangle.
\end{aligned}
$$

Si $\langle\beta|\beta\rangle\neq0$, elegimos:

$$
c=
-\frac{\langle\beta|\alpha\rangle}
{\langle\beta|\beta\rangle}.
$$

Sustituyendo y simplificando:

$$
0
\leq
\langle\alpha|\alpha\rangle
-
\frac{
|\langle\alpha|\beta\rangle|^2
}{
\langle\beta|\beta\rangle
}.
$$

Multiplicando por $\langle\beta|\beta\rangle$:

$$
\boxed{
\langle\alpha|\alpha\rangle
\langle\beta|\beta\rangle
\geq
|\langle\alpha|\beta\rangle|^2
}
$$

Hemos obtenido la desigualdad de Cauchy-Schwarz utilizando únicamente la positividad del producto interior.

### 3.3. Construcción de los vectores apropiados

Consideremos un estado normalizado $|\psi\rangle$ y dos observables hermíticos $\hat A$ y $\hat B$.

Definimos los valores esperados:

$$
\langle A\rangle
=
\langle\psi|\hat A|\psi\rangle,
$$

$$
\langle B\rangle
=
\langle\psi|\hat B|\psi\rangle.
$$

Ahora construimos los vectores:

$$
|\alpha\rangle
=
(\hat A-\langle A\rangle)|\psi\rangle,
$$

$$
|\beta\rangle
=
(\hat B-\langle B\rangle)|\psi\rangle.
$$

La elección de estos vectores no es arbitraria: permite que sus normas estén relacionadas directamente con las incertidumbres de los observables.

En efecto:

$$
\begin{aligned}
\langle\alpha|\alpha\rangle
&=
\langle\psi|
(\hat A-\langle A\rangle)^2
|\psi\rangle
\\
&=
(\Delta A)^2.
\end{aligned}
$$

De forma análoga:

$$
\langle\beta|\beta\rangle
=
(\Delta B)^2.
$$

Aplicamos Cauchy-Schwarz:

$$
(\Delta A)^2(\Delta B)^2
\geq
|\langle\alpha|\beta\rangle|^2.
$$

### 3.4. Relación del producto interior con el conmutador

Calculemos:

$$
\begin{aligned}
\langle\alpha|\beta\rangle
={}&
\langle\psi|
(\hat A-\langle A\rangle)
\\
&\cdot
(\hat B-\langle B\rangle)
|\psi\rangle.
\end{aligned}
$$

El producto interior anterior es, en general, un número complejo. Denotémoslo por:

$$
z=\langle\alpha|\beta\rangle.
$$

Su conjugado complejo es:

$$
z^*
=
\langle\beta|\alpha\rangle.
$$

Por tanto:

$$
z-z^*
=
\langle\alpha|\beta\rangle
-
\langle\beta|\alpha\rangle.
$$

Utilizando las definiciones de los vectores:

$$
z-z^*
=
\langle\psi|
[\hat A-\langle A\rangle,
\hat B-\langle B\rangle]
|\psi\rangle.
$$

Como los valores esperados son escalares, conmutan con todos los operadores. Así: