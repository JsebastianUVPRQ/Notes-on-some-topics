# Ejercicio 1. Estructura fina del nivel $n=2$

Estudiamos cómo el acoplamiento entre el momento angular orbital y el espín electrónico modifica la degeneración del nivel $n=2$.

## 1(a). Momento angular y energía cinética

### i. Separación del Hamiltoniano

Partimos de

$$
\hat H_0= -\frac{\hbar^2}{2\mu} \left[ \frac1{r^2}\frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right) -\frac{\hat L^2}{\hbar^2r^2} \right] -\frac{Ze^2}{4\pi\varepsilon_0r}.
$$

El Hamiltoniano se separa en energía cinética radial, energía cinética angular y potencial coulombiano,

$$
\boxed{\hat H_0=\hat T_r+\hat T_{\mathrm{ang}}+V(r)},
$$

donde

$$
\hat T_r=-\frac{\hbar^2}{2\mu r^2}\frac{\partial}{\partial r}
\left(r^2\frac{\partial}{\partial r}\right),\qquad
\hat T_{\mathrm{ang}}=\frac{\hat L^2}{2\mu r^2},\qquad
V(r)=-\frac{Ze^2}{4\pi\varepsilon_0 r}.
$$

En el caso clásico, la velocidad perpendicular $v_\perp$ determina la energía cinética angular,

$$
L=\mu rv_\perp \quad\Rightarrow\quad T_\perp=\frac12\mu v_\perp^2 =\frac{L^2}{2\mu r^2}.
$$

Utilizando

$$
\hat L^2|\ell m_\ell\rangle= \hbar^2\ell(\ell+1)|\ell m_\ell\rangle,
$$

obtenemos

$$
\boxed{ T_{\mathrm{ang}}(r)= \frac{\hbar^2\ell(\ell+1)}{2\mu r^2} }
$$

Para los dos casos solicitados,

$$
\ell=0\Rightarrow \boxed{T_{\mathrm{ang}}=0}
$$

$$
\ell=1\Rightarrow \boxed{T_{\mathrm{ang}}(r)=\frac{\hbar^2}{\mu r^2}}
$$

Para $\ell=1$, el valor esperado requiere promediar $1/r^2$ sobre el estado radial.

### ii. Conmutadores y CCOC

Como $\hat T_r$, $V(r)$ y $r^{-2}$ conmutan con $\hat L^2$, se cumple $\boxed{[\hat H_0,\hat L^2]=0}$. Para $[\hat L^2,\hat L_z]$, las contribuciones de $\hat L_x^2$ y $\hat L_y^2$ se cancelan,

$$
\begin{aligned} [\hat L^2,\hat L_z] ={}&-i\hbar(\hat L_x\hat L_y+\hat L_y\hat L_x)\\ &+i\hbar(\hat L_y\hat L_x+\hat L_x\hat L_y)=0. \end{aligned}
$$

Como $\hat T_r$ y $V(r)$ también conmutan con $\hat L_z$, se obtiene

$$
[\hat H_0,\hat L_z]=\frac{1}{2\mu r^2}[\hat L^2,\hat L_z]=0.
$$

La simetría rotacional del potencial central conserva el momento angular orbital. Además, $\hat H_0$ es independiente del espín, de modo que un conjunto completo de observables compatibles (CCOC) es

$$
\boxed{\{\hat H_0,\hat L^2,\hat L_z,\hat S^2,\hat S_z\}}.
$$

Definiendo $|\alpha\rangle=|n\ell m_\ell;s m_s\rangle$,

$$
\begin{aligned} \hat H_0|\alpha\rangle&=E_n|\alpha\rangle,\\ \hat L^2|\alpha\rangle&=\hbar^2\ell(\ell+1)|\alpha\rangle,\\ \hat L_z|\alpha\rangle&=\hbar m_\ell|\alpha\rangle,\\ \hat S^2|\alpha\rangle&=\hbar^2s(s+1)|\alpha\rangle,\\ \hat S_z|\alpha\rangle&=\hbar m_s|\alpha\rangle. \end{aligned}
$$

## 1(b). Jerarquía y degeneración

### i. Jerarquía de números cuánticos

La energía coulombiana es

$$
E_n= -\frac{\mu Z^2e^4} {2(4\pi\varepsilon_0)^2\hbar^2n^2}.
$$

El número $n$ fija la energía y los valores permitidos $\ell=0,\ldots,n-1$. A su vez, $\ell$ fija $L^2$, la contribución cinética angular y el intervalo $m_\ell=-\ell,\ldots,\ell$. La proyección de espín $m_s=\pm 1/2$ se elige independientemente de $m_\ell$.

La energía depende solo de $n$ por la simetría adicional del potencial de Coulomb.

### ii. Enumeración de los estados con $n=2$

Para $n=2$ se permiten $\ell=0,1$. A cada par $(\ell,m_\ell)$ le corresponden dos proyecciones del espín.

|Estado|Subespacio|$\ell$|$m_\ell$|$m_s$|
|---:|---|---:|---:|---:|
|1|$2s$|0|0|$+1/2$|
|2|$2s$|0|0|$-1/2$|
|3|$2p$|1|$-1$|$+1/2$|
|4|$2p$|1|$-1$|$-1/2$|
|5|$2p$|1|0|$+1/2$|
|6|$2p$|1|0|$-1/2$|
|7|$2p$|1|1|$+1/2$|
|8|$2p$|1|1|$-1/2$|

Como $g_{n\ell}=(2\ell+1)(2s+1)$, los subespacios $2s$ y $2p$ aportan dos y seis estados con energía $E_2$,

$$
\boxed{g_2=2+6=8},\qquad g_n=2n^2.
$$

## 1(c). Representación en coordenadas esféricas

La función de onda desacoplada es

$$
\Psi_{n\ell m_\ell m_s} = R_{n\ell}(r)Y_\ell^{m_\ell}(\theta,\phi)\chi_{m_s}.
$$

Para $n=2$, los armónicos esféricos dan las siguientes funciones de onda para cada $m_s=\pm1/2$,

$$
\begin{aligned}
\Psi_{200m_s} &= \frac{R_{20}(r)}{\sqrt{4\pi}}\chi_{m_s},\\
\Psi_{210m_s} &= R_{21}(r)\sqrt{\frac{3}{4\pi}}\cos\theta\,\chi_{m_s},\\
\Psi_{211m_s} &= -R_{21}(r)\sqrt{\frac{3}{8\pi}}\sin\theta\,e^{i\phi}\chi_{m_s},\\
\Psi_{21,-1,m_s} &= R_{21}(r)\sqrt{\frac{3}{8\pi}}\sin\theta\,e^{-i\phi}\chi_{m_s}.
\end{aligned}
$$

**Interpretación física**

- Para $\ell=0$, la función es esféricamente simétrica.
- Para $\ell=1,m_\ell=0$, la densidad es proporcional a $\cos^2\theta$, con un plano nodal en $xy$.
- Para $\ell=1,m_\ell=\pm1$, la densidad es proporcional a $\sin^2\theta$. Ambos estados tienen igual densidad angular, pero fases y proyecciones orbitales opuestas.

## 1(d). Acoplamiento espín–órbita

La interacción entre el momento angular orbital y el espín electrónico se representa mediante

$$
\hat H_{SO}=\xi(r)\hat{\mathbf L}\cdot\hat{\mathbf S}.
$$

Para el potencial de Coulomb, $dV/dr=Ze^2/(4\pi\varepsilon_0r^2)$, de modo que

$$
\xi(r)=\frac{1}{2m_e^2c^2r}\frac{dV}{dr}
=\boxed{\frac{Ze^2}{8\pi\varepsilon_0m_e^2c^2r^3}}.
$$

### i. Identidad del producto escalar y cambio de base

Al elevar al cuadrado $\mathbf J=\mathbf L+\mathbf S$, obtenemos $J^2=L^2+S^2+2\mathbf L\cdot\mathbf S$. Por ello,

$$
\boxed{\mathbf L\cdot\mathbf S=\tfrac12(J^2-L^2-S^2)}.
$$

Por tanto,

$$
\hat H_{SO}= \frac{\xi(r)}2 (\hat J^2-\hat L^2-\hat S^2).
$$

La base desacoplada deja de ser conveniente porque

$$
\mathbf L\cdot\mathbf S= L_zS_z+\frac12(L_+S_-+L_-S_+).
$$

Los operadores escalera cambian $m_\ell$ y $m_s$ en sentidos opuestos y conservan $m_j=m_\ell+m_s$. Por ello, la parte angular de la perturbación es diagonal en la base acoplada $|n\ell sjm_j\rangle$.

### ii. CCOC y conmutadores

Con $\hat H=\hat H_0+\hat H_{SO}$, el nuevo CCOC es

$$
\boxed{\{\hat H,\hat L^2,\hat S^2,\hat J^2,\hat J_z\}}.
$$

Sus ecuaciones de valores propios son

$$
\hat J^2|n\ell sjm_j\rangle = \hbar^2j(j+1)|n\ell sjm_j\rangle,
$$

$$
\hat J_z|n\ell sjm_j\rangle = \hbar m_j|n\ell sjm_j\rangle.
$$

Utilizando las relaciones de conmutación,

$$
[\hat H_{SO},\hat L_z] = i\hbar\xi(r)(\hat L_x\hat S_y-\hat L_y\hat S_x),
$$

$$
[\hat H_{SO},\hat S_z] = -i\hbar\xi(r)(\hat L_x\hat S_y-\hat L_y\hat S_x).
$$

Los conmutadores son, en general, distintos de cero y de signo opuesto. Al sumarlos se obtiene

$$
\boxed{[\hat H_{SO},\hat J_z]=[\hat H_{SO},\hat L_z+\hat S_z]=0}.
$$

La interacción intercambia momento angular entre las contribuciones orbital y de espín y conserva la proyección total.

### iii. Valores de $j$ y correcciones energéticas

La regla triangular $j=|\ell-s|,\ldots,\ell+s$ da, para $\ell=1$ y $s=1/2$,

$$
\boxed{j=\tfrac12,\ \tfrac32}.
$$

La corrección energética de primer orden es

$$
\Delta E_{n\ell j}= \frac{\xi_{n\ell}}2 [j(j+1)-\ell(\ell+1)-s(s+1)],
$$

donde $\xi_{n\ell}=\hbar^2\langle\xi(r)\rangle_{n\ell}$ tiene unidades de energía.

Para los dos estados $2p$ se obtiene

$$
\begin{aligned}
\Delta E_{2p_{1/2}}&=\frac{\xi_{21}}2\left[\frac34-2-\frac34\right]=-\xi_{21},\\
\Delta E_{2p_{3/2}}&=\frac{\xi_{21}}2\left[\frac{15}4-2-\frac34\right]=\frac{\xi_{21}}2.
\end{aligned}
$$

La separación energética es, por tanto,

$$
\boxed{E_{2p_{3/2}}-E_{2p_{1/2}}=\tfrac32\xi_{21}}.
$$

### iv. Reorganización de los estados degenerados

La degeneración asociada a cada valor de $j$ es

$$
g_j=2j+1.
$$

|Estado|$m_j$|Degeneración|Corrección|
|---|---|---:|---:|
|$2p_{1/2}$|$\pm1/2$|2|$-\xi_{21}$|
|$2p_{3/2}$|$\pm1/2,\pm3/2$|4|$\xi_{21}/2$|

Los seis estados $2p$ se reparten en un doblete y un cuarteto. Dentro de cada multiplete, la simetría rotacional mantiene degenerados los estados con distinto $m_j$.

### v. Coeficientes de Clebsch–Gordan

Para $m_j=1/2$, las combinaciones desacopladas son $|0,\uparrow\rangle$ y $|1,\downarrow\rangle$, donde el número indica $m_\ell$ y la flecha indica $m_s=\pm1/2$.

**Descenso desde el estado de máxima proyección.** Como $|3/2,3/2\rangle=|1,\uparrow\rangle$ y $J_-=L_-+S_-$,

$$
\hbar\sqrt3\left|\tfrac32,\tfrac12\right\rangle
=J_-|1,\uparrow\rangle
=\hbar\sqrt2|0,\uparrow\rangle+\hbar|1,\downarrow\rangle.
$$

Al dividir por $\hbar\sqrt3$, se obtiene

$$
\boxed{\left|\tfrac32,\tfrac12\right\rangle
=\sqrt{\tfrac23}|0,\uparrow\rangle+\sqrt{\tfrac13}|1,\downarrow\rangle}.
$$

**Estado ortogonal.** Para $j=1/2$ escribimos

$$
\left|\frac12,\frac12\right\rangle = a|0,\uparrow\rangle+b|1,\downarrow\rangle.
$$

Por ortogonalidad y normalización,

$$
\sqrt{\frac23}a+\sqrt{\frac13}b=0,
$$

$$
|a|^2+|b|^2=1.
$$

Una elección de fase da

$$
\boxed{ \left|\frac12,\frac12\right\rangle = -\sqrt{\frac13}|0,\uparrow\rangle +\sqrt{\frac23}|1,\downarrow\rangle }
$$

**Representación en coordenadas**

$$
\boxed{ \Psi_{\frac32,\frac12} = R_{21} \left[ \sqrt{\frac23}Y_1^0\chi_{1/2} +\sqrt{\frac13}Y_1^1\chi_{-1/2} \right] }
$$

$$
\boxed{ \Psi_{\frac12,\frac12} = R_{21} \left[ -\sqrt{\frac13}Y_1^0\chi_{1/2} +\sqrt{\frac23}Y_1^1\chi_{-1/2} \right] }
$$

Los cuadrados de los coeficientes representan las probabilidades de obtener cada configuración desacoplada.

### vi. Diagrama energético

#### Únicamente acoplamiento espín–órbita

Para $2s$, como $\ell=0$,

$$
\Delta E_{2s_{1/2}}^{SO}=0.
$$

```mermaid
flowchart BT

    A["n = 2<br/>g = 8<br/>E = E₂"]

    B["2s<br/>g = 2"]
    C["2p<br/>g = 6"]

    D["2s₁/₂<br/>g = 2<br/>E = E₂"]
    E["2p₁/₂<br/>g = 2<br/>E = E₂ − ξ₂₁"]
    F["2p₃/₂<br/>g = 4<br/>E = E₂ + ξ₂₁/2"]

    A --> B
    A --> C
    B --> D
    C --> E
    C --> F

    classDef coulomb fill:#e8f4ff,stroke:#1f6feb,color:#000;
    classDef orbital fill:#fff3e0,stroke:#e67e22,color:#000;
    classDef so fill:#e8ffe8,stroke:#2e7d32,color:#000;

    class A coulomb;
    class B,C orbital;
    class D,E,F so;
```

#### Estructura fina completa

Al incorporar las correcciones cinética relativista, espín–órbita y de Darwin, el Hamiltoniano es

$$
\hat H_{\mathrm{fs}} = \hat H_0+\hat H_{\mathrm{rel}}+\hat H_{SO}+\hat H_D.
$$

|Corrección|Expresión|
|---|---|
|Cinética relativista|$\displaystyle-\frac{\hat p^4}{8m_e^3c^2}$|
|Espín–órbita|$\xi(r)\mathbf L\cdot\mathbf S$|
|Darwin|$\displaystyle\frac{\hbar^2}{8m_e^2c^2}\nabla^2V$|

En el modelo de estructura fina completa, la energía depende de $n$ y $j$. El nivel con $j=1/2$ queda por debajo del nivel con $j=3/2$.

```mermaid
flowchart BT

    REF["Referencia coulombiana<br/>E₂"]

    subgraph N2["n = 2 · g = 8"]
        direction BT
        S12P12["2s₁/₂ (g = 2) + 2p₁/₂ (g = 2)<br/>g total = 4<br/>E = E(2, 1/2)"]
        P32["2p₃/₂<br/>g = 4<br/>E = E(2, 3/2)"]
    end

    P32 -.-|"ΔEfs"| S12P12
    REF --> S12P12
    REF --> P32

    classDef coulomb fill:#e8f4ff,stroke:#1f6feb,color:#000;
    classDef level fill:#e8ffe8,stroke:#2e7d32,color:#000;
    class REF coulomb;
    class P32,S12P12 level;
```

Al despreciar el desplazamiento de Lamb, $2s_{1/2}$ y $2p_{1/2}$ permanecen degenerados porque comparten $n$ y $j$.

# Ejercicio 2. Estructura hiperfina del hidrógeno

La estructura hiperfina surge al acoplar el momento angular electrónico $\mathbf J$ con el espín nuclear $\mathbf I$. El momento angular total del átomo es $\mathbf F=\mathbf J+\mathbf I$.

## 2(a). Estado orbital y energía cinética angular

### i. Función de onda del estado fundamental

En el estado fundamental, $n=1$ y $\ell=m_\ell=0$. Con $a_\mu$ como radio de Bohr para la masa reducida, la función espacial es

$$
\boxed{\psi_{100}(r)=R_{10}(r)Y_0^0=\frac{R_{10}(r)}{\sqrt{4\pi}}
=\frac{e^{-r/a_\mu}}{\sqrt{\pi a_\mu^3}}}.
$$

Como $\hat L^2Y_0^0=0$, la contribución cinética angular se anula,

$$
\hat T_{\mathrm{ang}}\psi_{100}=\frac{R_{10}}{2\mu r^2}\hat L^2Y_0^0=0.
$$

La energía cinética proviene de la parte radial. Por el teorema del virial para el potencial coulombiano,

$$
\boxed{\langle T\rangle=-E_1\approx13.6\ \mathrm{eV}}.
$$

### ii. Valores propios y simetría esférica

Como $\ell=m_\ell=0$,

$$
\boxed{\hat L^2|100\rangle=0}
$$

$$
\boxed{\hat L_z|100\rangle=0}
$$

La función de onda es independiente de $\theta$ y $\phi$, por lo que su densidad de probabilidad permanece invariable ante cualquier rotación.

## 2(b). Estados electrónicos e hiperfinos

### i. Estados antes de la interacción hiperfina

En el estado fundamental, $j=I=1/2$. La base $|n\ell sjm_j\rangle|Im_I\rangle$ corresponde al CCOC

$$
\boxed{\{\hat H_{\mathrm{fs}},\hat L^2,\hat S^2,\hat J^2,\hat J_z,\hat I^2,\hat I_z\}}.
$$

Las flechas indican, en orden, las proyecciones electrónica y nuclear. Su suma es $m_F=m_j+m_I$.

| Estado | $m_j$ | $m_I$ | $m_F$ |
|---|---:|---:|---:|
| $\uparrow\uparrow$ | $+1/2$ | $+1/2$ | $+1$ |
| $\uparrow\downarrow$ | $+1/2$ | $-1/2$ | $0$ |
| $\downarrow\uparrow$ | $-1/2$ | $+1/2$ | $0$ |
| $\downarrow\downarrow$ | $-1/2$ | $-1/2$ | $-1$ |

Sin interacción hiperfina ni campos externos, la energía es independiente de $m_j$ y $m_I$. La degeneración es $g=(2j+1)(2I+1)=4$.

### ii. Momento angular total del átomo

Para $\hat{\mathbf F}=\hat{\mathbf J}+\hat{\mathbf I}$, la regla de adición permite $F=|j-I|,\ldots,j+I$. El estado de máxima proyección genera el multiplete $F=j+I$. Los multipletes restantes completan la dimensión original,

$$
\sum_F(2F+1)=(2j+1)(2I+1).
$$

Con $j=I=1/2$ resultan dos valores, $\boxed{F=0,1}$.

Las ecuaciones de valores propios son

$$
\boxed{ \hat F^2|Fm_F\rangle= \hbar^2F(F+1)|Fm_F\rangle }
$$

$$
\boxed{ \hat F_z|Fm_F\rangle= \hbar m_F|Fm_F\rangle }
$$

### iii. Nuevo CCOC

Al incorporar la interacción hiperfina, utilizamos

$$
\boxed{ \{\hat H,\hat L^2,\hat S^2, \hat J^2,\hat I^2,\hat F^2,\hat F_z\} }
$$

Como

$$
\mathbf I\cdot\mathbf J= I_zJ_z+\frac12(I_+J_-+I_-J_+),
$$

la interacción modifica las proyecciones individuales, conservando

$$
m_F=m_j+m_I.
$$

Los conmutadores satisfacen

$$
[\hat H_{\mathrm{hfs}},\hat J_z] = -[\hat H_{\mathrm{hfs}},\hat I_z]\neq0
$$

en general.

Por tanto,

$$
\boxed{ [\hat H_{\mathrm{hfs}},\hat F_z]=0 }
$$

## 2(c). Separación hiperfina y degeneración

### i. Correcciones energéticas

De $F^2=J^2+I^2+2\mathbf I\cdot\mathbf J$ se obtiene

$$
\mathbf I\cdot\mathbf J=\tfrac12(F^2-I^2-J^2).
$$

Con $A$ expresada en unidades de energía, la interacción es

$$
\hat H_{\mathrm{hfs}}=\frac{A}{\hbar^2}\hat{\mathbf I}\cdot\hat{\mathbf J}.
$$

Así,

$$
\boxed{ \Delta E_F= \frac A2[F(F+1)-I(I+1)-j(j+1)] }
$$

Para $I=j=1/2$, ambos términos $I(I+1)$ y $j(j+1)$ valen $3/4$. Sustituyendo,

$$
\begin{aligned}
\Delta E_{F=1}&=\frac A2\left(2-\frac32\right)=\frac A4,\\
\Delta E_{F=0}&=\frac A2\left(0-\frac32\right)=-\frac{3A}4.
\end{aligned}
$$

La separación entre el triplete y el singlete es

$$
\boxed{\Delta E_{\mathrm{hfs}}=E_{F=1}-E_{F=0}=A}.
$$

### ii. Degeneraciones

La degeneración $g_F=2F+1$ distribuye los cuatro estados originales en un triplete ($F=1$, $g_1=3$) y un singlete ($F=0$, $g_0=1$).

```mermaid
flowchart LR

    REF["1s<br/>g = 4<br/>E₀"]

    subgraph HFS["Estructura hiperfina"]
        direction BT
        F0["F = 0 (Singlete)<br/>g = 1<br/>E₀ − 3A/4"]
        F1["F = 1 (Triplete)<br/>g = 3<br/>E₀ + A/4"]
    end

    F1 -.-|"ΔE = A"| F0
    REF --> F0
    REF --> F1

    classDef coulomb fill:#e8f4ff,stroke:#1f6feb,color:#000;
    classDef level fill:#e8ffe8,stroke:#2e7d32,color:#000;
    class REF coulomb;
    class F0,F1 level;
```

Por simetría rotacional, los tres valores de $m_F$ del triplete tienen la misma energía.

## 2(d). Kets acoplados y funciones de onda

### i. Construcción de los estados

#### Paso 1. Estado de máxima proyección

Para $m_F=1$, la única combinación posible es

$$
\boxed{|1,1\rangle=|\uparrow\uparrow\rangle}
$$

#### Paso 2. Aplicar el operador de descenso

El operador $F_-=J_-+I_-$ actúa sobre el estado de máxima proyección según

$$
F_-|1,1\rangle=\hbar\sqrt2\,|1,0\rangle
=\hbar\bigl(|\downarrow\uparrow\rangle+|\uparrow\downarrow\rangle\bigr).
$$

De ahí se obtiene

$$
\boxed{ |1,0\rangle= \frac{|\uparrow\downarrow\rangle+ |\downarrow\uparrow\rangle}{\sqrt2} }
$$

Aplicando nuevamente $F_-$,

$$
\boxed{|1,-1\rangle=|\downarrow\downarrow\rangle}
$$

#### Paso 3. Construir el singlete

El estado restante tiene $m_F=0$ y debe ser ortogonal a $|1,0\rangle$.

Proponemos

$$
|0,0\rangle= a|\uparrow\downarrow\rangle+ b|\downarrow\uparrow\rangle.
$$

La ortogonalidad exige $a+b=0$ y la normalización, $|a|^2+|b|^2=1$. Una elección de fase da

$$
\boxed{ |0,0\rangle= \frac{|\uparrow\downarrow\rangle- |\downarrow\uparrow\rangle}{\sqrt2} }
$$

#### Paso 4. Verificación de los valores propios

En la base ordenada

$$
\{ |\uparrow\uparrow\rangle, |\uparrow\downarrow\rangle, |\downarrow\uparrow\rangle, |\downarrow\downarrow\rangle \},
$$

los operadores son

$$
F_z=\hbar \begin{pmatrix} 1&0&0&0\\ 0&0&0&0\\ 0&0&0&0\\ 0&0&0&-1 \end{pmatrix},
$$

$$
F^2=\hbar^2 \begin{pmatrix} 2&0&0&0\\ 0&1&1&0\\ 0&1&1&0\\ 0&0&0&2 \end{pmatrix}.
$$

Al aplicar las matrices se obtienen los siguientes autovalores simultáneos.

| Estado $(F,m_F)$ | Autovalor de $F^2$ | Autovalor de $F_z$ |
|---|---:|---:|
| $(1,1)$ | $2\hbar^2$ | $+\hbar$ |
| $(1,0)$ | $2\hbar^2$ | $0$ |
| $(1,-1)$ | $2\hbar^2$ | $-\hbar$ |
| $(0,0)$ | $0$ | $0$ |

### ii. Función de onda completa

Para el estado fundamental,

$$
\boxed{ \Psi_{Fm_F}(r,\theta,\phi) = R_{10}(r)Y_0^0(\theta,\phi)|Fm_F\rangle }
$$

Los cuatro estados comparten la parte espacial $1s$. En este modelo, la interacción hiperfina actúa sobre el estado interno de espín.9+++++++++++++++++++++++++++++++++++++++++++++++++

Para un estado general, se acoplan primero $\mathbf L+\mathbf S=\mathbf J$ y después $\mathbf J+\mathbf I=\mathbf F$.

La función resultante es

$$
\boxed{ \begin{aligned} \Psi_{n\ell sjIFm_F} ={}&R_{n\ell}(r) \sum_{\substack{m_\ell,m_s\\m_j,m_I}} \langle\ell m_\ell,sm_s|jm_j\rangle\\ &\times\langle jm_j,Im_I|Fm_F\rangle\\ &\times Y_\ell^{m_\ell}\chi_{m_s}\eta_{m_I}. \end{aligned} }
$$

Los factores $R_{n\ell}$ y $Y_\ell^{m_\ell}$ describen la parte espacial. Los espinores $\chi_{m_s}$ y $\eta_{m_I}$ corresponden al electrón y al núcleo. El primer coeficiente de Clebsch–Gordan acopla $\ell$ y $s$ para formar $j$, y el segundo acopla $j$ e $I$ para formar $F$.

## 2(e). Jerarquía energética

### i. Diagrama y observables compatibles

La jerarquía general es

$$
\boxed{n\rightarrow\ell\rightarrow j\rightarrow F\rightarrow m_F}
$$

Para el estado fundamental,

```mermaid
flowchart TD

    A["n = 1"]
    B["ℓ = 0"]
    C["j = 1/2"]
    D["F = 0"]
    E["F = 1"]
    F["mF = 0"]
    G["mF = −1"]
    H["mF = 0"]
    I["mF = 1"]

    A --> B --> C
    C --> D
    C --> E
    D --> F
    E --> G
    E --> H
    E --> I

    classDef n fill:#e8f4ff,stroke:#1f6feb,color:#000;
    classDef l fill:#fff3e0,stroke:#e67e22,color:#000;
    classDef j fill:#f3e5f5,stroke:#8e24aa,color:#000;
    classDef F fill:#e8ffe8,stroke:#2e7d32,color:#000;
    classDef mf fill:#fdecea,stroke:#c0392b,color:#000;

    class A n;
    class B l;
    class C j;
    class D,E F;
    class F,G,H,I mf;
```

| Escala | Observables compatibles | Niveles que distingue | Degeneración restante |
|---|---|---|---|
| Coulombiana | $H_0,L^2,L_z,S^2,S_z,I^2,I_z$ | $n$ | $\ell,m_\ell,m_s,m_I$ |
| Fina | $H_{\mathrm{fs}},L^2,S^2,J^2,J_z,I^2,I_z$ | $j$ para un mismo $n$ | $m_j,m_I$ y ciertos $\ell$ |
| Hiperfina | $H,L^2,S^2,J^2,I^2,F^2,F_z$ | $F$ dentro de un nivel electrónico | $m_F$ |
| Zeeman débil | $H_Z^{\mathrm{tot}},L^2,S^2,J^2,I^2,F^2,F_z$ (aproximación lineal) | $m_F$ dentro de un multiplete | Depende del nivel |

**Efecto Zeeman débil.** Un campo magnético externo introduce una dirección privilegiada y produce aproximadamente la corrección

$$
\Delta E_Z=g_F\mu_BBm_F.
$$

Aquí $H_Z^{\mathrm{tot}}$ incluye el campo externo. A campos suficientemente intensos, $F$ deja de ser una buena etiqueta y se recuperan las proyecciones $m_j,m_I$.

### ii. Línea de 21 cm del hidrógeno

La transición entre $F=1$ y $F=0$ produce un fotón de energía

$$
\Delta E=h\nu=\frac{hc}{\lambda}.
$$

Con $\lambda=21.1\ \mathrm{cm}=0.211\ \mathrm m$, la frecuencia es

$$
\nu=\frac{c}{\lambda}=\frac{2.998\times10^8\ \mathrm{m/s}}{0.211\ \mathrm m}
\approx\boxed{1.42\ \mathrm{GHz}}.
$$

La energía del fotón resulta

$$
\Delta E=(6.626\times10^{-34}\ \mathrm{J\,s})(1.421\times10^9\ \mathrm{s^{-1}})
\approx\boxed{9.41\times10^{-25}\ \mathrm J\approx5.88\times10^{-6}\ \mathrm{eV}}.
$$

|Transición|Energía aproximada|Frecuencia|
|---|---:|---:|
|Electrónica $2\rightarrow1$|$10.2\ \mathrm{eV}$|$2.47\times10^{15}\ \mathrm{Hz}$|
|Estructura fina $2p$|$4.5\times10^{-5}\ \mathrm{eV}$|$1.09\times10^{10}\ \mathrm{Hz}$|
|Estructura hiperfina $1s$|$5.88\times10^{-6}\ \mathrm{eV}$|$1.42\times10^9\ \mathrm{Hz}$|

La escala fina se toma del [diagrama de niveles del hidrógeno alojado en el CERN](https://indico.cern.ch/event/730318/contributions/3012593/attachments/1676487/2691742/Venumadhav.pdf#page=3).

Para las tres transiciones consideradas,

$$
\boxed{ \Delta E_{\mathrm{electrónica}} \gg \Delta E_{\mathrm{fina}} > \Delta E_{\mathrm{hiperfina}} }
$$

La pequeña separación hiperfina explica que la radiación emitida pertenezca a la región de las ondas de radio.
