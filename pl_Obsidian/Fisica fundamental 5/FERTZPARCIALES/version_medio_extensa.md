
# Tercer parcial de Física Fundamental V

## Fundamentos conceptuales y solución resumida paso a paso

Esta versión conserva los conceptos necesarios, las demostraciones matemáticas y las interpretaciones físicas, reduciendo las explicaciones repetitivas y los cálculos algebraicos elementales.

---

# I. Prerrequisitos y fundamentos conceptuales

## 1. Hamiltoniano del átomo de hidrógeno

El átomo de hidrógeno constituye un problema de dos cuerpos, electrón y núcleo, que puede simplificarse mediante la separación del movimiento del centro de masa y el movimiento relativo.

Definiendo la masa reducida

$$ \mu=\frac{m_em_N}{m_e+m_N}, $$

el Hamiltoniano interno es

$$ \boxed{ \hat H_0=-\frac{\hbar^2}{2\mu}\nabla^2 -\frac{Ze^2}{4\pi\varepsilon_0r} } $$

El primer término representa la energía cinética y el segundo la energía potencial electrostática.

Como el potencial depende únicamente de $r$, existe simetría esférica y resulta conveniente utilizar coordenadas esféricas.

## 2. Operadores, conmutadores y observables compatibles

Un observable físico se representa mediante un operador que satisface una ecuación de valores propios,

$$ \hat A|a\rangle=a|a\rangle. $$

El conmutador entre dos operadores se define como

$$ [\hat A,\hat B]=\hat A\hat B-\hat B\hat A. $$

Si dos observables conmutan, pueden admitir una base común de estados propios.

Si además

$$ [\hat H,\hat A]=0, $$

y $\hat A$ no depende explícitamente del tiempo, representa una cantidad conservada.

Un **conjunto completo de observables compatibles (CCOC)** permite identificar unívocamente los estados de una base mediante sus valores propios.

## 3. Momento angular

Los momentos angulares utilizados en el parcial son los siguientes.

|Operador|Significado físico|Número cuántico|
|---|---|---|
|$\mathbf L$|Momento angular orbital|$\ell$|
|$\mathbf S$|Espín electrónico|$s$|
|$\mathbf J=\mathbf L+\mathbf S$|Momento angular electrónico total|$j$|
|$\mathbf I$|Espín nuclear|$I$|
|$\mathbf F=\mathbf J+\mathbf I$|Momento angular total del átomo|$F$|

Para cualquier momento angular $\mathbf K$,

$$ \hat K^2|km\rangle=\hbar^2k(k+1)|km\rangle, $$$$ \hat K_z|km\rangle=\hbar m|km\rangle. $$

Los valores de la proyección son

$$ m=-k,-k+1,\ldots,k. $$

Por tanto, existen $2k+1$ proyecciones posibles.

## 4. Números cuánticos y degeneración

|Número cuántico|Valores permitidos|Información|
|---|---|---|
|$n$|$1,2,\ldots$|Energía coulombiana|
|$\ell$|$0,\ldots,n-1$|Momento angular orbital|
|$m_\ell$|$-\ell,\ldots,\ell$|Proyección orbital|
|$s$|$1/2$|Espín electrónico|
|$m_s$|$\pm1/2$|Proyección del espín|

La degeneración es el número de estados linealmente independientes que poseen la misma energía.

Para el hidrógeno no relativista, incluyendo el espín electrónico,

$$ \boxed{g_n=2n^2} $$

## 5. Acoplamiento de momentos angulares

Cuando dos momentos angulares interactúan, resulta conveniente definir

$$ \mathbf C=\mathbf A+\mathbf B. $$

Los valores posibles del momento angular total satisfacen

$$ \boxed{c=|a-b|,\ldots,a+b} $$

y

$$ m_c=m_a+m_b. $$

Elevando al cuadrado,

$$ C^2=A^2+B^2+2\mathbf A\cdot\mathbf B. $$

Por tanto,

$$ \boxed{ \mathbf A\cdot\mathbf B= \frac12(C^2-A^2-B^2) } $$

Esta identidad permite calcular las correcciones energéticas de ambos ejercicios.

## 6. Base acoplada y desacoplada

La base desacoplada describe las proyecciones individuales,

$$ |am_a\rangle|bm_b\rangle. $$

La base acoplada describe el momento angular resultante,

$$ |ab;cm_c\rangle. $$

La transformación entre ambas bases utiliza los coeficientes de Clebsch–Gordan,

$$ |ab;cm_c\rangle= \sum_{m_a,m_b} \langle am_a,bm_b|cm_c\rangle |am_a\rangle|bm_b\rangle. $$

Para construir estos estados utilizaremos el operador de descenso,

$$ \boxed{ \hat K_-|k,m\rangle= \hbar\sqrt{(k+m)(k-m+1)}|k,m-1\rangle } $$

---

# II. Ejercicio 1. Estructura fina del nivel $n=2$

El objetivo es estudiar cómo el acoplamiento entre el momento angular orbital y el espín electrónico modifica la degeneración energética del nivel $n=2$.

# 1(a). Momento angular y energía cinética

## i. Separación del Hamiltoniano

Partimos de

$$ \hat H_0= -\frac{\hbar^2}{2\mu} \left[ \frac1{r^2}\frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right) -\frac{\hat L^2}{\hbar^2r^2} \right] -\frac{Ze^2}{4\pi\varepsilon_0r}. $$

Distribuyendo el factor exterior,

$$ \boxed{ \hat H_0=\hat T_r+\frac{\hat L^2}{2\mu r^2}+V(r) } $$

donde

$$ \hat T_r= -\frac{\hbar^2}{2\mu r^2} \frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right) $$

es la energía cinética radial,

$$ \hat T_{\mathrm{ang}}=\frac{\hat L^2}{2\mu r^2} $$

es la energía cinética angular y

$$ V(r)=-\frac{Ze^2}{4\pi\varepsilon_0r} $$

es la energía potencial.

El operador $\hat L^2$ interviene porque describe la contribución angular del movimiento. Su equivalente clásico se obtiene mediante

$$ L=\mu rv_\perp \quad\Rightarrow\quad T_\perp=\frac12\mu v_\perp^2 =\frac{L^2}{2\mu r^2}. $$

Utilizando

$$ \hat L^2|\ell m_\ell\rangle= \hbar^2\ell(\ell+1)|\ell m_\ell\rangle, $$

obtenemos

$$ \boxed{ T_{\mathrm{ang}}(r)= \frac{\hbar^2\ell(\ell+1)}{2\mu r^2} } $$

Para los dos casos solicitados,

$$ \ell=0\Rightarrow \boxed{T_{\mathrm{ang}}=0} $$$$ \ell=1\Rightarrow \boxed{T_{\mathrm{ang}}(r)=\frac{\hbar^2}{\mu r^2}} $$

El segundo resultado es un término dependiente de $r$. Su valor esperado requiere promediar sobre la función radial.

---

## ii. Conmutadores y CCOC

Como los operadores radiales y angulares actúan sobre variables independientes,

$$ [\hat T_r,\hat L^2]=[V(r),\hat L^2]=0. $$

Entonces,

$$ [\hat H_0,\hat L^2] = [\hat T_r,\hat L^2] + \frac1{2\mu r^2}[\hat L^2,\hat L^2] + [V,\hat L^2]. $$

Por tanto,

$$ \boxed{[\hat H_0,\hat L^2]=0} $$

Además,

$$ [\hat L^2,\hat L_z] = [\hat L_x^2,\hat L_z]+[\hat L_y^2,\hat L_z]. $$

Utilizando las relaciones de conmutación del momento angular,

$$ \begin{aligned} [\hat L^2,\hat L_z] ={}&-i\hbar(\hat L_x\hat L_y+\hat L_y\hat L_x)\\ &+i\hbar(\hat L_y\hat L_x+\hat L_x\hat L_y)=0. \end{aligned} $$

Así,

$$ \boxed{[\hat L^2,\hat L_z]=0} $$

y consecuentemente,

$$ [\hat H_0,\hat L_z] = [\hat T_r,\hat L_z] + \frac{[\hat L^2,\hat L_z]}{2\mu r^2} +[V,\hat L_z]=0. $$$$ \boxed{[\hat H_0,\hat L_z]=0} $$

La simetría rotacional del potencial central implica la conservación del momento angular orbital.

Como $\hat H_0$ es independiente del espín, el CCOC es

$$ \boxed{ \{\hat H_0,\hat L^2,\hat L_z,\hat S^2,\hat S_z\} } $$

Definiendo $|\alpha\rangle=|n\ell m_\ell;s m_s\rangle$,

$$ \begin{aligned} \hat H_0|\alpha\rangle&=E_n|\alpha\rangle,\\ \hat L^2|\alpha\rangle&=\hbar^2\ell(\ell+1)|\alpha\rangle,\\ \hat L_z|\alpha\rangle&=\hbar m_\ell|\alpha\rangle,\\ \hat S^2|\alpha\rangle&=\hbar^2s(s+1)|\alpha\rangle,\\ \hat S_z|\alpha\rangle&=\hbar m_s|\alpha\rangle. \end{aligned} $$

Estos observables determinan la energía, las magnitudes de los momentos angulares orbital y de espín, y sus respectivas proyecciones.

---

# 1(b). Jerarquía y degeneración

## i. Jerarquía de números cuánticos

La energía coulombiana es

$$ E_n= -\frac{\mu Z^2e^4} {2(4\pi\varepsilon_0)^2\hbar^2n^2}. $$

La jerarquía es

$$ \boxed{n\rightarrow\ell\rightarrow m_\ell\rightarrow m_s} $$

- $n$ determina la energía y restringe los valores de $\ell$.
- $\ell$ determina $L^2$ y la contribución cinética angular.
- $m_\ell$ determina la proyección $L_z$.
- $m_s$ determina la proyección $S_z$, independientemente de $m_\ell$.

La dependencia exclusiva de la energía en $n$ es una propiedad particular del potencial de Coulomb, que presenta una simetría adicional a la rotacional.

## ii. Enumeración de los estados con $n=2$

Para $n=2$,

$$ \ell=0,1. $$

Para cada configuración orbital existen dos proyecciones del espín.

|Estado|Subespacio|$\ell$|$m_\ell$|$m_s$|
|--:|---|--:|--:|--:|
|1|$2s$|0|0|$+1/2$|
|2|$2s$|0|0|$-1/2$|
|3|$2p$|1|$-1$|$+1/2$|
|4|$2p$|1|$-1$|$-1/2$|
|5|$2p$|1|0|$+1/2$|
|6|$2p$|1|0|$-1/2$|
|7|$2p$|1|1|$+1/2$|
|8|$2p$|1|1|$-1/2$|

Calculamos la degeneración,

$$ g_{2s}=(2\ell+1)(2s+1)=1(2)=2, $$$$ g_{2p}=3(2)=6. $$

Por tanto,

$$ \boxed{g_2=2+6=8=2n^2} $$

Los ocho estados poseen la misma energía coulombiana.

---

# 1(c). Representación en coordenadas esféricas

La función de onda desacoplada es

$$ \Psi_{n\ell m_\ell m_s} = R_{n\ell}(r)Y_\ell^{m_\ell}(\theta,\phi)\chi_{m_s}. $$

Sustituyendo los armónicos esféricos suministrados,

$$ \boxed{ \Psi_{200m_s} = \frac{R_{20}(r)}{\sqrt{4\pi}}\chi_{m_s} } $$$$ \boxed{ \Psi_{210m_s} = R_{21}(r)\sqrt{\frac3{4\pi}} \cos\theta\,\chi_{m_s} } $$$$ \boxed{ \Psi_{211m_s} = -R_{21}(r)\sqrt{\frac3{8\pi}} \sin\theta e^{i\phi}\chi_{m_s} } $$$$ \boxed{ \Psi_{21,-1,m_s} = R_{21}(r)\sqrt{\frac3{8\pi}} \sin\theta e^{-i\phi}\chi_{m_s} } $$

**Interpretación física**

- Para $\ell=0$, la función es esféricamente simétrica.
- Para $\ell=1,m_\ell=0$, la densidad es proporcional a $\cos^2\theta$, con un plano nodal en $xy$.
- Para $\ell=1,m_\ell=\pm1$, la densidad es proporcional a $\sin^2\theta$. Ambos estados tienen igual densidad angular, pero fases y proyecciones orbitales opuestas.

---

# 1(d). Acoplamiento espín–órbita

La interacción entre el momento angular orbital y el espín electrónico se representa mediante

$$ \hat H_{SO}=\xi(r)\hat{\mathbf L}\cdot\hat{\mathbf S}. $$

Para el potencial de Coulomb,

$$ \xi(r)=\frac1{2m_e^2c^2r}\frac{dV}{dr}. $$

Como

$$ \frac{dV}{dr}=\frac{Ze^2}{4\pi\varepsilon_0r^2}, $$

resulta

$$ \boxed{ \xi(r)=\frac{Ze^2}{8\pi\varepsilon_0m_e^2c^2r^3} } $$

## i. Identidad del producto escalar y cambio de base

Definimos

$$ \mathbf J=\mathbf L+\mathbf S. $$

Elevando al cuadrado,

$$ J^2=L^2+S^2+2\mathbf L\cdot\mathbf S. $$

Despejando,

$$ \boxed{ \mathbf L\cdot\mathbf S= \frac12(J^2-L^2-S^2) } $$

Por tanto,

$$ \hat H_{SO}= \frac{\xi(r)}2 (\hat J^2-\hat L^2-\hat S^2). $$

La base desacoplada deja de ser conveniente porque

$$ \mathbf L\cdot\mathbf S= L_zS_z+\frac12(L_+S_-+L_-S_+). $$

Los operadores escalera modifican $m_\ell$ y $m_s$, conservando su suma,

$$ m_j=m_\ell+m_s. $$

Por ello se utiliza la base acoplada

$$ \boxed{|n\ell sjm_j\rangle} $$

en la cual la parte angular de la perturbación es diagonal.

---

## ii. CCOC y conmutadores

El Hamiltoniano es

$$ \hat H=\hat H_0+\hat H_{SO}. $$

El nuevo CCOC es

$$ \boxed{ \{\hat H,\hat L^2,\hat S^2,\hat J^2,\hat J_z\} } $$

Sus ecuaciones de valores propios son

$$ \hat J^2|n\ell sjm_j\rangle = \hbar^2j(j+1)|n\ell sjm_j\rangle, $$$$ \hat J_z|n\ell sjm_j\rangle = \hbar m_j|n\ell sjm_j\rangle. $$

Utilizando las relaciones de conmutación,

$$ [\hat H_{SO},\hat L_z] = i\hbar\xi(r)(\hat L_x\hat S_y-\hat L_y\hat S_x), $$$$ [\hat H_{SO},\hat S_z] = -i\hbar\xi(r)(\hat L_x\hat S_y-\hat L_y\hat S_x). $$

Individualmente son distintos de cero en general.

Como $J_z=L_z+S_z$,

$$ [\hat H_{SO},\hat J_z] = [\hat H_{SO},\hat L_z]+[\hat H_{SO},\hat S_z]. $$

Así,

$$ \boxed{ [\hat H_{SO},\hat J_z]=0 } $$

La interacción permite intercambiar momento angular entre las contribuciones orbital y de espín, conservando su suma.

---

## iii. Valores de $j$ y correcciones energéticas

Aplicamos la regla triangular,

$$ j=|\ell-s|,\ldots,\ell+s. $$

Para $\ell=1$ y $s=1/2$,

$$ j_{\min}=\left|1-\frac12\right|=\frac12, $$$$ j_{\max}=1+\frac12=\frac32. $$

Por tanto,

$$ \boxed{j=\frac12,\frac32} $$

La corrección energética es

$$ \Delta E_{n\ell j}= \frac{\xi_{n\ell}}2 [j(j+1)-\ell(\ell+1)-s(s+1)], $$

donde $\xi_{n\ell}=\hbar^2\langle\xi(r)\rangle_{n\ell}$ tiene unidades de energía.

### Estado $2p_{1/2}$

$$ \Delta E_{2p_{1/2}} = \frac{\xi_{21}}2 \left[\frac34-2-\frac34\right]. $$$$ \boxed{\Delta E_{2p_{1/2}}=-\xi_{21}} $$

### Estado $2p_{3/2}$

$$ \Delta E_{2p_{3/2}} = \frac{\xi_{21}}2 \left[\frac{15}4-2-\frac34\right]. $$$$ \boxed{\Delta E_{2p_{3/2}}=\frac{\xi_{21}}2} $$

### Separación energética

$$ \Delta E= E_{2p_{3/2}}-E_{2p_{1/2}} $$$$ =\frac{\xi_{21}}2-(-\xi_{21}). $$$$ \boxed{\Delta E=\frac32\xi_{21}} $$

---

## iv. Reorganización de los estados degenerados

La degeneración asociada a cada valor de $j$ es

$$ g_j=2j+1. $$

|Estado|$m_j$|Degeneración|Corrección|
|---|---|--:|--:|
|$2p_{1/2}$|$\pm1/2$|2|$-\xi_{21}$|
|$2p_{3/2}$|$\pm1/2,\pm3/2$|4|$\xi_{21}/2$|

Por tanto,

$$ \boxed{6=2+4} $$

El acoplamiento levanta la degeneración entre estados de diferente $j$.

Los estados con diferente $m_j$ permanecen degenerados porque la energía es independiente de esta proyección y se conserva la simetría rotacional.

---

## v. Coeficientes de Clebsch–Gordan

Utilizaremos la notación abreviada

$$ |m_\ell,\uparrow\rangle= |1,m_\ell\rangle\left|\frac12,\frac12\right\rangle. $$

Para $m_j=1/2$, las combinaciones posibles son

$$ |0,\uparrow\rangle,\qquad |1,\downarrow\rangle. $$

### Paso 1. Estado de máxima proyección

$$ \left|\frac32,\frac32\right\rangle = |1,\uparrow\rangle. $$

### Paso 2. Aplicar el operador de descenso

Como

$$ J_-=L_-+S_-, $$

obtenemos

$$ J_-\left|\frac32,\frac32\right\rangle = \hbar\sqrt3\left|\frac32,\frac12\right\rangle. $$

Por otro lado,

$$ (L_-+S_-)|1,\uparrow\rangle = \hbar\sqrt2|0,\uparrow\rangle +\hbar|1,\downarrow\rangle. $$

Igualando y normalizando,

$$ \boxed{ \left|\frac32,\frac12\right\rangle = \sqrt{\frac23}|0,\uparrow\rangle +\sqrt{\frac13}|1,\downarrow\rangle } $$

### Paso 3. Obtener el estado ortogonal

Proponemos

$$ \left|\frac12,\frac12\right\rangle = a|0,\uparrow\rangle+b|1,\downarrow\rangle. $$

Por ortogonalidad y normalización,

$$ \sqrt{\frac23}a+\sqrt{\frac13}b=0, $$$$ |a|^2+|b|^2=1. $$

Resolviendo,

$$ a=-\sqrt{\frac13}, \qquad b=\sqrt{\frac23}. $$

Así,

$$ \boxed{ \left|\frac12,\frac12\right\rangle = -\sqrt{\frac13}|0,\uparrow\rangle +\sqrt{\frac23}|1,\downarrow\rangle } $$

### Paso 4. Representación en coordenadas

$$ \boxed{ \Psi_{\frac32,\frac12} = R_{21} \left[ \sqrt{\frac23}Y_1^0\chi_{1/2} +\sqrt{\frac13}Y_1^1\chi_{-1/2} \right] } $$$$ \boxed{ \Psi_{\frac12,\frac12} = R_{21} \left[ -\sqrt{\frac13}Y_1^0\chi_{1/2} +\sqrt{\frac23}Y_1^1\chi_{-1/2} \right] } $$

Los cuadrados de los coeficientes representan las probabilidades de obtener cada configuración desacoplada.

---

## vi. Diagrama energético

### Únicamente acoplamiento espín–órbita

Para $2s$, como $\ell=0$,

$$ \Delta E_{2s_{1/2}}^{SO}=0. $$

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

### Estructura fina completa

Incluye tres correcciones,

$$ \hat H_{\mathrm{fs}} = \hat H_0+\hat H_{\mathrm{rel}}+\hat H_{SO}+\hat H_D. $$

|Corrección|Expresión|
|---|---|
|Cinética relativista|$\displaystyle-\frac{\hat p^4}{8m_e^3c^2}$|
|Espín–órbita|$\xi(r)\mathbf L\cdot\mathbf S$|
|Darwin|$\displaystyle\frac{\hbar^2}{8m_e^2c^2}\nabla^2V$|

En la estructura fina completa idealizada, la energía depende de $n$ y $j$.

```mermaid
flowchart BT

    REF["Referencia coulombiana<br/>E₂"]

    subgraph N2["n = 2 · g = 8"]
        direction BT
        S12P12["2s₁/₂ (g = 2) + 2p₁/₂ (g = 2)<br/>g total = 4<br/>E = E₂"]
        P32["2p₃/₂<br/>g = 4<br/>E = E₂ + ξ₂₁/2"]
    end

    P32 -.-|"ΔEfs"| S12P12
    REF --- S12P12

    classDef coulomb fill:#e8f4ff,stroke:#1f6feb,color:#000;
    classDef level fill:#e8ffe8,stroke:#2e7d32,color:#000;
    class REF coulomb;
    class P32,S12P12 level;
```

Los estados $2s_{1/2}$ y $2p_{1/2}$ permanecen degenerados porque poseen iguales $n$ y $j$, despreciando el desplazamiento de Lamb y otras correcciones adicionales.

---

# III. Ejercicio 2. Estructura hiperfina del hidrógeno

La estructura hiperfina surge de la interacción entre el momento angular electrónico y el espín nuclear.

El procedimiento es análogo al ejercicio anterior, sustituyendo

$$ \mathbf L+\mathbf S=\mathbf J $$

por

$$ \boxed{\mathbf J+\mathbf I=\mathbf F} $$

---

# 2(a). Estado orbital y energía cinética angular

## i. Función de onda del estado fundamental

Para $n=1$,

$$ \ell=0,\qquad m_\ell=0. $$

La función espacial es

$$ \boxed{ \psi_{100}(r,\theta,\phi) = R_{10}(r)Y_0^0(\theta,\phi) = \frac{R_{10}(r)}{\sqrt{4\pi}} } $$

Explícitamente,

$$ \psi_{100}(r)= \frac1{\sqrt{\pi a_\mu^3}}e^{-r/a_\mu}. $$

La contribución angular es

$$ \hat T_{\mathrm{ang}}\psi_{100} = \frac{R_{10}}{2\mu r^2}\hat L^2Y_0^0. $$

Como

$$ \hat L^2Y_0^0=\hbar^2(0)(1)Y_0^0=0, $$

obtenemos

$$ \boxed{\hat T_{\mathrm{ang}}\psi_{100}=0} $$

La energía cinética total es diferente de cero porque la función radial depende de $r$, por lo que

$$ \hat T_r\psi_{100}\neq0. $$

De hecho, mediante el teorema del virial para el potencial coulombiano,

$$ \boxed{\langle T\rangle=-E_1\approx13.6\ \mathrm{eV}} $$

## ii. Valores propios y simetría esférica

Como $\ell=m_\ell=0$,

$$ \boxed{\hat L^2|100\rangle=0} $$$$ \boxed{\hat L_z|100\rangle=0} $$

La función de onda es independiente de $\theta$ y $\phi$, por lo que su densidad de probabilidad permanece invariable ante cualquier rotación.

---

# 2(b). Estados electrónicos e hiperfinos

## i. Estados antes de la interacción hiperfina

Para el estado fundamental,

$$ j=\frac12,\qquad I=\frac12. $$

El CCOC es

$$ \boxed{ \{\hat H_{\mathrm{fs}},\hat L^2,\hat S^2, \hat J^2,\hat J_z,\hat I^2,\hat I_z\} } $$

La base es

$$ |n\ell sjm_j\rangle|Im_I\rangle. $$

Los cuatro estados posibles son

| Estado | $m_j$ | $m_I$ | $m_F$ |
|---|---:|---:|---:|
| $\uparrow\uparrow$ | $+1/2$ | $+1/2$ | $+1$ |
| $\uparrow\downarrow$ | $+1/2$ | $-1/2$ | $0$ |
| $\downarrow\uparrow$ | $-1/2$ | $+1/2$ | $0$ |
| $\downarrow\downarrow$ | $-1/2$ | $-1/2$ | $-1$ |

Su degeneración es

$$ \boxed{g=(2j+1)(2I+1)=4} $$

Son degenerados porque, sin interacción hiperfina ni campos externos, la energía es independiente de $m_j$ y $m_I$.

---

## ii. Momento angular total del átomo

Definimos

$$ \hat{\mathbf F}=\hat{\mathbf J}+\hat{\mathbf I}. $$

La regla de adición establece

$$ F=|j-I|,\ldots,j+I. $$

El estado de máxima proyección genera el multiplete $F=j+I$. Los multipletes ortogonales restantes se construyen sucesivamente hasta $F=|j-I|$, completando la dimensión original,

$$ \sum_F(2F+1)=(2j+1)(2I+1). $$

Para $j=I=1/2$,

$$ F_{\min}=\left|\frac12-\frac12\right|=0, $$$$ F_{\max}=\frac12+\frac12=1. $$

Por tanto,

$$ \boxed{F=0,1} $$

Las ecuaciones de valores propios son

$$ \boxed{ \hat F^2|Fm_F\rangle= \hbar^2F(F+1)|Fm_F\rangle } $$$$ \boxed{ \hat F_z|Fm_F\rangle= \hbar m_F|Fm_F\rangle } $$

---

## iii. Nuevo CCOC

Al incorporar la interacción hiperfina, utilizamos

$$ \boxed{ \{\hat H,\hat L^2,\hat S^2, \hat J^2,\hat I^2,\hat F^2,\hat F_z\} } $$

Como

$$ \mathbf I\cdot\mathbf J= I_zJ_z+\frac12(I_+J_-+I_-J_+), $$

la interacción modifica las proyecciones individuales, conservando

$$ m_F=m_j+m_I. $$

Los conmutadores satisfacen

$$ [\hat H_{\mathrm{hfs}},\hat J_z] = -[\hat H_{\mathrm{hfs}},\hat I_z]\neq0 $$

en general.

Por tanto,

$$ \boxed{ [\hat H_{\mathrm{hfs}},\hat F_z]=0 } $$

La proyección total $m_F$ constituye una etiqueta adecuada para los estados hiperfinos.

---

# 2(c). Separación hiperfina y degeneración

## i. Correcciones energéticas

Partimos de

$$ \mathbf F=\mathbf J+\mathbf I. $$

Elevando al cuadrado,

$$ F^2=J^2+I^2+2\mathbf I\cdot\mathbf J. $$

Despejando,

$$ \boxed{ \mathbf I\cdot\mathbf J= \frac12(F^2-I^2-J^2) } $$

Utilizando $A$ con unidades de energía, como en los resultados solicitados por el enunciado,

$$ \hat H_{\mathrm{hfs}} = \frac A{\hbar^2}\hat{\mathbf I}\cdot\hat{\mathbf J}. $$

Así,

$$ \boxed{ \Delta E_F= \frac A2[F(F+1)-I(I+1)-j(j+1)] } $$

El factor $\hbar^2$ queda absorbido en la constante energética $A$.

Como $I=j=1/2$,

$$ I(I+1)=j(j+1)=\frac34. $$

### Para $F=1$

$$ \Delta E_{F=1} = \frac A2\left[2-\frac34-\frac34\right]. $$$$ \boxed{\Delta E_{F=1}=\frac A4} $$

### Para $F=0$

$$ \Delta E_{F=0} = \frac A2\left[0-\frac34-\frac34\right]. $$$$ \boxed{\Delta E_{F=0}=-\frac{3A}{4}} $$

### Separación energética

$$ \Delta E_{\mathrm{hfs}} = \frac A4-\left(-\frac{3A}4\right). $$$$ \boxed{\Delta E_{\mathrm{hfs}}=A} $$

---

## ii. Degeneraciones

Para $F=1$,

$$ g_1=2(1)+1=3. $$

Para $F=0$,

$$ g_0=2(0)+1=1. $$

Por tanto,

$$ \boxed{4=3+1} $$

```mermaid
flowchart BT

    REF["1s<br/>g = 4<br/>E₀"]

    subgraph HFS["Estructura hiperfina"]
        direction BT
        F0["F = 0 (Singlete)<br/>g = 1<br/>E₀ − 3A/4"]
        F1["F = 1 (Triplete)<br/>g = 3<br/>E₀ + A/4"]
    end

    F1 -.-|"ΔE = A"| F0
    REF --- F0

    classDef coulomb fill:#e8f4ff,stroke:#1f6feb,color:#000;
    classDef level fill:#e8ffe8,stroke:#2e7d32,color:#000;
    class REF coulomb;
    class F0,F1 level;
```


Los tres estados del triplete permanecen degenerados porque la energía depende de $F$ y es independiente de $m_F$, debido a la simetría rotacional.

---

# 2(d). Kets acoplados y funciones de onda

## i. Construcción de los estados

### Paso 1. Estado de máxima proyección

Para $m_F=1$, la única combinación posible es

$$ \boxed{|1,1\rangle=|\uparrow\uparrow\rangle} $$

### Paso 2. Aplicar el operador de descenso

$$ F_-=J_-+I_-. $$

Entonces,

$$ F_-|1,1\rangle=\hbar\sqrt2|1,0\rangle. $$

Por otro lado,

$$ F_-|\uparrow\uparrow\rangle = \hbar\left( |\downarrow\uparrow\rangle+ |\uparrow\downarrow\rangle \right). $$

Igualando,

$$ \boxed{ |1,0\rangle= \frac{|\uparrow\downarrow\rangle+ |\downarrow\uparrow\rangle}{\sqrt2} } $$

Aplicando nuevamente $F_-$,

$$ \boxed{|1,-1\rangle=|\downarrow\downarrow\rangle} $$

### Paso 3. Construir el singlete

El estado restante tiene $m_F=0$ y debe ser ortogonal a $|1,0\rangle$.

Proponemos

$$ |0,0\rangle= a|\uparrow\downarrow\rangle+ b|\downarrow\uparrow\rangle. $$

La ortogonalidad exige

$$ a+b=0. $$

La normalización exige

$$ |a|^2+|b|^2=1. $$

Por tanto,

$$ \boxed{ |0,0\rangle= \frac{|\uparrow\downarrow\rangle- |\downarrow\uparrow\rangle}{\sqrt2} } $$

### Paso 4. Verificación de los valores propios

En la base ordenada

$$ \{ |\uparrow\uparrow\rangle, |\uparrow\downarrow\rangle, |\downarrow\uparrow\rangle, |\downarrow\downarrow\rangle \}, $$

los operadores son

$$ F_z=\hbar \begin{pmatrix} 1&0&0&0\\ 0&0&0&0\\ 0&0&0&0\\ 0&0&0&-1 \end{pmatrix}, $$$$ F^2=\hbar^2 \begin{pmatrix} 2&0&0&0\\ 0&1&1&0\\ 0&1&1&0\\ 0&0&0&2 \end{pmatrix}. $$

Al aplicar estas matrices sobre los cuatro estados obtenemos

|Estado|Autovalor de $F^2$|Autovalor de $F_z$|
|---|--:|--:|
|(|1,1\rangle)|$2\hbar^2$|
|(|1,0\rangle)|$2\hbar^2$|
|(|1,-1\rangle)|$2\hbar^2$|
|(|0,0\rangle)|0|

Queda verificado que son estados propios simultáneos de $F^2$ y $F_z$.

---

## ii. Función de onda completa

Para el estado fundamental,

$$ \boxed{ \Psi_{Fm_F}(r,\theta,\phi) = R_{10}(r)Y_0^0(\theta,\phi)|Fm_F\rangle } $$

Todos los estados poseen la misma dependencia espacial porque tienen iguales $n=1,\ell=0,m_\ell=0$. En el modelo considerado, la interacción hiperfina modifica únicamente la estructura interna de espín.

Para un estado general se realizan dos acoplamientos consecutivos,

$$ \mathbf L+\mathbf S=\mathbf J, \qquad \mathbf J+\mathbf I=\mathbf F. $$

La función resultante es

$$ \boxed{ \begin{aligned} \Psi_{n\ell sjIFm_F} ={}&R_{n\ell}(r) \sum_{\substack{m_\ell,m_s\\m_j,m_I}} \langle\ell m_\ell,sm_s|jm_j\rangle\\ &\times\langle jm_j,Im_I|Fm_F\rangle\\ &\times Y_\ell^{m_\ell}\chi_{m_s}\eta_{m_I}. \end{aligned} } $$

Cada factor representa lo siguiente.

|Factor|Significado|
|---|---|
|$R_{n\ell}$|Dependencia radial|
|$Y_\ell^{m_\ell}$|Dependencia angular|
|$\chi_{m_s}$|Espín electrónico|
|$\eta_{m_I}$|Espín nuclear|
|Primer Clebsch–Gordan|Acoplamiento orbital-electrónico|
|Segundo Clebsch–Gordan|Acoplamiento electrónico-nuclear|

---

# 2(e). Jerarquía energética

## i. Diagrama y observables compatibles

La jerarquía general es

$$ \boxed{n\rightarrow\ell\rightarrow j\rightarrow F\rightarrow m_F} $$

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

| Escala       | Etiquetas de la base        | Degeneración levantada | Degeneración restante      |
| ------------ | --------------------------- | ---------------------- | -------------------------- |
| Coulombiana  | $n,\ell,m_\ell,s,m_s,I,m_I$ | Diferentes $n$         | $\ell,m_\ell,m_s,m_I$      |
| Fina         | $n,\ell,s,j,m_j,I,m_I$      | Diferentes $j$         | $m_j,m_I$ y ciertos $\ell$ |
| Hiperfina    | $n,\ell,s,j,I,F,m_F$        | Diferentes $F$         | $m_F$                      |
| Zeeman débil | $n,\ell,s,j,I,F,m_F$        | Diferentes $m_F$       | Depende del nivel          |

Los CCOC correspondientes son

**Coulombiano**

$$ \{H_0,L^2,L_z,S^2,S_z,I^2,I_z\}. $$

**Estructura fina**

$$ \{H_{\mathrm{fs}},L^2,S^2,J^2,J_z,I^2,I_z\}. $$

**Estructura hiperfina**

$$ \{H,L^2,S^2,J^2,I^2,F^2,F_z\}. $$

**Efecto Zeeman débil**

Un campo magnético externo introduce una dirección privilegiada y produce aproximadamente la corrección

$$ \Delta E_Z=g_F\mu_BBm_F. $$

Se utiliza la base hiperfina y su CCOC efectivo en la aproximación lineal. Para campos suficientemente intensos, $F$ deja de ser una buena etiqueta y resulta conveniente recuperar las proyecciones $m_j,m_I$.

---

## ii. Línea de 21 cm del hidrógeno

La transición entre $F=1$ y $F=0$ produce un fotón de energía

$$ \Delta E=h\nu=\frac{hc}{\lambda}. $$

### Paso 1. Convertir las unidades

$$ \lambda=21.1\ \mathrm{cm}=0.211\ \mathrm m. $$

### Paso 2. Calcular la frecuencia

$$ \nu=\frac c\lambda. $$$$ \nu=\frac{2.998\times10^8}{0.211}. $$$$ \boxed{\nu\approx1.42\times10^9\ \mathrm{Hz}} $$$$ \boxed{\nu\approx1.42\ \mathrm{GHz}} $$

### Paso 3. Calcular la energía

$$ \Delta E=h\nu. $$$$ \Delta E= (6.626\times10^{-34})(1.421\times10^9). $$$$ \boxed{\Delta E\approx9.41\times10^{-25}\ \mathrm J} $$

Convirtiendo a electronvoltios,

$$ \boxed{\Delta E\approx5.88\times10^{-6}\ \mathrm{eV}} $$

### Paso 4. Comparar las escalas energéticas

|Transición|Energía aproximada|Frecuencia|
|---|--:|--:|
|Electrónica $2\rightarrow1$|$10.2\ \mathrm{eV}$|$2.47\times10^{15}\ \mathrm{Hz}$|
|Estructura fina $2p$|$4.5\times10^{-5}\ \mathrm{eV}$|$1.09\times10^{10}\ \mathrm{Hz}$|
|Estructura hiperfina $1s$|$5.88\times10^{-6}\ \mathrm{eV}$|$1.42\times10^9\ \mathrm{Hz}$|

La escala fina de referencia puede consultarse en este [diagrama de niveles del hidrógeno del CERN](https://indico.cern.ch/event/730318/contributions/3012593/attachments/1676487/2691742/Venumadhav.pdf#page=3).

En consecuencia,

$$ \boxed{ \Delta E_{\mathrm{electrónica}} \gg \Delta E_{\mathrm{fina}} > \Delta E_{\mathrm{hiperfina}} } $$

La pequeña separación hiperfina explica que la radiación emitida pertenezca a la región de las ondas de radio.

---



# IV. Resumen general del parcial

Ambos ejercicios siguen exactamente el mismo procedimiento matemático.

|Propiedad|Ejercicio 1|Ejercicio 2|
|---|---|---|
|Acoplamiento|$\mathbf L+\mathbf S$|$\mathbf J+\mathbf I$|
|Momento resultante|$\mathbf J$|$\mathbf F$|
|Interacción|$\mathbf L\cdot\mathbf S$|$\mathbf I\cdot\mathbf J$|
|Proyección conservada|$m_j$|$m_F$|
|Valores permitidos|$j=1/2,3/2$|$F=0,1$|
|Reorganización|$6=2+4$|$4=1+3$|
|Corrección inferior|$-\xi_{21}$|$-3A/4$|
|Corrección superior|$\xi_{21}/2$|$A/4$|
|Separación energética|$3\xi_{21}/2$|$A$|

**Las cinco expresiones fundamentales que conviene dominar son**

$$ \boxed{\mathbf C=\mathbf A+\mathbf B} $$$$ \boxed{c=|a-b|,\ldots,a+b} $$$$ \boxed{m_c=m_a+m_b} $$$$ \boxed{ \mathbf A\cdot\mathbf B= \frac12(C^2-A^2-B^2) } $$$$ \boxed{g_c=2c+1} $$

Con estas expresiones, las relaciones de conmutación y los operadores escalera, puedes reconstruir la mayor parte del parcial y justificar físicamente cada cambio de base.