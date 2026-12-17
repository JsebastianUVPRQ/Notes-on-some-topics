
El parcial que compartiste aborda principalmente **la teoría cuántica del momento angular, el átomo de hidrógeno, la degeneración energética y el acoplamiento de momentos angulares**.

Aunque el documento contiene bastantes numerales, los dos ejercicios están profundamente relacionados. Comprender el primero facilita considerablemente la resolución del segundo.

Organizaré la explicación en cuatro partes.

1. **Prerrequisitos matemáticos y físicos.** Qué debes conocer antes de enfrentarte a los ejercicios.
2. **Fundamentos conceptuales.** Por qué aparecen estas ecuaciones y qué representan físicamente.
3. **Resolución paso a paso del ejercicio 1.** Estructura fina.
4. **Resolución paso a paso del ejercicio 2.** Estructura hiperfina.

Al final incluiré un resumen de las fórmulas y del procedimiento general para resolver problemas similares.

---

# PARTE I. PRERREQUISITOS

## 1. ¿Qué se necesita saber para resolver este parcial?

Los conocimientos necesarios pueden organizarse de la siguiente manera.

| Tema                       | Conocimiento necesario                                | Aplicación en el parcial              |
| -------------------------- | ----------------------------------------------------- | ------------------------------------- |
| Álgebra lineal             | Vectores, bases, matrices, valores y vectores propios | Estados cuánticos y cambios de base   |
| Espacios de Hilbert        | Producto interno, ortogonalidad y normalización       | Construcción de estados acoplados     |
| Cálculo diferencial        | Derivadas parciales y operadores diferenciales        | Hamiltoniano en coordenadas esféricas |
| Mecánica clásica           | Energía cinética, momento angular y fuerzas centrales | Interpretación del Hamiltoniano       |
| Mecánica cuántica          | Operadores, observables y conmutadores                | Compatibilidad de observables         |
| Ecuación de Schrödinger    | Estados estacionarios y separación de variables       | Átomo de hidrógeno                    |
| Momento angular orbital    | Operadores $L^2,L_z,L_\pm$                          | Estados orbitales                     |
| Espín                      | Momento angular intrínseco                            | Estados electrónicos y nucleares      |
| Armónicos esféricos        | Funciones $Y_\ell^m$                                | Representación espacial               |
| Teoría de perturbaciones   | Correcciones energéticas y degeneración               | Estructura fina e hiperfina           |
| Suma de momentos angulares | Coeficientes de Clebsch–Gordan                        | Construcción de estados acoplados     |
| Electromagnetismo          | Potencial de Coulomb e interacciones magnéticas       | Origen físico de los acoplamientos    |

Vamos a desarrollar estos conceptos desde sus fundamentos.

---

# PARTE II. FUNDAMENTOS MATEMÁTICOS Y FÍSICOS

## 2. ¿Qué problema físico estamos estudiando?

Consideremos un átomo de hidrógeno compuesto por un electrón y un protón.

El electrón posee carga negativa y el protón carga positiva. Ambos experimentan una interacción electrostática atractiva.

La energía potencial asociada es

$$ V(r)=-\frac{e^2}{4\pi\varepsilon_0r}. $$

Para un átomo hidrogenoide, es decir, un sistema con un solo electrón y un núcleo de carga $+Ze$,

$$ \boxed{ V(r)=-\frac{Ze^2}{4\pi\varepsilon_0r} } $$

donde

- $Z$ es el número atómico.
- $e$ es la magnitud de la carga elemental.
- $\varepsilon_0$ es la permitividad eléctrica del vacío.
- $r$ es la distancia entre el electrón y el núcleo.

### ¿Qué queremos determinar?

Nos interesa conocer las energías permitidas del átomo y los estados cuánticos asociados a ellas.

También queremos entender qué sucede cuando incorporamos progresivamente interacciones que inicialmente habíamos despreciado.

El esquema conceptual del parcial es el siguiente.

```
               ÁTOMO DE HIDRÓGENO
                        │
                        ▼
             Interacción de Coulomb
                        │
                   Energía En
                        │
                        ▼
               Estructura fina
                        │
             Acoplamiento L · S
                        │
               Energías Enℓj
                        │
                        ▼
              Estructura hiperfina
                        │
             Acoplamiento I · J
                        │
                Energías EnℓjF
                        │
                        ▼
              Campo magnético
                        │
                  Efecto Zeeman
                        │
             Separación según mF
```

Cada interacción aporta información adicional sobre la estructura energética del átomo.

---

## 3. El problema de dos cuerpos y la masa reducida

### 3.1. ¿Por qué aparece la masa reducida?

En principio, tanto el electrón como el núcleo se encuentran en movimiento.

Por tanto, el Hamiltoniano clásico del sistema es

$$ H= \frac{\mathbf p_e^2}{2m_e} + \frac{\mathbf p_N^2}{2m_N} + V(|\mathbf r_e-\mathbf r_N|). $$

Tenemos dos partículas y seis coordenadas espaciales.

Sin embargo, podemos introducir dos nuevas coordenadas.

### Coordenada del centro de masa

$$ \mathbf R= \frac{m_e\mathbf r_e+m_N\mathbf r_N} {m_e+m_N}. $$

Describe el movimiento global del átomo.

### Coordenada relativa

$$ \mathbf r=\mathbf r_e-\mathbf r_N. $$

Describe la posición relativa del electrón respecto al núcleo.

Definimos además la masa total

$$ M=m_e+m_N $$

y la masa reducida

$$ \boxed{ \mu=\frac{m_em_N}{m_e+m_N} } $$

De esta manera, el Hamiltoniano se separa en dos contribuciones.

$$ H= \underbrace{\frac{\mathbf P^2}{2M}}_{\text{Centro de masa}} + \underbrace{\frac{\mathbf p^2}{2\mu}+V(r)}_{\text{Movimiento interno}}. $$

Como el parcial estudia la estructura interna del átomo, nos quedamos con

$$ \boxed{ H_0=\frac{\mathbf p^2}{2\mu}+V(r) } $$

En mecánica cuántica,

$$ \hat{\mathbf p}=-i\hbar\nabla. $$

Por consiguiente,

$$ \boxed{ \hat H_0= -\frac{\hbar^2}{2\mu}\nabla^2 -\frac{Ze^2}{4\pi\varepsilon_0r} } $$

Este es el punto de partida del primer ejercicio.

**Interpretación física.** El movimiento interno de dos partículas puede describirse matemáticamente como el movimiento de una partícula efectiva de masa $\mu$.

---

# 4. Estados cuánticos, operadores y observables

## 4.1. ¿Qué es un estado cuántico?

En mecánica cuántica, el estado de un sistema se representa mediante un vector perteneciente a un espacio de Hilbert.

Utilizando la notación de Dirac,

$$ |\psi\rangle. $$

Su representación en coordenadas espaciales es

$$ \psi(\mathbf r)=\langle\mathbf r|\psi\rangle. $$

La cantidad

$$ |\psi(\mathbf r)|^2 $$

representa la densidad de probabilidad de encontrar la partícula en determinada región del espacio, para una función de onda escalar normalizada.

La condición de normalización es

$$ \int_{\mathbb R^3}|\psi(\mathbf r)|^2\,d^3r=1. $$

Si hay grados internos de libertad, como el espín, también debemos sumar sobre sus componentes.

---

## 4.2. ¿Qué es un observable?

Un observable es una cantidad física susceptible de medición, representada matemáticamente por un operador autoadjunto.

|Cantidad física|Operador|
|---|---|
|Posición|$\hat{\mathbf r}$|
|Momento lineal|$\hat{\mathbf p}$|
|Energía|$\hat H$|
|Momento angular orbital al cuadrado|$\hat L^2$|
|Proyección orbital sobre $z$|$\hat L_z$|
|Espín al cuadrado|$\hat S^2$|
|Proyección del espín|$\hat S_z$|

El operador Hamiltoniano representa la energía total del sistema.

---

## 4.3. Valores propios y estados propios

Una ecuación fundamental de la mecánica cuántica es

$$ \boxed{ \hat A|a\rangle=a|a\rangle } $$

donde

- $\hat A$ es un operador.
- $|a\rangle$ es un estado propio.
- $a$ es el valor propio asociado.

Si el sistema se encuentra en $|a\rangle$, una medición ideal de $A$ proporciona $a$ con certeza.

Por ejemplo,

$$ \hat H|\psi\rangle=E|\psi\rangle $$

es la ecuación de Schrödinger independiente del tiempo.

Otro ejemplo es

$$ \hat L_z|\ell m_\ell\rangle = \hbar m_\ell|\ell m_\ell\rangle. $$

Si $m_\ell=1$,

$$ \hat L_z|\ell,1\rangle = \hbar|\ell,1\rangle. $$

La medición de la componente $z$ del momento angular orbital proporciona $\hbar$.

---

# 5. Conmutadores y observables compatibles

Este es uno de los conceptos centrales del parcial.

## 5.1. Definición de conmutador

Dados dos operadores $\hat A$ y $\hat B$, definimos

$$ \boxed{ [\hat A,\hat B]=\hat A\hat B-\hat B\hat A } $$

Cuando

$$ [\hat A,\hat B]=0, $$

decimos que los operadores conmutan.

En los sistemas que estudiaremos, esto permite construir una base común de estados propios.

Cuando

$$ [\hat A,\hat B]\neq0, $$

en general, no podemos encontrar una base completa cuyos estados tengan simultáneamente valores definidos para ambos observables.

### Ejemplo

El momento angular orbital satisface

$$ [\hat L_x,\hat L_y]=i\hbar\hat L_z. $$

Por tanto, las tres componentes cartesianas del momento angular no pueden utilizarse simultáneamente como etiquetas de una base común.

Sin embargo,

$$ [\hat L^2,\hat L_z]=0. $$

Así podemos conocer simultáneamente la magnitud del momento angular y una de sus proyecciones.

---

## 5.2. Propiedades de los conmutadores

Estas propiedades serán utilizadas durante las demostraciones.

$$ [A,B]=-[B,A] $$$$ [A,B+C]=[A,B]+[A,C] $$$$ [AB,C]=A[B,C]+[A,C]B $$$$ [A,BC]=[A,B]C+B[A,C] $$$$ [A,A]=0. $$

---

## 5.3. ¿Qué significa que un observable conmute con el Hamiltoniano?

Para un operador sin dependencia temporal explícita, la ecuación de evolución de su valor esperado es

$$ \frac{d\langle\hat A\rangle}{dt} = \frac{i}{\hbar} \langle[\hat H,\hat A]\rangle. $$

Si

$$ [\hat H,\hat A]=0, $$

entonces

$$ \frac{d\langle\hat A\rangle}{dt}=0. $$

Esto significa que $\hat A$ representa una cantidad conservada.

Por ejemplo, si

$$ [\hat H_0,\hat L_z]=0, $$

la proyección orbital sobre el eje $z$ se conserva.

Cuando introduzcamos el acoplamiento espín–órbita encontraremos que

$$ [\hat H,\hat L_z]\neq0, $$

pero

$$ [\hat H,\hat J_z]=0. $$

Esta es precisamente la razón física y matemática por la cual cambiaremos las etiquetas de nuestros estados.

---

## 5.4. Conjunto completo de observables compatibles — CCOC

Un conjunto completo de observables compatibles es un conjunto de operadores que

1. Conmutan entre sí.
2. Admiten una base común de estados propios.
3. Permiten identificar unívocamente cada estado de esa base mediante sus valores propios.

¿Por qué necesitamos varios observables?

Porque conocer únicamente la energía puede ser insuficiente.

Por ejemplo, en el átomo de hidrógeno existen ocho estados electrónicos distintos con $n=2$ y la misma energía coulombiana.

Necesitamos observables adicionales para distinguirlos.

Para el hidrógeno sin acoplamientos de espín podemos utilizar

$$ \boxed{ \{\hat H_0,\hat L^2,\hat L_z,\hat S^2,\hat S_z\} } $$

La base viene dada por

$$ |n\ell m_\ell;s m_s\rangle. $$

---

# 6. Momento angular

## 6.1. Momento angular orbital

En mecánica clásica,

$$ \mathbf L=\mathbf r\times\mathbf p. $$

En mecánica cuántica,

$$ \boxed{ \hat{\mathbf L} = \hat{\mathbf r}\times\hat{\mathbf p} } $$

y, utilizando el operador momento,

$$ \hat{\mathbf L} = -i\hbar\mathbf r\times\nabla. $$

Sus componentes satisfacen

$$ [\hat L_x,\hat L_y]=i\hbar\hat L_z, $$$$ [\hat L_y,\hat L_z]=i\hbar\hat L_x, $$$$ [\hat L_z,\hat L_x]=i\hbar\hat L_y. $$

Definimos

$$ \hat L^2=\hat L_x^2+\hat L_y^2+\hat L_z^2. $$

Los valores propios son

$$ \boxed{ \hat L^2|\ell m_\ell\rangle = \hbar^2\ell(\ell+1)|\ell m_\ell\rangle } $$

y

$$ \boxed{ \hat L_z|\ell m_\ell\rangle = \hbar m_\ell|\ell m_\ell\rangle } $$

Por tanto, la magnitud del momento angular orbital es

$$ |\mathbf L|=\hbar\sqrt{\ell(\ell+1)}. $$

### Valores permitidos

$$ \ell=0,1,2,\ldots $$$$ m_\ell=-\ell,-\ell+1,\ldots,\ell. $$

Para un $\ell$ determinado existen

$$ \boxed{2\ell+1} $$

proyecciones posibles.

| $\ell$ | Nombre orbital | Valores de $m_\ell$ | $|\mathbf L|$ |  
|---:|---|---|---|  
| 0 | $s$ | 0 | 0 |  
| 1 | $p$ | $-1,0,1$ | $\sqrt2\hbar$ |  
| 2 | $d$ | $-2,-1,0,1,2$ | $\sqrt6\hbar$ |  
| 3 | $f$ | $-3,\ldots,3$ | $\sqrt{12}\hbar$ |

Es importante distinguir entre $\ell$ y $m_\ell$. Un estado con $\ell=1$ y $m_\ell=0$ tiene momento angular orbital de magnitud $\sqrt2\hbar$, aunque su proyección sobre $z$ sea cero.

---

## 6.2. Espín electrónico

El espín es un momento angular intrínseco de las partículas.

Para el electrón,

$$ s=\frac12. $$

Sus ecuaciones de valores propios son

$$ \hat S^2|s m_s\rangle = \hbar^2s(s+1)|s m_s\rangle, $$$$ \hat S_z|s m_s\rangle = \hbar m_s|s m_s\rangle. $$

Como

$$ s=\frac12, $$

tenemos

$$ \hat S^2|s m_s\rangle = \frac34\hbar^2|s m_s\rangle. $$

Existen dos posibles proyecciones,

$$ m_s=+\frac12,\qquad m_s=-\frac12. $$

Se representan habitualmente mediante

$$ |\uparrow\rangle= \begin{pmatrix} 1\\0 \end{pmatrix}, \qquad |\downarrow\rangle= \begin{pmatrix} 0\\1 \end{pmatrix}. $$

También utilizaremos la notación

$$ \chi_{1/2}=|\uparrow\rangle, \qquad \chi_{-1/2}=|\downarrow\rangle. $$

El espín es una propiedad cuántica intrínseca. Interpretarlo literalmente como una esfera cargada que gira sobre su eje conduce a dificultades físicas.

---

## 6.3. Espín nuclear

El protón también posee momento angular intrínseco.

Para el núcleo del hidrógeno ordinario,

$$ I=\frac12. $$

Sus proyecciones son

$$ m_I=\pm\frac12. $$

Los operadores correspondientes satisfacen

$$ \hat I^2|I m_I\rangle = \hbar^2I(I+1)|I m_I\rangle $$

y

$$ \hat I_z|I m_I\rangle = \hbar m_I|I m_I\rangle. $$

---

## 6.4. Los momentos angulares utilizados en el parcial

|Símbolo|Significado|Número cuántico|
|---|---|---|
|$\mathbf L$|Momento angular orbital relativo|$\ell$|
|$\mathbf S$|Espín electrónico|$s$|
|$\mathbf J=\mathbf L+\mathbf S$|Momento angular electrónico total|$j$|
|$\mathbf I$|Espín nuclear|$I$|
|$\mathbf F=\mathbf J+\mathbf I$|Momento angular total del átomo|$F$|

La relación entre ellos es

$$ \boxed{ \mathbf F=\mathbf L+\mathbf S+\mathbf I } $$

El parcial realiza esta suma en dos etapas.

```
Momento orbital L ───┐
                     ├── J = L + S ───┐
Espín electrónico S ─┘                │
                                      ├── F = J + I
Espín nuclear I ──────────────────────┘
```

---

# 7. Coordenadas esféricas y energía cinética

## 7.1. ¿Por qué utilizar coordenadas esféricas?

El potencial de Coulomb depende únicamente de

$$ r=\sqrt{x^2+y^2+z^2}. $$

Estas características hacen especialmente conveniente utilizar coordenadas esféricas,

$$ x=r\sin\theta\cos\phi, $$$$ y=r\sin\theta\sin\phi, $$$$ z=r\cos\theta. $$

En estas coordenadas, el operador laplaciano es

$$ \nabla^2= \frac{1}{r^2} \frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right) + \frac{1}{r^2\sin\theta} \frac{\partial}{\partial\theta} \left(\sin\theta\frac{\partial}{\partial\theta}\right) + \frac{1}{r^2\sin^2\theta} \frac{\partial^2}{\partial\phi^2}. $$

Por otro lado,

$$ \hat L^2= -\hbar^2 \left[ \frac{1}{\sin\theta} \frac{\partial}{\partial\theta} \left(\sin\theta\frac{\partial}{\partial\theta}\right) + \frac{1}{\sin^2\theta} \frac{\partial^2}{\partial\phi^2} \right]. $$

Comparando ambas expresiones,

$$ \boxed{ \nabla^2= \frac{1}{r^2} \frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right) - \frac{\hat L^2}{\hbar^2r^2} } $$

Aquí aparece naturalmente el momento angular dentro del Hamiltoniano.

---

## 7.2. Interpretación clásica de la energía cinética angular

En mecánica clásica, la velocidad puede separarse en una contribución radial y una tangencial.

$$ v^2=v_r^2+v_\perp^2. $$

Entonces,

$$ T=\frac12\mu v_r^2+\frac12\mu v_\perp^2. $$

Como

$$ L=\mu r v_\perp, $$

obtenemos

$$ v_\perp=\frac{L}{\mu r}. $$

Sustituyendo,

$$ T= \frac12\mu v_r^2 + \frac12\mu\frac{L^2}{\mu^2r^2}. $$

Simplificamos,

$$ \boxed{ T=\frac12\mu v_r^2+\frac{L^2}{2\mu r^2} } $$

Esta es la analogía clásica que permite comprender el término angular que aparece en el Hamiltoniano cuántico.

---

# 8. Armónicos esféricos y separación de variables

En un potencial central, la función de onda espacial se puede separar como

$$ \psi_{n\ell m_\ell}(r,\theta,\phi) = R_{n\ell}(r)Y_\ell^{m_\ell}(\theta,\phi). $$

Cada factor contiene información diferente.

|Factor|Significado|
|---|---|
|$R_{n\ell}(r)$|Dependencia radial de la función de onda|
|$Y_\ell^{m_\ell}(\theta,\phi)$|Dependencia angular|
|$\chi_{m_s}$|Estado de espín electrónico|
|$\eta_{m_I}$|Estado de espín nuclear|

Al incluir el espín electrónico obtenemos

$$ \boxed{ \Psi_{n\ell m_\ell m_s} = R_{n\ell}Y_\ell^{m_\ell}\chi_{m_s} } $$

Los armónicos esféricos son funciones propias de $\hat L^2$ y $\hat L_z$,

$$ \hat L^2Y_\ell^{m_\ell} = \hbar^2\ell(\ell+1)Y_\ell^{m_\ell}, $$$$ \hat L_zY_\ell^{m_\ell} = \hbar m_\ell Y_\ell^{m_\ell}. $$

Para este parcial necesitaremos únicamente

$$ Y_0^0=\frac{1}{\sqrt{4\pi}}, $$$$ Y_1^0=\sqrt{\frac{3}{4\pi}}\cos\theta, $$$$ Y_1^{\pm1} = \mp\sqrt{\frac{3}{8\pi}}\sin\theta e^{\pm i\phi}. $$

---

# 9. Degeneración energética

## 9.1. ¿Qué es la degeneración?

Dos estados son degenerados cuando son estados linealmente independientes asociados al mismo valor propio de energía.

Por ejemplo,

$$ \hat H|\psi_1\rangle=E|\psi_1\rangle $$

y

$$ \hat H|\psi_2\rangle=E|\psi_2\rangle, $$

con estados independientes.

La degeneración $g$ es la dimensión del subespacio asociado a ese valor de energía.

---

## 9.2. Degeneración del átomo de hidrógeno

La energía coulombiana no relativista está dada por

$$ \boxed{ E_n= -\frac{\mu Z^2e^4} {2(4\pi\varepsilon_0)^2\hbar^2n^2} } $$

Para el hidrógeno,

$$ E_n\approx-\frac{13.6}{n^2}\ \mathrm{eV}. $$

Por tanto,

|$n$|Energía aproximada|
|--:|--:|
|1|$-13.6\ \mathrm{eV}$|
|2|$-3.40\ \mathrm{eV}$|
|3|$-1.51\ \mathrm{eV}$|
|4|$-0.85\ \mathrm{eV}$|

Observemos algo fundamental.

La energía depende de $n$, pero no explícitamente de $\ell$, $m_\ell$ o $m_s$.

Esto significa que, dentro de esta aproximación, los orbitales $2s$ y $2p$ poseen la misma energía.

Para un valor de $n$,

$$ \ell=0,1,\ldots,n-1. $$

Cada $\ell$ admite $2\ell+1$ valores de $m_\ell$.

Por tanto, el número de estados espaciales es

$$ g_n^{\text{espacial}} = \sum_{\ell=0}^{n-1}(2\ell+1). $$

Desarrollando,

$$ g_n^{\text{espacial}} = 1+3+5+\cdots+(2n-1). $$

La suma de los primeros $n$ números impares es $n^2$.

Así,

$$ g_n^{\text{espacial}}=n^2. $$

Como existen dos proyecciones del espín electrónico,

$$ \boxed{g_n=2n^2} $$

sin contar el espín nuclear.

---

# 10. Teoría de perturbaciones

## 10.1. ¿Por qué se utiliza?

El Hamiltoniano de Coulomb describe muy bien la estructura principal del hidrógeno, pero existen interacciones adicionales que producen pequeñas modificaciones energéticas.

Podemos escribir

$$ \hat H=\hat H_0+\hat H'. $$

Aquí,

- $\hat H_0$ es el Hamiltoniano cuyo problema conocemos.
- $\hat H'$ representa una interacción adicional pequeña.

La energía puede aproximarse mediante

$$ E\approx E^{(0)}+\Delta E^{(1)}. $$

Para un estado no degenerado,

$$ \Delta E^{(1)} = \langle\psi^{(0)}|\hat H'|\psi^{(0)}\rangle. $$

Cuando existe degeneración debemos diagonalizar la perturbación dentro del subespacio degenerado.

**Esta es una de las razones fundamentales del cambio de base que solicita el parcial.**

Los estados de la base inicial pueden dejar de ser estados propios de la interacción adicional. Necesitamos encontrar sus combinaciones lineales adecuadas.

---

# 11. Suma de momentos angulares

Este es probablemente el prerrequisito matemático más importante de ambos ejercicios.

Consideremos dos momentos angulares independientes,

$$ \hat{\mathbf A},\qquad\hat{\mathbf B}. $$

Definimos el momento angular total

$$ \hat{\mathbf C}=\hat{\mathbf A}+\hat{\mathbf B}. $$

Los valores posibles del número cuántico total satisfacen la regla triangular

$$ \boxed{ c=|a-b|,|a-b|+1,\ldots,a+b } $$

y las proyecciones satisfacen

$$ \boxed{m_c=m_a+m_b}. $$

### Ejemplo 1. Momento orbital y espín electrónico

$$ \ell=1,\qquad s=\frac12. $$

Entonces,

$$ j_{\min}=\left|1-\frac12\right|=\frac12, $$$$ j_{\max}=1+\frac12=\frac32. $$

Los valores posibles son

$$ j=\frac12,\frac32. $$

### Ejemplo 2. Dos espines $1/2$

$$ j=\frac12,\qquad I=\frac12. $$

Entonces,

$$ F_{\min}=0,\qquad F_{\max}=1. $$

Por tanto,

$$ F=0,1. $$

---

## 11.1. Identidad fundamental del acoplamiento

Si

$$ \hat{\mathbf C}=\hat{\mathbf A}+\hat{\mathbf B}, $$

elevamos al cuadrado,

$$ \hat C^2= (\hat{\mathbf A}+\hat{\mathbf B}) \cdot (\hat{\mathbf A}+\hat{\mathbf B}). $$

Desarrollando,

$$ \hat C^2= \hat A^2+\hat B^2+ \hat{\mathbf A}\cdot\hat{\mathbf B} + \hat{\mathbf B}\cdot\hat{\mathbf A}. $$

Como los operadores pertenecen a grados de libertad independientes, sus componentes conmutan entre sí.

Entonces,

$$ \hat C^2= \hat A^2+\hat B^2+ 2\hat{\mathbf A}\cdot\hat{\mathbf B}. $$

Despejando,

$$ \boxed{ \hat{\mathbf A}\cdot\hat{\mathbf B} = \frac12 \left( \hat C^2-\hat A^2-\hat B^2 \right) } $$

Esta identidad permitirá resolver tanto la estructura fina como la hiperfina.

---

## 11.2. Base desacoplada y base acoplada

### Base desacoplada

Describimos individualmente los dos momentos angulares.

$$ |a m_a\rangle|b m_b\rangle. $$

Conocemos

$$ a,\quad m_a,\quad b,\quad m_b. $$

### Base acoplada

Describimos el momento angular total.

$$ |a b;c m_c\rangle. $$

Conocemos

$$ a,\quad b,\quad c,\quad m_c. $$

Ambas bases describen el mismo espacio de estados.

El cambio de base se realiza mediante los coeficientes de Clebsch–Gordan,

$$ \boxed{ |ab;cm_c\rangle = \sum_{m_a,m_b} \langle am_a,bm_b|cm_c\rangle |am_a\rangle|bm_b\rangle } $$

Estos coeficientes representan amplitudes de probabilidad de los estados desacoplados dentro de un estado acoplado.

---

## 11.3. Operadores escalera

Para construir explícitamente los estados acoplados utilizaremos los operadores de ascenso y descenso.

$$ \hat J_\pm=\hat J_x\pm i\hat J_y. $$

Su acción es

$$ \boxed{ \hat J_\pm|j,m\rangle = \hbar\sqrt{j(j+1)-m(m\pm1)} |j,m\pm1\rangle } $$

En particular,

$$ \hat J_-|j,m\rangle = \hbar\sqrt{(j+m)(j-m+1)} |j,m-1\rangle. $$

Si

$$ \mathbf J=\mathbf L+\mathbf S, $$

entonces

$$ \hat J_-=\hat L_-+\hat S_-. $$

Esta igualdad será muy importante en el numeral 1(d)(v).