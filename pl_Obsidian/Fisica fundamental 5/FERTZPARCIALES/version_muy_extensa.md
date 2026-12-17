

---

# PARTE III. RESOLUCIÓN DEL EJERCICIO 1

# 1. Estructura fina del nivel $n=2$

## Objetivo físico del ejercicio

El ejercicio busca comprender cómo los ocho estados electrónicos inicialmente degenerados del nivel $n=2$ se reorganizan cuando se introduce una interacción entre el momento angular orbital y el espín electrónico.

Partimos del Hamiltoniano suministrado,

$$ \hat H_0= -\frac{\hbar^2}{2\mu} \left[ \frac1{r^2} \frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right) - \frac{\hat L^2}{\hbar^2r^2} \right] - \frac{Ze^2}{4\pi\varepsilon_0r}. $$

---

# 1(a). Momento angular y energía cinética

## 1(a)(i). Separar el Hamiltoniano en sus contribuciones

### Paso 1. Distribuir el factor exterior

Multiplicamos cada término dentro del corchete por

$$ -\frac{\hbar^2}{2\mu}. $$

Obtenemos

$$ \begin{aligned} \hat H_0={}& -\frac{\hbar^2}{2\mu r^2} \frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right)\\ &+ \frac{\hbar^2}{2\mu} \frac{\hat L^2}{\hbar^2r^2} -\frac{Ze^2}{4\pi\varepsilon_0r}. \end{aligned} $$

### Paso 2. Simplificar

Cancelamos $\hbar^2$ en el segundo término.

$$ \boxed{ \hat H_0= -\frac{\hbar^2}{2\mu r^2} \frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right) + \frac{\hat L^2}{2\mu r^2} - \frac{Ze^2}{4\pi\varepsilon_0r} } $$

### Paso 3. Identificar cada contribución

**Energía cinética radial**

$$ \boxed{ \hat T_r= -\frac{\hbar^2}{2\mu r^2} \frac{\partial}{\partial r} \left(r^2\frac{\partial}{\partial r}\right) } $$

**Energía cinética angular**

$$ \boxed{ \hat T_{\mathrm{ang}} = \frac{\hat L^2}{2\mu r^2} } $$

**Energía potencial**

$$ \boxed{ V(r)=-\frac{Ze^2}{4\pi\varepsilon_0r} } $$

Por tanto,

$$ \boxed{ \hat H_0= \hat T_r+\frac{\hat L^2}{2\mu r^2}+V(r) } $$

### ¿Por qué interviene $\hat L^2$ en la energía cinética?

Porque el movimiento relativo puede presentar una contribución radial y otra angular. El operador $\hat L^2$ describe la dependencia angular de la función de onda y aparece naturalmente al expresar el laplaciano en coordenadas esféricas.

La combinación

$$ \frac{\hat L^2}{2\mu r^2} $$

posee dimensiones de energía.

### Paso 4. Evaluar el término angular para un estado con $\ell$ definido

Sabemos que

$$ \hat L^2|\ell m_\ell\rangle = \hbar^2\ell(\ell+1)|\ell m_\ell\rangle. $$

Entonces,

$$ \frac{\hat L^2}{2\mu r^2}|\ell m_\ell\rangle = \frac{\hbar^2\ell(\ell+1)}{2\mu r^2} |\ell m_\ell\rangle. $$

Así obtenemos el término centrífugo efectivo

$$ \boxed{ T_{\mathrm{ang}}(r) = \frac{\hbar^2\ell(\ell+1)}{2\mu r^2} } $$

### Caso $\ell=0$

$$ T_{\mathrm{ang}}(r) = \frac{\hbar^2(0)(1)}{2\mu r^2}=0. $$$$ \boxed{T_{\mathrm{ang}}=0} $$

### Caso $\ell=1$

$$ T_{\mathrm{ang}}(r) = \frac{\hbar^2(1)(2)}{2\mu r^2}. $$

Por tanto,

$$ \boxed{ T_{\mathrm{ang}}(r)=\frac{\hbar^2}{\mu r^2} } $$

### Comparación

|Propiedad|$\ell=0$|$\ell=1$|
|---|--:|--:|
|Orbital|$s$|$p$|
|$L^2$|$0$|$2\hbar^2$|
|Magnitud de $L$|$0$|$\sqrt2\hbar$|
|Término angular|$0$|$\hbar^2/(\mu r^2)$|

**Precisión importante.** El término obtenido todavía depende de $r$. Para calcular su valor esperado energético tendríamos que evaluar

$$ \langle T_{\mathrm{ang}}\rangle = \frac{\hbar^2\ell(\ell+1)}{2\mu} \left\langle\frac1{r^2}\right\rangle. $$

Además, que el estado $2p$ tenga una contribución angular positiva y el $2s$ tenga una contribución angular nula es compatible con que ambos tengan la misma energía total. Sus contribuciones radiales se distribuyen de forma diferente.

---

## 1(a)(ii). Verificación de los conmutadores

Debemos demostrar

$$ [\hat H_0,\hat L^2]=0, $$$$ [\hat H_0,\hat L_z]=0, $$$$ [\hat L^2,\hat L_z]=0. $$

### Primera demostración. $[\hat L^2,\hat L_z]=0$

Partimos de

$$ \hat L^2=\hat L_x^2+\hat L_y^2+\hat L_z^2. $$

Entonces,

$$ [\hat L^2,\hat L_z] = [\hat L_x^2,\hat L_z] + [\hat L_y^2,\hat L_z] + [\hat L_z^2,\hat L_z]. $$

El último término es cero.

Utilizamos

$$ [A^2,B]=A[A,B]+[A,B]A. $$

Para el primer término,

$$ [\hat L_x,\hat L_z]=-i\hbar\hat L_y. $$

Así,

$$ [\hat L_x^2,\hat L_z] = -i\hbar(\hat L_x\hat L_y+\hat L_y\hat L_x). $$

Para el segundo,

$$ [\hat L_y,\hat L_z]=i\hbar\hat L_x. $$

Por tanto,

$$ [\hat L_y^2,\hat L_z] = i\hbar(\hat L_y\hat L_x+\hat L_x\hat L_y). $$

Sumando,

$$ \begin{aligned} [\hat L^2,\hat L_z] ={}&-i\hbar(\hat L_x\hat L_y+\hat L_y\hat L_x)\\ &+i\hbar(\hat L_y\hat L_x+\hat L_x\hat L_y). \end{aligned} $$

Los términos se cancelan.

$$ \boxed{[\hat L^2,\hat L_z]=0} $$

### Segunda demostración. $[\hat H_0,\hat L^2]=0$

Utilizamos

$$ \hat H_0=\hat T_r+\frac{\hat L^2}{2\mu r^2}+V(r). $$

Entonces,

$$ [\hat H_0,\hat L^2] = [\hat T_r,\hat L^2] + \left[\frac{\hat L^2}{2\mu r^2},\hat L^2\right] + [V(r),\hat L^2]. $$

Como $\hat T_r$ opera únicamente sobre $r$ y $\hat L^2$ sobre los ángulos,

$$ [\hat T_r,\hat L^2]=0. $$

Además,

$$ [V(r),\hat L^2]=0 $$

y

$$ \left[\frac1{r^2},\hat L^2\right]=0. $$

Por tanto,

$$ \left[\frac{\hat L^2}{2\mu r^2},\hat L^2\right] = \frac1{2\mu r^2}[\hat L^2,\hat L^2]=0. $$

Finalmente,

$$ \boxed{[\hat H_0,\hat L^2]=0} $$

### Tercera demostración. $[\hat H_0,\hat L_z]=0$

Análogamente,

$$ [\hat H_0,\hat L_z] = [\hat T_r,\hat L_z] + \frac1{2\mu r^2}[\hat L^2,\hat L_z] + [V(r),\hat L_z]. $$

Los tres términos son cero.

$$ \boxed{[\hat H_0,\hat L_z]=0} $$

### Interpretación física

El potencial central posee simetría rotacional. Ninguna dirección espacial es privilegiada y el momento angular orbital se conserva.

### Inclusión del espín

El Hamiltoniano no perturbado es independiente del espín. Por ello,

$$ [\hat H_0,\hat S^2]=0, \qquad [\hat H_0,\hat S_z]=0. $$

Además, los operadores orbitales y los de espín actúan sobre espacios diferentes.

$$ [\hat L_i,\hat S_j]=0. $$

El CCOC solicitado es

$$ \boxed{ \{\hat H_0,\hat L^2,\hat L_z,\hat S^2,\hat S_z\} } $$

Definimos

$$ |\alpha\rangle=|n\ell m_\ell;s m_s\rangle. $$

Sus ecuaciones de valores propios son

$$ \boxed{ \begin{aligned} \hat H_0|\alpha\rangle&=E_n|\alpha\rangle,\\ \hat L^2|\alpha\rangle&=\hbar^2\ell(\ell+1)|\alpha\rangle,\\ \hat L_z|\alpha\rangle&=\hbar m_\ell|\alpha\rangle,\\ \hat S^2|\alpha\rangle&=\hbar^2s(s+1)|\alpha\rangle,\\ \hat S_z|\alpha\rangle&=\hbar m_s|\alpha\rangle. \end{aligned} } $$

Cada observable proporciona la siguiente información.

|Observable|Información física|
|---|---|
|$\hat H_0$|Energía del estado|
|$\hat L^2$|Magnitud del momento angular orbital|
|$\hat L_z$|Proyección orbital sobre $z$|
|$\hat S^2$|Magnitud del espín|
|$\hat S_z$|Proyección del espín sobre $z$|

---

# 1(b). Jerarquía de los números cuánticos y degeneración

## 1(b)(i). Jerarquía $n\rightarrow\ell\rightarrow m_\ell\rightarrow m_s$

La energía del Hamiltoniano de Coulomb es

$$ E_n= -\frac{\mu Z^2e^4} {2(4\pi\varepsilon_0)^2\hbar^2n^2}. $$

### Primer nivel. Número cuántico principal $n$

Determina la energía coulombiana y restringe los valores posibles de $\ell$.

$$ n=1,2,3,\ldots $$$$ \ell=0,1,\ldots,n-1. $$

La dependencia exclusiva en $n$ es una propiedad especial del potencial coulombiano. La simetría rotacional por sí sola garantiza la degeneración en $m_\ell$, pero la degeneración adicional entre distintos $\ell$ está relacionada con una simetría adicional del problema de Coulomb.

### Segundo nivel. Número cuántico orbital $\ell$

Determina

$$ L^2=\hbar^2\ell(\ell+1) $$

y el término angular

$$ T_{\mathrm{ang}}(r) = \frac{\hbar^2\ell(\ell+1)}{2\mu r^2}. $$

### Tercer nivel. Número cuántico magnético $m_\ell$

Determina

$$ L_z=\hbar m_\ell. $$

Sus valores están restringidos por $\ell$.

$$ m_\ell=-\ell,\ldots,\ell. $$

### Cuarto nivel. Proyección del espín $m_s$

Para el electrón,

$$ S_z=\hbar m_s, \qquad m_s=\pm\frac12. $$

El espín electrónico es independiente del valor de $m_\ell$. La flecha final de esta jerarquía representa un paso de enumeración de estados.

---

## 1(b)(ii). Enumeración de los ocho estados con $n=2$

### Paso 1. Determinar los valores de $\ell$

$$ \ell=0,\ldots,n-1. $$

Para $n=2$,

$$ \boxed{\ell=0,1} $$

### Paso 2. Determinar las proyecciones orbitales

Para $\ell=0$,

$$ m_\ell=0. $$

Para $\ell=1$,

$$ m_\ell=-1,0,1. $$

### Paso 3. Incorporar el espín

Cada estado orbital admite

$$ m_s=\pm\frac12. $$

### Paso 4. Enumerar los estados

|Estado|$n$|$\ell$|$m_\ell$|$m_s$|Subespacio|
|--:|--:|--:|--:|--:|---|
|1|2|0|0|$+1/2$|$2s$|
|2|2|0|0|$-1/2$|$2s$|
|3|2|1|$-1$|$+1/2$|$2p$|
|4|2|1|$-1$|$-1/2$|$2p$|
|5|2|1|0|$+1/2$|$2p$|
|6|2|1|0|$-1/2$|$2p$|
|7|2|1|1|$+1/2$|$2p$|
|8|2|1|1|$-1/2$|$2p$|

### Paso 5. Comprobar la degeneración

Para $2s$,

$$ g_{2s}=(2\ell+1)(2s+1) $$$$ g_{2s}=(1)(2)=2. $$

Para $2p$,

$$ g_{2p}=(3)(2)=6. $$

Entonces,

$$ \boxed{g_{n=2}=2+6=8} $$

Comprobamos mediante la fórmula general,

$$ g_n=2n^2 $$$$ g_2=2(2)^2=\boxed{8}. $$

---

# 1(c). Representación en coordenadas esféricas

## 1(c)(i). Funciones de onda desacopladas

La expresión general es

$$ \Psi_{n\ell m_\ell m_s} = R_{n\ell}(r) Y_\ell^{m_\ell}(\theta,\phi) \chi_{m_s}. $$

Sustituiremos los armónicos esféricos proporcionados en el enunciado.

### Estado $\Psi_{200m_s}$

Tenemos

$$ n=2,\quad\ell=0,\quad m_\ell=0. $$

Por tanto,

$$ \Psi_{200m_s}=R_{20}(r)Y_0^0\chi_{m_s}. $$

Sustituyendo,

$$ \boxed{ \Psi_{200m_s} = \frac{R_{20}(r)}{\sqrt{4\pi}}\chi_{m_s} } $$

Su dependencia angular es constante. El estado posee simetría esférica.

### Estado $\Psi_{210m_s}$

Tenemos

$$ n=2,\quad\ell=1,\quad m_\ell=0. $$

Entonces,

$$ \boxed{ \Psi_{210m_s} = R_{21}(r) \sqrt{\frac{3}{4\pi}}\cos\theta \chi_{m_s} } $$

La densidad angular de probabilidad es proporcional a

$$ \cos^2\theta. $$

Presenta máxima densidad angular sobre el eje $z$ y un plano nodal en el plano $xy$. Corresponde al orbital $2p_z$.

### Estado $\Psi_{211m_s}$

Ahora,

$$ n=2,\quad\ell=1,\quad m_\ell=1. $$

Así,

$$ \boxed{ \Psi_{211m_s} = -R_{21}(r) \sqrt{\frac{3}{8\pi}} \sin\theta e^{i\phi}\chi_{m_s} } $$

### Estado $\Psi_{21,-1,m_s}$

Para $m_\ell=-1$,

$$ \boxed{ \Psi_{21,-1,m_s} = R_{21}(r) \sqrt{\frac{3}{8\pi}} \sin\theta e^{-i\phi}\chi_{m_s} } $$

### Interpretación de los resultados

|Estado|Dependencia angular|Densidad angular|
|---|---|---|
|$2s$|Constante|$1/(4\pi)$|
|$2p,\ m_\ell=0$|$\cos\theta$|$\frac{3}{4\pi}\cos^2\theta$|
|$2p,\ m_\ell=1$|$\sin\theta e^{i\phi}$|$\frac{3}{8\pi}\sin^2\theta$|
|$2p,\ m_\ell=-1$|$\sin\theta e^{-i\phi}$|$\frac{3}{8\pi}\sin^2\theta$|

Los estados $m_\ell=\pm1$ presentan la misma densidad espacial porque

$$ |e^{\pm i\phi}|^2=1. $$

Sin embargo, tienen fases diferentes y proyecciones opuestas del momento angular.

Los orbitales reales $p_x$ y $p_y$ se construyen mediante combinaciones lineales de estos dos armónicos complejos.

---

# 1(d). Acoplamiento espín–órbita

Esta es la parte más importante del primer ejercicio.

## ¿Cuál es el origen físico de esta interacción?

El electrón posee un momento magnético asociado a su espín. En una descripción relativista, el movimiento relativo en el campo eléctrico nuclear da lugar a una interacción efectiva entre el espín electrónico y el momento angular orbital.

Esta interacción depende de la orientación relativa de ambos momentos angulares.

Se modela mediante

$$ \boxed{ \hat H_{SO} = \xi(r)\hat{\mathbf L}\cdot\hat{\mathbf S} } $$

donde

$$ \xi(r)= \frac{1}{2m_e^2c^2r}\frac{dV}{dr}. $$

Para el potencial de Coulomb,

$$ V(r)=-\frac{Ze^2}{4\pi\varepsilon_0r}. $$

Derivamos,

$$ \frac{dV}{dr} = \frac{Ze^2}{4\pi\varepsilon_0r^2}. $$

Sustituyendo,

$$ \boxed{ \xi(r)= \frac{Ze^2}{8\pi\varepsilon_0m_e^2c^2r^3} } $$

La dependencia $1/r^3$ muestra que la interacción es particularmente sensible a la región cercana al núcleo.

---

## 1(d)(i). Demostrar la identidad de $\mathbf L\cdot\mathbf S$

Definimos

$$ \hat{\mathbf J}=\hat{\mathbf L}+\hat{\mathbf S}. $$

Elevando al cuadrado,

$$ \hat J^2= (\hat{\mathbf L}+\hat{\mathbf S})^2. $$

Desarrollamos,

$$ \hat J^2 = \hat L^2+\hat S^2+ \hat{\mathbf L}\cdot\hat{\mathbf S} + \hat{\mathbf S}\cdot\hat{\mathbf L}. $$

Como

$$ [\hat L_i,\hat S_j]=0, $$

entonces,

$$ \hat{\mathbf L}\cdot\hat{\mathbf S} = \hat{\mathbf S}\cdot\hat{\mathbf L}. $$

Por tanto,

$$ \hat J^2= \hat L^2+\hat S^2+ 2\hat{\mathbf L}\cdot\hat{\mathbf S}. $$

Despejamos,

$$ \boxed{ \hat{\mathbf L}\cdot\hat{\mathbf S} = \frac12(\hat J^2-\hat L^2-\hat S^2) } $$

El Hamiltoniano de interacción queda

$$ \boxed{ \hat H_{SO} = \frac{\xi(r)}2 (\hat J^2-\hat L^2-\hat S^2) } $$

### ¿Por qué cambiar de base?

En la base desacoplada,

$$ |n\ell m_\ell;s m_s\rangle, $$

conocemos individualmente $m_\ell$ y $m_s$.

Sin embargo,

$$ \hat{\mathbf L}\cdot\hat{\mathbf S} = \hat L_z\hat S_z+ \frac12(\hat L_+\hat S_-+\hat L_-\hat S_+). $$

El término

$$ \hat L_+\hat S_- $$

incrementa $m_\ell$ y disminuye $m_s$.

El término

$$ \hat L_-\hat S_+ $$

disminuye $m_\ell$ e incrementa $m_s$.

En ambos casos se conserva

$$ m_j=m_\ell+m_s. $$

Por tanto, la interacción mezcla estados desacoplados con igual $m_j$.

En cambio, en la base acoplada,

$$ \boxed{|n\ell s j m_j\rangle} $$

la parte angular de $\hat H_{SO}$ es diagonal, porque conocemos simultáneamente $J^2,L^2,S^2$.

---

## 1(d)(ii). Nuevo CCOC y conmutadores

El Hamiltoniano ahora es

$$ \hat H=\hat H_0+\hat H_{SO}. $$

El conjunto compatible conveniente es

$$ \boxed{ \{\hat H,\hat L^2,\hat S^2,\hat J^2,\hat J_z\} } $$

Los estados acoplados satisfacen

$$ \boxed{ \hat J^2|n\ell s j m_j\rangle = \hbar^2j(j+1)|n\ell s j m_j\rangle } $$

y

$$ \boxed{ \hat J_z|n\ell s j m_j\rangle = \hbar m_j|n\ell s j m_j\rangle } $$

### Conmutador con $\hat L_z$

Escribimos

$$ \hat H_{SO} = \xi(r) (\hat L_x\hat S_x+\hat L_y\hat S_y+\hat L_z\hat S_z). $$

Por tanto,

$$ \begin{aligned} [\hat H_{SO},\hat L_z] ={}&\xi(r)\big( [\hat L_x,\hat L_z]\hat S_x\\ &+[\hat L_y,\hat L_z]\hat S_y \big). \end{aligned} $$

Usamos

$$ [\hat L_x,\hat L_z]=-i\hbar\hat L_y, $$$$ [\hat L_y,\hat L_z]=i\hbar\hat L_x. $$

Obtenemos

$$ \boxed{ [\hat H_{SO},\hat L_z] = i\hbar\xi(r) (\hat L_x\hat S_y-\hat L_y\hat S_x) \neq0 } $$

en general.

### Conmutador con $\hat S_z$

Análogamente,

$$ \begin{aligned} [\hat H_{SO},\hat S_z] ={}&\xi(r)\big( \hat L_x[\hat S_x,\hat S_z]\\ &+\hat L_y[\hat S_y,\hat S_z] \big). \end{aligned} $$

Sustituyendo,

$$ \boxed{ [\hat H_{SO},\hat S_z] = -i\hbar\xi(r) (\hat L_x\hat S_y-\hat L_y\hat S_x) \neq0 } $$

### Conmutador con $\hat J_z$

Como

$$ \hat J_z=\hat L_z+\hat S_z, $$

tenemos

$$ [\hat H_{SO},\hat J_z] = [\hat H_{SO},\hat L_z] + [\hat H_{SO},\hat S_z]. $$

Los dos términos anteriores tienen signos opuestos.

Así,

$$ \boxed{ [\hat H_{SO},\hat J_z]=0 } $$

### Conclusión física

|Observable|¿Conmuta con $\hat H_{SO}$?|¿Es una cantidad conservada?|
|---|---|---|
|$\hat L_z$|No, en general|No|
|$\hat S_z$|No, en general|No|
|$\hat J_z$|Sí|Sí|
|$\hat L^2$|Sí|Sí|
|$\hat S^2$|Sí|Sí|
|$\hat J^2$|Sí|Sí|

La interacción permite intercambiar momento angular entre las contribuciones orbital y de espín, conservando el momento angular electrónico total.

---

## 1(d)(iii). Valores de $j$ y correcciones energéticas

### Paso 1. Encontrar los valores posibles de $j$

Aplicamos la regla triangular,

$$ j=|\ell-s|,\ldots,\ell+s. $$

Para

$$ \ell=1,\qquad s=\frac12, $$

obtenemos

$$ j_{\min}=\left|1-\frac12\right|=\frac12, $$$$ j_{\max}=1+\frac12=\frac32. $$

Por tanto,

$$ \boxed{j=\frac12,\frac32} $$

### Paso 2. Obtener la fórmula de corrección energética

Partimos de

$$ \hat H_{SO} = \frac{\xi(r)}2 (\hat J^2-\hat L^2-\hat S^2). $$

Al evaluar su valor esperado en la base acoplada,

$$ \begin{aligned} \Delta E_{n\ell j} ={}&\frac{\hbar^2\langle\xi(r)\rangle_{n\ell}}2\\ &\times[j(j+1)-\ell(\ell+1)-s(s+1)]. \end{aligned} $$

Para utilizar exactamente la convención del parcial, definimos la constante energética

$$ \boxed{\xi_{n\ell}=\hbar^2\langle\xi(r)\rangle_{n\ell}} $$

con lo cual

$$ \boxed{ \Delta E_{n\ell j} = \frac{\xi_{n\ell}}2 [j(j+1)-\ell(\ell+1)-s(s+1)] } $$

Esta definición incorpora el factor $\hbar^2$ proveniente de los autovalores del momento angular.

### Paso 3. Calcular las cantidades comunes

Para $\ell=1$,

$$ \ell(\ell+1)=1(2)=2. $$

Para $s=1/2$,

$$ s(s+1)=\frac12\left(\frac32\right)=\frac34. $$

---

### Caso A. Estado $2p_{1/2}$

Tenemos

$$ j=\frac12. $$

Entonces,

$$ j(j+1)=\frac12\frac32=\frac34. $$

Sustituimos,

$$ \Delta E_{2p_{1/2}} = \frac{\xi_{21}}2 \left[ \frac34-2-\frac34 \right]. $$

Simplificamos,

$$ \Delta E_{2p_{1/2}} = \frac{\xi_{21}}2(-2). $$

Por tanto,

$$ \boxed{ \Delta E_{2p_{1/2}}=-\xi_{21} } $$

---

### Caso B. Estado $2p_{3/2}$

Ahora,

$$ j=\frac32. $$

Calculamos,

$$ j(j+1)=\frac32\frac52=\frac{15}{4}. $$

Sustituimos,

$$ \Delta E_{2p_{3/2}} = \frac{\xi_{21}}2 \left[ \frac{15}4-2-\frac34 \right]. $$

Convertimos todo al mismo denominador,

$$ \Delta E_{2p_{3/2}} = \frac{\xi_{21}}2 \left[ \frac{15-8-3}{4} \right]. $$

Entonces,

$$ \boxed{ \Delta E_{2p_{3/2}}=\frac{\xi_{21}}2 } $$

---

### Paso 4. Separación energética

$$ \Delta E= E_{2p_{3/2}}-E_{2p_{1/2}}. $$

Como ambas energías tienen la misma contribución inicial $E_2$,

$$ \Delta E= \left(E_2+\frac{\xi_{21}}2\right) - (E_2-\xi_{21}). $$

Simplificamos,

$$ \Delta E=\frac{\xi_{21}}2+\xi_{21}. $$

Finalmente,

$$ \boxed{ \Delta E=\frac32\xi_{21} } $$

### Interpretación física

Para el potencial coulombiano, $\xi_{21}>0$.

El estado $2p_{1/2}$ disminuye su energía, mientras que el estado $2p_{3/2}$ aumenta su energía.

|Estado|$\langle\mathbf L\cdot\mathbf S\rangle$|Corrección|
|---|--:|--:|
|$2p_{1/2}$|$-\hbar^2$|$-\xi_{21}$|
|$2p_{3/2}$|$\hbar^2/2$|$\xi_{21}/2$|

---

## 1(d)(iv). Reorganización de los seis estados $2p$

Inicialmente,

$$ g_{2p}=(2\ell+1)(2s+1)=3(2)=6. $$

Después del acoplamiento, cada valor de $j$ admite

$$ g_j=2j+1 $$

estados.

### Para $j=1/2$

$$ g_{1/2}=2\left(\frac12\right)+1=2. $$

Sus proyecciones son

$$ m_j=-\frac12,\frac12. $$

### Para $j=3/2$

$$ g_{3/2}=2\left(\frac32\right)+1=4. $$

Sus proyecciones son

$$ m_j=-\frac32,-\frac12,\frac12,\frac32. $$

En consecuencia,

$$ \boxed{6=2+4} $$

La dimensión del espacio de estados permanece constante.

### ¿Qué degeneración se levanta?

Inicialmente, los seis estados tenían energía $E_2$.

Posteriormente,

$$ E_{2p_{1/2}}=E_2-\xi_{21}, $$$$ E_{2p_{3/2}}=E_2+\frac{\xi_{21}}2. $$

La interacción distingue los estados con diferente $j$.

### ¿Por qué permanecen degenerados los estados con diferente $m_j$?

Porque la corrección energética

$$ \Delta E_{n\ell j} = \frac{\xi_{n\ell}}2 [j(j+1)-\ell(\ell+1)-s(s+1)] $$

es independiente de $m_j$.

Físicamente, el Hamiltoniano conserva la simetría rotacional y no existe una dirección espacial privilegiada.

### Comprobación adicional

El promedio energético ponderado de las correcciones del subespacio $2p$ es

$$ \frac{2(-\xi_{21})+4(\xi_{21}/2)}6=0. $$

Esta comprobación confirma que el centro de gravedad energético del multiplete permanece en $E_2$ para esta perturbación.

---

%%# 1(d)(v). Construcción de estados mediante Clebsch–Gordan

Necesitamos obtener explícitamente

$$ \left|1,\frac12;\frac32,\frac12\right\rangle $$

y

$$ \left|1,\frac12;\frac12,\frac12\right\rangle. $$

Para simplificar la escritura, utilizaremos

$$ |m_\ell,\uparrow\rangle = |1,m_\ell\rangle \left|\frac12,\frac12\right\rangle, $$$$ |m_\ell,\downarrow\rangle = |1,m_\ell\rangle \left|\frac12,-\frac12\right\rangle. $$

En los kets acoplados omitiremos los valores fijos $\ell=1$ y $s=1/2$.

---

## Paso 1. Identificar las combinaciones posibles

Queremos estados con

$$ m_j=\frac12. $$

Como

$$ m_j=m_\ell+m_s, $$

tenemos dos posibilidades.

|$m_\ell$|$m_s$|$m_j$|
|--:|--:|--:|
|0|$+1/2$|$1/2$|
|1|$-1/2$|$1/2$|

Por tanto, los dos estados buscados deben ser combinaciones lineales de

$$ |0,\uparrow\rangle $$

y

$$ |1,\downarrow\rangle. $$

Es decir,

$$ |\psi\rangle= a|0,\uparrow\rangle+b|1,\downarrow\rangle. $$

Nuestro objetivo es encontrar $a$ y $b$.

---

## Paso 2. Comenzar con el estado de máxima proyección

El máximo valor posible de $m_j$ es

$$ m_j=\ell+s=\frac32. $$

Solo existe una combinación que lo produce,

$$ m_\ell=1,\qquad m_s=\frac12. $$

Por tanto,

$$ \boxed{ \left|\frac32,\frac32\right\rangle = |1,\uparrow\rangle } $$

---

## Paso 3. Aplicar el operador de descenso

Aplicamos

$$ \hat J_-=\hat L_-+\hat S_-. $$

Al lado izquierdo,

$$ \hat J_- \left|\frac32,\frac32\right\rangle = \hbar \sqrt{\left(\frac32+\frac32\right) \left(\frac32-\frac32+1\right)} \left|\frac32,\frac12\right\rangle. $$

Simplificamos,

$$ \hat J_- \left|\frac32,\frac32\right\rangle = \hbar\sqrt3 \left|\frac32,\frac12\right\rangle. $$

Al lado derecho,

$$ (\hat L_-+\hat S_-)|1,\uparrow\rangle. $$

Calculamos cada término.

### Contribución orbital

$$ \hat L_-|1,1\rangle = \hbar\sqrt{(1+1)(1-1+1)}|1,0\rangle. $$

Por tanto,

$$ \hat L_-|1,\uparrow\rangle = \hbar\sqrt2|0,\uparrow\rangle. $$

### Contribución del espín

$$ \hat S_-|\uparrow\rangle = \hbar|\downarrow\rangle. $$

Entonces,

$$ \hat S_-|1,\uparrow\rangle = \hbar|1,\downarrow\rangle. $$

### Sumamos

$$ \hbar\sqrt3 \left|\frac32,\frac12\right\rangle = \hbar\sqrt2|0,\uparrow\rangle + \hbar|1,\downarrow\rangle. $$

Dividimos por $\hbar\sqrt3$.

Obtenemos el primer resultado,

$$ \boxed{ \left|\frac32,\frac12\right\rangle = \sqrt{\frac23}|0,\uparrow\rangle + \sqrt{\frac13}|1,\downarrow\rangle } $$

Los coeficientes de Clebsch–Gordan son

$$ \sqrt{\frac23}, \qquad \sqrt{\frac13}. $$

---

## Paso 4. Construir el estado $j=1/2$ mediante ortogonalidad

Planteamos

$$ \left|\frac12,\frac12\right\rangle = a|0,\uparrow\rangle+b|1,\downarrow\rangle. $$

Debe ser ortogonal al estado anterior,

$$ \left\langle \frac32,\frac12 \middle| \frac12,\frac12 \right\rangle=0. $$

Por tanto,

$$ \sqrt{\frac23}a+\sqrt{\frac13}b=0. $$

Multiplicamos por $\sqrt3$,

$$ \sqrt2a+b=0. $$

Así,

$$ b=-\sqrt2a. $$

Además, el estado debe estar normalizado,

$$ |a|^2+|b|^2=1. $$

Escogemos coeficientes reales,

$$ a^2+2a^2=1. $$

Entonces,

$$ 3a^2=1. $$

Por tanto,

$$ a=\pm\frac1{\sqrt3}. $$

Escogiendo $a=-1/\sqrt3$, obtenemos

$$ b=\sqrt{\frac23}. $$

El segundo resultado es

$$ \boxed{ \left|\frac12,\frac12\right\rangle = -\sqrt{\frac13}|0,\uparrow\rangle + \sqrt{\frac23}|1,\downarrow\rangle } $$

El estado con ambos signos invertidos es físicamente equivalente, pues difiere únicamente en una fase global.

---

## Paso 5. Verificar la normalización y ortogonalidad

Para el primer estado,

$$ \frac23+\frac13=1. $$

Para el segundo,

$$ \frac13+\frac23=1. $$

Para el producto interno,

$$ -\sqrt{\frac23}\sqrt{\frac13} + \sqrt{\frac13}\sqrt{\frac23}=0. $$

Se cumplen las tres condiciones.

---

## Paso 6. Representación en coordenadas

Utilizamos

$$ |0,\uparrow\rangle \longrightarrow R_{21}(r)Y_1^0\chi_{1/2} $$

y

$$ |1,\downarrow\rangle \longrightarrow R_{21}(r)Y_1^1\chi_{-1/2}. $$

### Estado $j=3/2,\ m_j=1/2$

$$ \boxed{ \Psi_{\frac32,\frac12} = R_{21}(r) \left[ \sqrt{\frac23}Y_1^0\chi_{1/2} + \sqrt{\frac13}Y_1^1\chi_{-1/2} \right] } $$

Sustituimos los armónicos esféricos,

$$ \boxed{ \Psi_{\frac32,\frac12} = R_{21}(r) \left[ \frac{\cos\theta}{\sqrt{2\pi}}\chi_{1/2} - \frac{\sin\theta e^{i\phi}}{\sqrt{8\pi}}\chi_{-1/2} \right] } $$

### Estado $j=1/2,\ m_j=1/2$

$$ \boxed{ \Psi_{\frac12,\frac12} = R_{21}(r) \left[ -\sqrt{\frac13}Y_1^0\chi_{1/2} + \sqrt{\frac23}Y_1^1\chi_{-1/2} \right] } $$

Sustituyendo,

$$ \boxed{ \Psi_{\frac12,\frac12} = -\frac{R_{21}(r)}{\sqrt{4\pi}} \left[ \cos\theta\chi_{1/2} + \sin\theta e^{i\phi}\chi_{-1/2} \right] } $$

### Interpretación probabilística

Si el sistema está en

$$ \left|\frac32,\frac12\right\rangle, $$

una medición simultánea de $L_z$ y $S_z$ tiene los siguientes resultados posibles.

|Resultado|Probabilidad|
|---|--:|
|$m_\ell=0,\ m_s=1/2$|$2/3$|
|$m_\ell=1,\ m_s=-1/2$|$1/3$|

En ambos resultados,

$$ m_j=\frac12. $$

Esto ilustra por qué $m_j$ está bien definido mientras que $m_\ell$ y $m_s$ individualmente pueden presentar incertidumbre.

---

## 1(d)(vi). Diagrama energético

### Caso 1. Únicamente acoplamiento espín–órbita

Para los estados $2s$,

$$ \ell=0. $$

Por tanto,

$$ \hat{\mathbf L}\cdot\hat{\mathbf S}=0 $$

sobre ese subespacio y

$$ \Delta E_{2s_{1/2}}^{SO}=0. $$

El diagrama queda

```
 Energía ↑

                                         ─────────── 2p₃/₂
                                                      g = 4
                                          E₂ + ξ₂₁/2
                                              │
                     ┌── 2p  (g = 6) ────────┤
                     │                        │
 E₂ ─── n = 2 ───────┤   2s  (g = 2) ────────┼────── 2s₁/₂
        g = 8        │                        │        g = 2
                     │                        │        E₂
                     └────────────────────────┤
                                              │
                                         ─────────── 2p₁/₂
                                                      g = 2
                                           E₂ − ξ₂₁


       Coulomb       Clasificación          Espín–órbita
                       orbital
```

Los subespacios $2s$ y $2p$ tienen inicialmente la misma energía. Su clasificación orbital no representa todavía un desdoblamiento energético.

### Caso 2. Estructura fina completa

La estructura fina completa incorpora tres correcciones principales,

$$ \boxed{ \hat H_{\mathrm{fs}} = \hat H_0+\hat H_{\mathrm{rel}} +\hat H_{SO}+\hat H_D } $$

En la aproximación de núcleo fijo, estas son las siguientes.

#### Corrección relativista a la energía cinética

Surge de expandir la expresión relativista

$$ E=\sqrt{p^2c^2+m_e^2c^4}. $$

Restando la energía de reposo y expandiendo,

$$ T= \frac{p^2}{2m_e} - \frac{p^4}{8m_e^3c^2} +\cdots $$

Por tanto,

$$ \boxed{ \hat H_{\mathrm{rel}} = -\frac{\hat p^4}{8m_e^3c^2} } $$

#### Acoplamiento espín–órbita

$$ \boxed{ \hat H_{SO} = \xi(r)\hat{\mathbf L}\cdot\hat{\mathbf S} } $$

#### Término de Darwin

$$ \boxed{ \hat H_D= \frac{\hbar^2}{8m_e^2c^2}\nabla^2V } $$

Para un potencial coulombiano puntual, esta corrección es proporcional a $\delta^3(\mathbf r)$, por lo que afecta a los estados $s$, cuyas funciones espaciales pueden ser distintas de cero en el origen.

### Resultado conjunto

En la aproximación usual de estructura fina del hidrógeno, despreciando retroceso adicional, desplazamiento de Lamb e interacción hiperfina, la corrección depende de $n$ y $j$.

$$ \Delta E_{nj}^{\mathrm{fs}} = -\frac{m_ec^2(Z\alpha)^4}{2n^3} \left[ \frac1{j+\frac12}-\frac{3}{4n} \right]. $$

Así, los estados

$$ 2s_{1/2} \quad\text{y}\quad 2p_{1/2} $$

poseen el mismo $n$ y el mismo $j$, por lo cual permanecen degenerados en esta aproximación.

```
 Energía ↑

 E₂  ─────────────────── Referencia coulombiana

                       ─────────── 2p₃/₂
                                    g = 4
                            │
                            │  ΔEfs
                            │
                       ─────────── 2s₁/₂  g = 2
                       ─────────── 2p₁/₂  g = 2
                                    g total = 4
```

La separación adicional entre $2s_{1/2}$ y $2p_{1/2}$ aparece al considerar, entre otros efectos, el desplazamiento de Lamb.

**Esta distinción es fundamental para responder correctamente el numeral.** El diagrama obtenido exclusivamente con $\hat H_{SO}$ tiene tres energías diferentes, mientras que la estructura fina completa idealizada posee dos energías diferentes para $n=2$.%%

---

# PARTE IV. RESOLUCIÓN DEL EJERCICIO 2

# 2. Estructura hiperfina del estado fundamental del hidrógeno

## Objetivo físico del ejercicio

En el primer ejercicio estudiamos el acoplamiento

$$ \mathbf J=\mathbf L+\mathbf S. $$

Ahora incorporamos una propiedad adicional del núcleo, su espín.

El momento magnético del protón interactúa con el campo magnético asociado al electrón. Para el estado $1s$, la contribución de contacto de Fermi es especialmente importante debido a la densidad electrónica no nula en el núcleo.

Dentro del nivel considerado, esta interacción se modela mediante

$$ \hat H_{\mathrm{hfs}} = A\hat{\mathbf I}\cdot\hat{\mathbf J}. $$

El procedimiento matemático será prácticamente el mismo del ejercicio anterior.

|Ejercicio 1|Ejercicio 2|
|---|---|
|$\mathbf L$|$\mathbf J$|
|$\mathbf S$|$\mathbf I$|
|$\mathbf J=\mathbf L+\mathbf S$|$\mathbf F=\mathbf J+\mathbf I$|
|$\mathbf L\cdot\mathbf S$|$\mathbf I\cdot\mathbf J$|
|$j$|$F$|
|$m_j$|$m_F$|
|$\xi_{n\ell}$|$A$, en convención energética|

---

# 2(a). Estado orbital y energía cinética angular

## 2(a)(i). Función de onda del estado fundamental

El estado fundamental del hidrógeno posee

$$ n=1. $$

Los valores permitidos de $\ell$ satisfacen

$$ \ell=0,\ldots,n-1. $$

Por tanto,

$$ \ell=0. $$

Como

$$ m_\ell=-\ell,\ldots,\ell, $$

necesariamente

$$ m_\ell=0. $$

La función de onda espacial es

$$ \boxed{ \psi_{100}(r,\theta,\phi) = R_{10}(r)Y_0^0(\theta,\phi) } $$

Dado que

$$ Y_0^0=\frac1{\sqrt{4\pi}}, $$

obtenemos

$$ \boxed{ \psi_{100}=\frac{R_{10}(r)}{\sqrt{4\pi}} } $$

La función radial normalizada del estado fundamental de hidrógeno es

$$ R_{10}(r) = 2a_\mu^{-3/2}e^{-r/a_\mu}, $$

donde

$$ a_\mu=\frac{4\pi\varepsilon_0\hbar^2}{\mu e^2}. $$

Entonces,

$$ \boxed{ \psi_{100}(r) = \frac1{\sqrt{\pi a_\mu^3}}e^{-r/a_\mu} } $$

### Demostración de que la energía cinética angular es cero

Partimos de

$$ \hat T_{\mathrm{ang}} = \frac{\hat L^2}{2\mu r^2}. $$

Aplicamos el operador sobre la función de onda,

$$ \hat T_{\mathrm{ang}}\psi_{100} = \frac{R_{10}(r)}{2\mu r^2} \hat L^2Y_0^0. $$

Sabemos que

$$ \hat L^2Y_0^0 = \hbar^2(0)(0+1)Y_0^0=0. $$

Por tanto,

$$ \boxed{ \hat T_{\mathrm{ang}}\psi_{100}=0 } $$

y

$$ \boxed{ \langle T_{\mathrm{ang}}\rangle=0 } $$

### ¿Por qué la energía cinética total sigue siendo diferente de cero?

Porque

$$ \hat T=\hat T_r+\hat T_{\mathrm{ang}}. $$

Aunque la segunda contribución sea cero, la función radial depende de $r$.

Podemos demostrarlo explícitamente.

Sea

$$ \psi_{100}=Ce^{-r/a_\mu}. $$

Derivando,

$$ \frac{\partial\psi_{100}}{\partial r} = -\frac1{a_\mu}\psi_{100}. $$

Multiplicamos por $r^2$,

$$ r^2\frac{\partial\psi_{100}}{\partial r} = -\frac{r^2}{a_\mu}\psi_{100}. $$

Derivando nuevamente,

$$ \frac{\partial}{\partial r} \left(r^2\frac{\partial\psi_{100}}{\partial r}\right) = \left( -\frac{2r}{a_\mu}+\frac{r^2}{a_\mu^2} \right)\psi_{100}. $$

Aplicamos el operador radial,

$$ \hat T_r\psi_{100} = -\frac{\hbar^2}{2\mu} \left( -\frac{2}{a_\mu r}+\frac1{a_\mu^2} \right)\psi_{100}. $$

Finalmente,

$$ \boxed{ \hat T_r\psi_{100} = \frac{\hbar^2}{2\mu} \left( \frac{2}{a_\mu r}-\frac1{a_\mu^2} \right)\psi_{100} \neq0 } $$

Adicionalmente, utilizando el teorema del virial para el potencial de Coulomb,

$$ 2\langle T\rangle=-\langle V\rangle. $$

Como

$$ E=\langle T\rangle+\langle V\rangle, $$

tenemos

$$ E=-\langle T\rangle. $$

Para el estado fundamental,

$$ E_1\approx-13.6\ \mathrm{eV}. $$

Así,

$$ \boxed{ \langle T\rangle\approx13.6\ \mathrm{eV} } $$

Toda esta energía cinética corresponde a la contribución radial en el estado $1s$.

---

## 2(a)(ii). Ecuaciones de valores propios y simetría esférica

Como

$$ \ell=0,\qquad m_\ell=0, $$

obtenemos

$$ \hat L^2|100\rangle = \hbar^2(0)(1)|100\rangle. $$

Por tanto,

$$ \boxed{\hat L^2|100\rangle=0} $$

Asimismo,

$$ \hat L_z|100\rangle = \hbar(0)|100\rangle. $$

Entonces,

$$ \boxed{\hat L_z|100\rangle=0} $$

La densidad de probabilidad es

$$ |\psi_{100}|^2 = \frac1{\pi a_\mu^3}e^{-2r/a_\mu}. $$

Depende únicamente de $r$.

Una rotación modifica $\theta$ y $\phi$, pero mantiene constante $r$. Por ello, la distribución de probabilidad es invariante bajo rotaciones.

$$ \boxed{\text{El estado espacial }1s\text{ posee simetría esférica.}} $$

---

# 2(b). De los estados electrónicos a los estados hiperfinos

## 2(b)(i). Estados antes de la interacción hiperfina

En el estado fundamental,

$$ \ell=0,\qquad s=\frac12. $$

Por la regla de suma de momentos angulares,

$$ j=|\ell-s|=\frac12. $$

El protón posee

$$ I=\frac12. $$

Antes de introducir la interacción hiperfina utilizamos

$$ \boxed{ \{\hat H_{\mathrm{fs}},\hat L^2,\hat S^2, \hat J^2,\hat J_z,\hat I^2,\hat I_z\} } $$

La base es

$$ |n\ell s j m_j\rangle|I m_I\rangle. $$

Como $n,\ell,s,j,I$ están fijos, podemos concentrarnos en $m_j$ y $m_I$.

Cada uno admite dos valores,

$$ m_j=\pm\frac12, \qquad m_I=\pm\frac12. $$

Los cuatro estados son

|Estado|$m_j$|$m_I$|Notación|$m_F=m_j+m_I$|
|---|--:|--:|---|--:|
|1|$+1/2$|$+1/2$|(|\uparrow\uparrow\rangle)|
|2|$+1/2$|$-1/2$|(|\uparrow\downarrow\rangle)|
|3|$-1/2$|$+1/2$|(|\downarrow\uparrow\rangle)|
|4|$-1/2$|$-1/2$|(|\downarrow\downarrow\rangle)|

La primera flecha corresponde al momento angular electrónico $\mathbf J$, y la segunda al espín nuclear $\mathbf I$.

La degeneración inicial es

$$ g=(2j+1)(2I+1). $$

Sustituyendo,

$$ g=(2)(2). $$$$ \boxed{g=4} $$

### ¿Por qué son degenerados?

Porque al despreciar la interacción hiperfina y los campos externos, la energía del nivel electrónico es independiente de $m_j$ y $m_I$.

Los cuatro estados poseen la misma energía electrónica.

---

## 2(b)(ii). Momento angular total del átomo

Definimos

$$ \boxed{ \hat{\mathbf F}=\hat{\mathbf J}+\hat{\mathbf I} } $$

La regla general de adición de momentos angulares establece

$$ \boxed{ F=|j-I|,|j-I|+1,\ldots,j+I } $$

### ¿De dónde procede esta regla?

La máxima proyección posible es

$$ m_F^{\max}=j+I. $$

Ese estado de máxima proyección genera, mediante operadores de descenso, un multiplete completo con

$$ F=j+I. $$

Después se construyen los estados ortogonales restantes, empezando con el siguiente valor máximo disponible de proyección. El procedimiento genera sucesivamente los multipletes $j+I-1,j+I-2,\ldots$.

Se detiene en $|j-I|$, ya que la suma de las dimensiones de estos multipletes agota el espacio producto,

$$ \sum_{F=|j-I|}^{j+I}(2F+1) = (2j+1)(2I+1). $$

Para verificarlo, si $j\ge I$, hay $2I+1$ términos y su promedio es $2j+1$, lo que produce precisamente la dimensión del espacio original.

### Aplicación al hidrógeno

Sustituimos

$$ j=I=\frac12. $$

El mínimo es

$$ F_{\min}= \left|\frac12-\frac12\right|=0. $$

El máximo es

$$ F_{\max}= \frac12+\frac12=1. $$

Por tanto,

$$ \boxed{F=0,1} $$

Sus ecuaciones de valores propios son

$$ \boxed{ \hat F^2|F m_F\rangle = \hbar^2F(F+1)|F m_F\rangle } $$

y

$$ \boxed{ \hat F_z|F m_F\rangle = \hbar m_F|F m_F\rangle } $$

Los valores posibles son

|$F$|$m_F$|$F^2$|Degeneración|
|--:|---|--:|--:|
|0|0|$0$|1|
|1|$-1,0,1$|$2\hbar^2$|3|

---

## 2(b)(iii). Nuevo CCOC

Al introducir la interacción hiperfina,

$$ \hat H= \hat H_{\mathrm{fs}}+\hat H_{\mathrm{hfs}}. $$

El conjunto conveniente es

$$ \boxed{ \{\hat H,\hat L^2,\hat S^2,\hat J^2, \hat I^2,\hat F^2,\hat F_z\} } $$

Repitamos el razonamiento del primer ejercicio.

$$ \hat H_{\mathrm{hfs}} = A_{\mathrm{op}} (\hat I_x\hat J_x+\hat I_y\hat J_y+\hat I_z\hat J_z). $$

Aquí utilizo $A_{\mathrm{op}}$ para distinguir el coeficiente que multiplica operadores dimensionales de la constante energética del siguiente numeral.

Al evaluar los conmutadores,

$$ [\hat H_{\mathrm{hfs}},\hat J_z] = i\hbar A_{\mathrm{op}} (\hat I_y\hat J_x-\hat I_x\hat J_y). $$

Por tanto,

$$ \boxed{ [\hat H_{\mathrm{hfs}},\hat J_z]\neq0 } $$

en general.

Análogamente,

$$ [\hat H_{\mathrm{hfs}},\hat I_z] = -i\hbar A_{\mathrm{op}} (\hat I_y\hat J_x-\hat I_x\hat J_y). $$

Por tanto,

$$ \boxed{ [\hat H_{\mathrm{hfs}},\hat I_z]\neq0 } $$

Como

$$ \hat F_z=\hat J_z+\hat I_z, $$

entonces,

$$ [\hat H_{\mathrm{hfs}},\hat F_z] = [\hat H_{\mathrm{hfs}},\hat J_z] + [\hat H_{\mathrm{hfs}},\hat I_z]. $$

Los términos se cancelan.

$$ \boxed{ [\hat H_{\mathrm{hfs}},\hat F_z]=0 } $$

La interacción permite intercambiar proyección de momento angular entre el electrón y el núcleo, conservando la proyección total del átomo.

---

# 2(c). Separación hiperfina y degeneración

## 2(c)(i). Correcciones energéticas

### Paso 1. Obtener la identidad fundamental

Partimos de

$$ \hat{\mathbf F}=\hat{\mathbf J}+\hat{\mathbf I}. $$

Elevamos al cuadrado,

$$ \hat F^2= \hat J^2+\hat I^2+ 2\hat{\mathbf I}\cdot\hat{\mathbf J}. $$

Despejamos,

$$ \boxed{ \hat{\mathbf I}\cdot\hat{\mathbf J} = \frac12(\hat F^2-\hat I^2-\hat J^2) } $$

### Paso 2. Sustituir en el Hamiltoniano

$$ \hat H_{\mathrm{hfs}} = \frac{A_{\mathrm{op}}}2 (\hat F^2-\hat I^2-\hat J^2). $$

Aplicamos a un estado acoplado,

$$ \begin{aligned} \hat H_{\mathrm{hfs}}|F m_F\rangle ={}& \frac{A_{\mathrm{op}}\hbar^2}2 [F(F+1)-I(I+1)\\ &-j(j+1)]|F m_F\rangle. \end{aligned} $$

### Aclaración sobre las unidades de $A$

El enunciado escribe inicialmente

$$ \hat H_{\mathrm{hfs}}=A\hat{\mathbf I}\cdot\hat{\mathbf J} $$

y posteriormente utiliza $A$ como una energía.

Para que ambas expresiones sean dimensionalmente consistentes, se debe absorber $\hbar^2$ en la constante,

$$ A=A_{\mathrm{op}}\hbar^2. $$

Equivalentemente, utilizando $A$ con unidades de energía, el Hamiltoniano se escribe

$$ \hat H_{\mathrm{hfs}} = \frac{A}{\hbar^2} \hat{\mathbf I}\cdot\hat{\mathbf J}. $$

Utilizaremos en adelante la convención energética solicitada por el parcial.

$$ \boxed{ \Delta E_F= \frac A2 [F(F+1)-I(I+1)-j(j+1)] } $$

---

### Paso 3. Calcular los términos comunes

Como

$$ I=j=\frac12, $$

tenemos

$$ I(I+1)=\frac34, $$$$ j(j+1)=\frac34. $$

Por tanto,

$$ \Delta E_F= \frac A2\left[F(F+1)-\frac32\right]. $$

---

### Caso A. Triplete $F=1$

$$ F(F+1)=1(2)=2. $$

Sustituimos,

$$ \Delta E_{F=1} = \frac A2\left(2-\frac32\right). $$

Simplificamos,

$$ \Delta E_{F=1} = \frac A2\left(\frac12\right). $$

Finalmente,

$$ \boxed{ \Delta E_{F=1}=\frac A4 } $$

---

### Caso B. Singlete $F=0$

$$ F(F+1)=0. $$

Sustituimos,

$$ \Delta E_{F=0} = \frac A2\left(0-\frac32\right). $$

Entonces,

$$ \boxed{ \Delta E_{F=0}=-\frac{3A}{4} } $$

---

### Paso 4. Calcular la separación hiperfina

$$ \Delta E_{\mathrm{hfs}} = E_{F=1}-E_{F=0}. $$

Sustituimos,

$$ \Delta E_{\mathrm{hfs}} = \frac A4-\left(-\frac{3A}{4}\right). $$

Por tanto,

$$ \boxed{ \Delta E_{\mathrm{hfs}}=A } $$

Para el estado fundamental del hidrógeno ordinario, $A>0$, de modo que el triplete tiene mayor energía que el singlete.

---

## 2(c)(ii). Degeneraciones

La degeneración de cada multiplete está dada por

$$ g_F=2F+1. $$

### Para $F=1$

$$ g_1=2(1)+1=3. $$

Sus estados son

$$ |1,1\rangle,\quad|1,0\rangle,\quad|1,-1\rangle. $$

Este conjunto recibe el nombre de **triplete**.

### Para $F=0$

$$ g_0=2(0)+1=1. $$

El único estado es

$$ |0,0\rangle. $$

Recibe el nombre de **singlete**.

En consecuencia,

$$ \boxed{4=3+1} $$

### Diagrama energético

```
 Energía ↑

                              ─────────────  F = 1
                                             Triplete
                                             mF = −1, 0, 1
                               E₀ + A/4      g = 3
                                    │
 E₀ ─────────── 1s                  │
                 g = 4              │  ΔEhfs = A
                                    │
                                    │
                              ─────────────  F = 0
                                             Singlete
                               E₀ − 3A/4     mF = 0
                                             g = 1
```

### ¿Por qué el triplete permanece degenerado?

Porque

$$ \Delta E_F= \frac A2 [F(F+1)-I(I+1)-j(j+1)] $$

depende de $F$, pero es independiente de $m_F$.

La simetría rotacional se conserva en ausencia de campos externos.

### Comprobación

El promedio ponderado de las correcciones es

$$ \frac{3(A/4)+1(-3A/4)}4=0. $$

Por tanto, el centro de gravedad energético se conserva.

---

# 2(d). Kets acoplados y funciones de onda

## 2(d)(i). Construcción de los cuatro estados acoplados

Utilizaremos la notación abreviada

$$ |\uparrow\uparrow\rangle,\quad |\uparrow\downarrow\rangle,\quad |\downarrow\uparrow\rangle,\quad |\downarrow\downarrow\rangle. $$

Recordemos que

$$ \hat F_-=\hat J_-+\hat I_-. $$

---

## Paso 1. Construir el estado $|1,1\rangle$

El valor máximo de $m_F$ es

$$ m_F=m_j+m_I=\frac12+\frac12=1. $$

Solo existe una combinación posible.

$$ \boxed{ |1,1\rangle=|\uparrow\uparrow\rangle } $$

---

## Paso 2. Construir el estado $|1,0\rangle$

Aplicamos el operador de descenso,

$$ \hat F_-|1,1\rangle = \hbar\sqrt{(1+1)(1-1+1)}|1,0\rangle. $$

Por tanto,

$$ \hat F_-|1,1\rangle = \hbar\sqrt2|1,0\rangle. $$

Por otro lado,

$$ (\hat J_-+\hat I_-)|\uparrow\uparrow\rangle = \hbar|\downarrow\uparrow\rangle + \hbar|\uparrow\downarrow\rangle. $$

Igualamos,

$$ \hbar\sqrt2|1,0\rangle = \hbar \left( |\downarrow\uparrow\rangle+ |\uparrow\downarrow\rangle \right). $$

Dividimos por $\hbar\sqrt2$.

$$ \boxed{ |1,0\rangle = \frac1{\sqrt2} \left( |\uparrow\downarrow\rangle+ |\downarrow\uparrow\rangle \right) } $$

---

## Paso 3. Construir el estado $|1,-1\rangle$

Aplicamos nuevamente el operador de descenso,

$$ \hat F_-|1,0\rangle = \hbar\sqrt2|1,-1\rangle. $$

Por otro lado,

$$ \begin{aligned} \hat F_-|1,0\rangle &= \frac1{\sqrt2} (\hat J_-+\hat I_-) \left( |\uparrow\downarrow\rangle+ |\downarrow\uparrow\rangle \right)\\ &=\frac{\hbar}{\sqrt2} \left( |\downarrow\downarrow\rangle+ |\downarrow\downarrow\rangle \right)\\ &=\hbar\sqrt2|\downarrow\downarrow\rangle. \end{aligned} $$

Entonces,

$$ \boxed{ |1,-1\rangle=|\downarrow\downarrow\rangle } $$

---

## Paso 4. Construir el singlete $|0,0\rangle$

Debe tener

$$ m_F=0. $$

Las combinaciones posibles son

$$ |\uparrow\downarrow\rangle, \qquad |\downarrow\uparrow\rangle. $$

Proponemos

$$ |0,0\rangle = a|\uparrow\downarrow\rangle + b|\downarrow\uparrow\rangle. $$

Debe ser ortogonal a $|1,0\rangle$.

$$ \langle1,0|0,0\rangle=0. $$

Por tanto,

$$ \frac1{\sqrt2}(a+b)=0. $$

Así,

$$ b=-a. $$

Normalizamos,

$$ |a|^2+|b|^2=1. $$

Para coeficientes reales,

$$ 2a^2=1. $$

Por tanto,

$$ a=\frac1{\sqrt2}, \qquad b=-\frac1{\sqrt2}. $$

Finalmente,

$$ \boxed{ |0,0\rangle = \frac1{\sqrt2} \left( |\uparrow\downarrow\rangle- |\downarrow\uparrow\rangle \right) } $$

---

## Resultado conjunto

### Triplete $F=1$

$$ \boxed{ \begin{aligned} |1,1\rangle&=|\uparrow\uparrow\rangle,\$$2mm] |1,0\rangle&= \frac{|\uparrow\downarrow\rangle+ |\downarrow\uparrow\rangle}{\sqrt2},\$$2mm] |1,-1\rangle&=|\downarrow\downarrow\rangle. \end{aligned} } $$

### Singlete $F=0$

$$ \boxed{ |0,0\rangle= \frac{|\uparrow\downarrow\rangle- |\downarrow\uparrow\rangle}{\sqrt2} } $$

El triplete posee estructura de espín simétrica bajo el intercambio formal de los dos factores de espín. El singlete es antisimétrico.

---

## Verificación explícita de que son estados propios de $\hat F_z$

Sabemos que

$$ \hat F_z=\hat J_z+\hat I_z. $$

Aplicamos sobre los estados desacoplados,

$$ \hat F_z|\uparrow\uparrow\rangle = \hbar\left(\frac12+\frac12\right) |\uparrow\uparrow\rangle = \hbar|\uparrow\uparrow\rangle. $$$$ \hat F_z|\uparrow\downarrow\rangle = \hbar\left(\frac12-\frac12\right) |\uparrow\downarrow\rangle=0. $$$$ \hat F_z|\downarrow\uparrow\rangle=0. $$$$ \hat F_z|\downarrow\downarrow\rangle = -\hbar|\downarrow\downarrow\rangle. $$

Por linealidad,

$$ \boxed{ \begin{aligned} \hat F_z|1,1\rangle&=\hbar|1,1\rangle,\\ \hat F_z|1,0\rangle&=0,\\ \hat F_z|1,-1\rangle&=-\hbar|1,-1\rangle,\\ \hat F_z|0,0\rangle&=0. \end{aligned} } $$

---

## Verificación explícita de que son estados propios de $\hat F^2$

Utilizamos

$$ \hat F^2= \hat J^2+\hat I^2+ 2\hat J_z\hat I_z+ \hat J_+\hat I_-+ \hat J_-\hat I_+. $$

Como

$$ j=I=\frac12, $$

tenemos

$$ \hat J^2+\hat I^2=\frac32\hbar^2\mathbb 1. $$

En la base ordenada

$$ \{ |\uparrow\uparrow\rangle, |\uparrow\downarrow\rangle, |\downarrow\uparrow\rangle, |\downarrow\downarrow\rangle \}, $$

la representación matricial resulta

$$ \boxed{ \hat F^2= \hbar^2 \begin{pmatrix} 2&0&0&0\\ 0&1&1&0\\ 0&1&1&0\\ 0&0&0&2 \end{pmatrix} } $$

Los elementos fuera de la diagonal aparecen por los términos $\hat J_+\hat I_-$ y $\hat J_-\hat I_+$, que intercambian las dos configuraciones de proyección total nula.

### Estado $|1,1\rangle$

$$ \hat F^2 \begin{pmatrix} 1\\0\\0\\0 \end{pmatrix} = 2\hbar^2 \begin{pmatrix} 1\\0\\0\\0 \end{pmatrix}. $$

### Estado $|1,0\rangle$

$$ \hat F^2 \frac1{\sqrt2} \begin{pmatrix} 0\\1\\1\\0 \end{pmatrix} = \frac{\hbar^2}{\sqrt2} \begin{pmatrix} 0\\2\\2\\0 \end{pmatrix}. $$

Por tanto,

$$ \hat F^2|1,0\rangle=2\hbar^2|1,0\rangle. $$

### Estado $|1,-1\rangle$

$$ \hat F^2 \begin{pmatrix} 0\\0\\0\\1 \end{pmatrix} = 2\hbar^2 \begin{pmatrix} 0\\0\\0\\1 \end{pmatrix}. $$

### Estado $|0,0\rangle$

$$ \hat F^2 \frac1{\sqrt2} \begin{pmatrix} 0\\1\\-1\\0 \end{pmatrix} = \frac{\hbar^2}{\sqrt2} \begin{pmatrix} 0\\0\\0\\0 \end{pmatrix}. $$

Por tanto,

$$ \hat F^2|0,0\rangle=0. $$

Queda demostrado que

$$ \boxed{ \begin{aligned} \hat F^2|1,m_F\rangle&=2\hbar^2|1,m_F\rangle,\\ \hat F^2|0,0\rangle&=0. \end{aligned} } $$

Los cuatro estados son efectivamente estados propios simultáneos de $\hat F^2$ y $\hat F_z$.

---

# 2(d)(ii). Función de onda completa

Para el estado fundamental,

$$ \boxed{ \Psi_{F m_F}(r,\theta,\phi) = R_{10}(r)Y_0^0(\theta,\phi)|F m_F\rangle } $$

Como

$$ R_{10}(r)Y_0^0 = \frac{1}{\sqrt{\pi a_\mu^3}}e^{-r/a_\mu}, $$

podemos escribir

$$ \boxed{ \Psi_{F m_F} = \frac{e^{-r/a_\mu}}{\sqrt{\pi a_\mu^3}} |F m_F\rangle } $$

Las cuatro funciones completas son las siguientes.

$$ \Psi_{1,1} = \psi_{100}|\uparrow\uparrow\rangle, $$$$ \Psi_{1,0} = \frac{\psi_{100}}{\sqrt2} \left( |\uparrow\downarrow\rangle+ |\downarrow\uparrow\rangle \right), $$$$ \Psi_{1,-1} = \psi_{100}|\downarrow\downarrow\rangle, $$$$ \Psi_{0,0} = \frac{\psi_{100}}{\sqrt2} \left( |\uparrow\downarrow\rangle- |\downarrow\uparrow\rangle \right). $$

### ¿Por qué poseen la misma dependencia espacial?

Porque en el modelo efectivo propuesto por el parcial, la interacción hiperfina actúa dentro del subespacio orbital $1s$.

Todos los estados conservan

$$ n=1,\qquad\ell=0,\qquad m_\ell=0. $$

Las diferencias provienen de las combinaciones de los estados de espín electrónico y nuclear.

En una descripción de mayor precisión pueden existir pequeñas correcciones a la función espacial, que quedan fuera del modelo efectivo utilizado.

---

## Representación para un estado general

Debemos realizar dos cambios de base consecutivos.

### Primer acoplamiento

$$ \mathbf J=\mathbf L+\mathbf S. $$

Por tanto,

$$ |\ell s;jm_j\rangle = \sum_{m_\ell,m_s} \langle\ell m_\ell,s m_s|j m_j\rangle |\ell m_\ell\rangle|s m_s\rangle. $$

### Segundo acoplamiento

$$ \mathbf F=\mathbf J+\mathbf I. $$

Entonces,

$$ |jI;Fm_F\rangle = \sum_{m_j,m_I} \langle jm_j,Im_I|Fm_F\rangle |jm_j\rangle|Im_I\rangle. $$

Sustituimos la expresión del primer acoplamiento en el segundo.

Finalmente,

$$ \boxed{ \begin{aligned} \Psi_{n\ell sjIFm_F} (r,\theta,\phi) ={}&R_{n\ell}(r) \sum_{\substack{m_\ell,m_s\\m_j,m_I}} \langle\ell m_\ell,s m_s|jm_j\rangle\\ &\times \langle jm_j,Im_I|Fm_F\rangle\\ &\times Y_\ell^{m_\ell}(\theta,\phi) \chi_{m_s}\eta_{m_I}. \end{aligned} } $$

### Significado físico de los factores

| Factor                    | Significado físico                           |
| ------------------------- | -------------------------------------------- |
| $R_{n\ell}(r)$            | Distribución radial de amplitud              |
| $Y_\ell^{m_\ell}$         | Dependencia angular orbital                  |
| $\chi_{m_s}$              | Estado de espín electrónico                  |
| $\eta_{m_I}$              | Estado de espín nuclear                      |
| (\langle\ell m_\ell,s m_s | jm_j\rangle)                                 |
| (\langle jm_j,Im_I        | Fm_F\rangle)                                 |
| Sumatoria                 | Superposición de configuraciones compatibles |

Los coeficientes únicamente pueden ser distintos de cero cuando

$$ m_j=m_\ell+m_s $$

y

$$ m_F=m_j+m_I. $$

En consecuencia,

$$ \boxed{ m_F=m_\ell+m_s+m_I } $$

---

# 2(e). Jerarquía energética y conjuntos completos de observables compatibles

## 2(e)(i). Diagrama de la jerarquía

La jerarquía solicitada es

$$ \boxed{ n\longrightarrow\ell\longrightarrow j \longrightarrow F\longrightarrow m_F } $$

Su interpretación física general es

```
 n
 │
 │  Determina la energía coulombiana
 │
 ├── ℓ = 0, 1, ..., n − 1
 │    │
 │    │  Determina el momento angular orbital
 │    │
 │    ├── j = |ℓ − s|, ..., ℓ + s
 │    │    │
 │    │    │  Acoplamiento espín–órbita
 │    │    │
 │    │    ├── F = |j − I|, ..., j + I
 │    │    │    │
 │    │    │    │  Acoplamiento hiperfino
 │    │    │    │
 │    │    │    └── mF = −F, ..., F
 │    │    │
 │    │    │         Separación Zeeman
```

Para el estado fundamental del hidrógeno,

```
                         n = 1
                            │
                          ℓ = 0
                            │
                          j = 1/2
                            │
                ┌───────────┴───────────┐
                │                       │
              F = 0                   F = 1
                │                       │
              mF = 0           ┌────────┼────────┐
                               │        │        │
                            mF = −1  mF = 0   mF = 1
```

### Primera escala. Interacción de Coulomb

Hamiltoniano

$$ \hat H_0=\frac{\hat p^2}{2\mu}+V(r). $$

Energía

$$ E=E_n. $$

CCOC

$$ \boxed{ \{\hat H_0,\hat L^2,\hat L_z, \hat S^2,\hat S_z,\hat I^2,\hat I_z\} } $$

Base

$$ |n\ell m_\ell\rangle |s m_s\rangle |I m_I\rangle. $$

La energía distingue los distintos niveles $n$. Para un mismo $n$, permanecen degenerados los estados permitidos con diferentes $\ell,m_\ell,m_s,m_I$.

---

### Segunda escala. Estructura fina

Interacción característica

$$ \hat H_{SO}=\xi(r)\hat{\mathbf L}\cdot\hat{\mathbf S}. $$

CCOC

$$ \boxed{ \{\hat H_{\mathrm{fs}},\hat L^2,\hat S^2, \hat J^2,\hat J_z,\hat I^2,\hat I_z\} } $$

Base

$$ |n\ell s j m_j\rangle|I m_I\rangle. $$

El acoplamiento espín–órbita distingue diferentes valores de $j$ dentro de un subespacio con $\ell$ determinado.

Permanecen degeneradas las diferentes proyecciones $m_j$ y $m_I$.

Para el estado $1s$, únicamente existe $j=1/2$, por lo que este acoplamiento no produce un desdoblamiento orbital adicional.

---

### Tercera escala. Estructura hiperfina

Interacción

$$ \hat H_{\mathrm{hfs}} = \frac A{\hbar^2} \hat{\mathbf I}\cdot\hat{\mathbf J}. $$

CCOC

$$ \boxed{ \{\hat H,\hat L^2,\hat S^2,\hat J^2, \hat I^2,\hat F^2,\hat F_z\} } $$

Base

$$ |n\ell s j I F m_F\rangle. $$

Se distinguen estados con diferente $F$.

Los estados con diferente $m_F$ dentro del mismo multiplete permanecen degenerados en ausencia de campos externos.

---

### Cuarta escala. Campo magnético externo

Al aplicar un campo magnético externo,

$$ \mathbf B=B\hat{\mathbf z}, $$

surge una interacción magnética denominada efecto Zeeman.

En el régimen de campo débil, la corrección de primer orden puede escribirse como

$$ \boxed{ \Delta E_Z\simeq g_F\mu_B Bm_F } $$

donde $g_F$ es el factor de Landé hiperfino efectivo y $\mu_B$ es el magnetón de Bohr.

Ahora la energía puede distinguir las proyecciones $m_F$.

```
 Sin campo                 Campo magnético débil

                                    ─────── mF = +1
                                   /
 F = 1 ──────────────── ──────────── ─────── mF = 0
                                   \
                                    ─────── mF = −1


 F = 0 ───────────────────────────────────── mF = 0
```

Este diagrama omite las correcciones cuadráticas en el campo.

En la aproximación Zeeman lineal dentro de cada multiplete, utilizamos como CCOC efectivo

$$ \{\hat H_{\mathrm{ef}},\hat L^2,\hat S^2, \hat J^2,\hat I^2,\hat F^2,\hat F_z\}. $$

Para el Hamiltoniano magnético completo, $F^2$ puede dejar de conmutar exactamente con la interacción, mientras que $F_z$ sigue siendo una buena etiqueta cuando el eje de cuantización coincide con el campo. En campos intensos se vuelve conveniente recuperar la base $|jm_j\rangle|Im_I\rangle$.

---

## Tabla comparativa general

|Escala|Energía depende principalmente de|Base conveniente|Degeneración que se levanta|Degeneración restante|
|---|---|---|---|---|
|Coulombiana|$n$|(|n\ell m_\ell;s m_s;I m_I\rangle)|Entre distintos $n$|
|Espín–órbita|$n,\ell,j$|(|n\ell sjm_j\rangle|Im_I\rangle)|
|Estructura fina completa ideal|$n,j$|Base acoplada electrónica|Distintos $j$|$m_j,m_I$ y ciertos $\ell$|
|Hiperfina|$n,\ell,j,F$|(|n\ell sjIFm_F\rangle)|Distintos $F$|
|Zeeman débil|También $m_F$|Base hiperfina aproximada|Distintos $m_F$ cuando el desplazamiento es no nulo|Depende del campo y del nivel|

---

# 2(e)(ii). Línea de 21 cm del hidrógeno

## ¿Qué representa físicamente esta transición?

El estado fundamental del hidrógeno presenta dos niveles hiperfinos,

$$ F=1,\qquad F=0. $$

Cuando el átomo realiza una transición desde el triplete de mayor energía hacia el singlete de menor energía, puede emitir un fotón.

La energía del fotón es

$$ \Delta E=E_{F=1}-E_{F=0}. $$

Ya demostramos que

$$ \Delta E=A. $$

Por la relación de Planck,

$$ \Delta E=h\nu=\frac{hc}{\lambda}. $$

---

## Paso 1. Identificar los datos

$$ \lambda=21.1\ \mathrm{cm}. $$

Velocidad de la luz,

$$ c=2.99792458\times10^8\ \mathrm{m/s}. $$

Constante de Planck,

$$ h=6.62607015\times10^{-34}\ \mathrm{J\,s}. $$

---

## Paso 2. Convertir la longitud de onda a metros

$$ 21.1\ \mathrm{cm} = 21.1\times10^{-2}\ \mathrm m. $$$$ \boxed{\lambda=0.211\ \mathrm m} $$

---

## Paso 3. Despejar la frecuencia

Partimos de

$$ h\nu=\frac{hc}{\lambda}. $$

Cancelamos $h$,

$$ \boxed{\nu=\frac c\lambda} $$

Sustituyendo,

$$ \nu= \frac{2.99792458\times10^8}{0.211}. $$

Calculamos,

$$ \nu\approx1.4208173\times10^9\ \mathrm{Hz}. $$

Con las cifras significativas del dato proporcionado,

$$ \boxed{ \nu\approx1.42\times10^9\ \mathrm{Hz} } $$

o equivalentemente,

$$ \boxed{\nu\approx1.42\ \mathrm{GHz}} $$

---

## Paso 4. Calcular la energía de la transición

$$ \Delta E=h\nu. $$

Sustituimos,

$$ \Delta E= (6.62607015\times10^{-34}) (1.4208173\times10^9). $$

Entonces,

$$ \boxed{ \Delta E\approx9.41\times10^{-25}\ \mathrm J } $$

Convertimos a electronvoltios utilizando

$$ 1\ \mathrm{eV}=1.602176634\times10^{-19}\ \mathrm J. $$

Por tanto,

$$ \Delta E= \frac{9.41\times10^{-25}} {1.602176634\times10^{-19}}\ \mathrm{eV}. $$

Obtenemos

$$ \boxed{ \Delta E\approx5.88\times10^{-6}\ \mathrm{eV} } $$

Es decir,

$$ \boxed{ \Delta E\approx5.88\ \mu\mathrm{eV} } $$

En la convención energética utilizada,

$$ \boxed{A\approx5.88\ \mu\mathrm{eV}} $$

---

## Paso 5. Comparación con otras escalas energéticas

### Transición electrónica $n=2\rightarrow n=1$

Tenemos

$$ E_1=-13.6\ \mathrm{eV}, $$$$ E_2=-3.4\ \mathrm{eV}. $$

La diferencia energética es

$$ \Delta E_{\mathrm{electrónica}} = -3.4-(-13.6). $$$$ \boxed{ \Delta E_{\mathrm{electrónica}}=10.2\ \mathrm{eV} } $$

Su frecuencia es aproximadamente

$$ \nu_{\mathrm{electrónica}} = \frac{10.2\ \mathrm{eV}} {4.136\times10^{-15}\ \mathrm{eV\,s}}. $$$$ \boxed{ \nu_{\mathrm{electrónica}}\approx2.47\times10^{15}\ \mathrm{Hz} } $$

### Separación de estructura fina

Para el hidrógeno, la separación entre los niveles $2p_{3/2}$ y $2p_{1/2}$ es aproximadamente

$$ \Delta E_{\mathrm{fs}}\approx4.5\times10^{-5}\ \mathrm{eV}, $$

equivalente a unos $10.9\ \mathrm{GHz}$, como se muestra en este [diagrama de niveles del hidrógeno presentado en el CERN](https://indico.cern.ch/event/730318/contributions/3012593/attachments/1676487/2691742/Venumadhav.pdf#page=3).

### Comparación final

|Transición|Energía aproximada|Frecuencia aproximada|
|---|--:|--:|
|Electrónica $2\rightarrow1$|$10.2\ \mathrm{eV}$|$2.47\times10^{15}\ \mathrm{Hz}$|
|Fina $2p_{3/2}\rightarrow2p_{1/2}$|$4.5\times10^{-5}\ \mathrm{eV}$|$1.09\times10^{10}\ \mathrm{Hz}$|
|Hiperfina $1s,F=1\rightarrow F=0$|$5.88\times10^{-6}\ \mathrm{eV}$|$1.42\times10^9\ \mathrm{Hz}$|

En estos ejemplos,

$$ \boxed{ \Delta E_{\mathrm{electrónica}} \gg \Delta E_{\mathrm{fina}} > \Delta E_{\mathrm{hiperfina}} } $$

La separación electrónica considerada es aproximadamente $1.7\times10^6$ veces mayor que la hiperfina. La separación fina considerada es unas $7.7$ veces mayor que la hiperfina.

La pequeña energía hiperfina explica que la radiación emitida se encuentre en la región de las ondas de radio.

---

# PARTE VII. ERRORES FRECUENTES QUE DEBES EVITAR

|Error|Forma correcta|
|---|---|
|Confundir $\ell=0$ con energía cinética total nula|Únicamente se anula la contribución angular|
|Escribir $L=\hbar\ell$|$L=\hbar\sqrt{\ell(\ell+1)}$|
|Confundir $m_\ell$ con $\ell$|Uno determina la proyección y el otro la magnitud|
|Pensar que $m_\ell=0$ implica $L=0$|Esto requiere $\ell=0$|
|Sumar directamente $j=\ell+s$ como único resultado|Utilizar la regla triangular|
|Confundir $j$ con $m_j$|$j$ determina la magnitud y $m_j$ la proyección|
|Perder estados después de un acoplamiento|La dimensión total debe conservarse|
|Considerar que los coeficientes de Clebsch–Gordan son probabilidades|Las probabilidades son sus módulos al cuadrado|
|Olvidar la normalización de las superposiciones|La suma de los módulos cuadrados debe ser uno|
|Olvidar el factor $\hbar^2$ en los productos de momentos angulares|Revisar las unidades de la constante de acoplamiento|
|Confundir espín–órbita con estructura fina completa|Incorporar también las correcciones cinética relativista y de Darwin|
|Confundir frecuencia angular con frecuencia ordinaria|$E=\hbar\omega=h\nu$|

---

# Conclusión general

La idea más importante de todo el parcial es comprender que **las interacciones presentes en el Hamiltoniano determinan cuáles son los observables conservados y qué base resulta conveniente para describir el sistema**.

Inicialmente conocemos por separado las proyecciones orbital y de espín electrónico,

$$ |n\ell m_\ell;s m_s\rangle. $$

Al introducir el acoplamiento espín–órbita, adquiere importancia el momento angular electrónico total,

$$ |n\ell s j m_j\rangle. $$

Al incluir el espín nuclear, adquiere importancia el momento angular total del átomo,

$$ |n\ell sjIFm_F\rangle. $$

La secuencia fundamental es

$$ \boxed{ \begin{gathered} \mathbf L+\mathbf S=\mathbf J\\ \mathbf J+\mathbf I=\mathbf F \end{gathered} } $$

y energéticamente,

$$ \boxed{ \begin{aligned} 2p &: \quad 6\longrightarrow 2+4,\\ 1s &: \quad 4\longrightarrow 1+3. \end{aligned} } $$

Si dominas los conmutadores, la suma de momentos angulares, los operadores escalera y la identidad del producto escalar, tendrás las herramientas matemáticas necesarias para reconstruir prácticamente todas las soluciones de este parcial sin tener que memorizar cada resultado individual.