# Lista 8 — Mecánica cuántica I
## Aplicaciones de las representaciones en coordenadas y momento

# I. PRELIMINARES: CONCEPTOS, REPRESENTACIONES Y HERRAMIENTAS MATEMÁTICAS

Antes de resolver los ejercicios conviene establecer algunas ideas que se utilizarán repetidamente. La lista combina tres temas principales:

1. La representación de los operadores cuánticos en los espacios de coordenadas y momento.
2. La solución de ecuaciones de Schrödinger para distintos potenciales unidimensionales.
3. La separación de variables y la construcción de estados propios para sistemas con dos o tres grados de libertad.

## 1. Estado cuántico y representaciones

El estado de una partícula se describe mediante un ket $|\psi\rangle$ perteneciente al espacio de Hilbert del sistema.

El ket representa el estado físico, mientras que las funciones de onda son sus representaciones en determinadas bases.

### 1.1. Representación en coordenadas

La función de onda en coordenadas se define como

$$
\psi(\vec r)=\langle \vec r|\psi\rangle.
$$

En tres dimensiones,

$$
\vec r=(x,y,z).
$$

La función de onda contiene la información necesaria para calcular las probabilidades de posición.

La densidad de probabilidad de encontrar la partícula alrededor de la posición $\vec r$ es

$$
\rho(\vec r)=|\psi(\vec r)|^2.
$$

La probabilidad de encontrarla dentro de una región $\Omega$ es

$$
P(\Omega)=\int_\Omega |\psi(\vec r)|^2\,d^3r.
$$

La normalización exige

$$
\int_{\mathbb R^3}|\psi(\vec r)|^2\,d^3r=1.
$$

En una dimensión,

$$
\int_{-\infty}^{\infty}|\psi(x)|^2\,dx=1.
$$

### 1.2. Representación en momento

La representación en momento se define como

$$
\phi(\vec p)=\langle \vec p|\psi\rangle.
$$

La densidad de probabilidad de momento es

$$
\rho(\vec p)=|\phi(\vec p)|^2.
$$

La normalización correspondiente es

$$
\int_{\mathbb R^3}|\phi(\vec p)|^2\,d^3p=1.
$$

Es importante distinguir entre el estado físico y sus representaciones: $\psi(\vec r)$ y $\phi(\vec p)$ no son estados diferentes, sino dos maneras de describir el mismo estado.

### 1.3. Operadores posición y momento

En representación de coordenadas, los operadores posición y momento son

$$
\hat{\vec r}=\vec r
$$

y

$$
\hat{\vec p}=-i\hbar\nabla_{\vec r}.
$$

En una dimensión:

$$
\hat x=x,
\qquad
\hat p=-i\hbar\frac{\partial}{\partial x}.
$$

En representación de momento sucede lo contrario:

$$
\hat{\vec p}=\vec p,
$$

$$
\hat{\vec r}=i\hbar\nabla_{\vec p}.
$$

En una dimensión:

$$
\hat p=p,
\qquad
\hat x=i\hbar\frac{\partial}{\partial p}.
$$

Estas expresiones son fundamentales para toda la lista.

La razón es que los operadores posición y momento no conmutan:

$$
[\hat x,\hat p]=i\hbar.
$$

En tres dimensiones:

$$
[\hat x_i,\hat p_j]=i\hbar\delta_{ij}.
$$

La representación en coordenadas hace que posición sea un operador multiplicativo y momento un operador diferencial. La representación en momento intercambia esos papeles.

### 1.4. Ecuación de valores propios

Un observable $\hat A$ puede tener estados propios que satisfacen

$$
\hat A|a\rangle=a|a\rangle.
$$

Aquí $a$ es el valor propio asociado al observable.

Al proyectar esta ecuación en la base de coordenadas se obtiene

$$
\langle\vec r|\hat A|a\rangle
=
a\langle\vec r|a\rangle.
$$

Definiendo

$$
\psi_a(\vec r)=\langle\vec r|a\rangle,
$$

resulta una ecuación diferencial para la función propia.

En representación de momento se obtiene, análogamente,

$$
\langle\vec p|\hat A|a\rangle
=
a\phi_a(\vec p).
$$

Una misma ecuación de valores propios puede tener expresiones matemáticas diferentes dependiendo de la representación elegida, pero sus valores propios son independientes de ella.

### 1.5. Ecuación de Schrödinger y estados estacionarios

El operador hamiltoniano representa la energía total del sistema.

Para una partícula de masa $m$ en un potencial $V(\vec r)$:

$$
\hat H=\frac{\hat{\vec p}^{\,2}}{2m}+V(\hat{\vec r}).
$$

En representación de coordenadas:

$$
\hat H=
-\frac{\hbar^2}{2m}\nabla^2+V(\vec r).
$$

La ecuación de valores propios es

$$
\hat H|\psi_E\rangle=E|\psi_E\rangle.
$$

Su representación en coordenadas es

$$
-\frac{\hbar^2}{2m}\nabla^2\psi_E(\vec r)
+
V(\vec r)\psi_E(\vec r)
=
E\psi_E(\vec r).
$$

Esta es la ecuación de Schrödinger independiente del tiempo.

Si el potencial no depende explícitamente del tiempo, un estado propio de energía evoluciona según

$$
|\psi_E(t)\rangle
=
e^{-iEt/\hbar}|\psi_E(0)\rangle.
$$

Por tanto, su función de onda toma la forma

$$
\psi_E(\vec r,t)
=
\psi_E(\vec r)e^{-iEt/\hbar}.
$$

La densidad de probabilidad de un estado estacionario no cambia con el tiempo:

$$
|\psi_E(\vec r,t)|^2
=
|\psi_E(\vec r)|^2.
$$

Esto será importante en los ejercicios 4, 6, 10, 11 y 12.

---

# II. EJERCICIO 1

## Expresión de observables en función de posición y momento

El sistema tiene tres grados de libertad translacionales, por lo que debemos trabajar con los vectores

$$
\vec r=(x,y,z),
\qquad
\vec p=(p_x,p_y,p_z).
$$

El objetivo es expresar los observables empleando los operadores $\hat{\vec r}$ y $\hat{\vec p}$ y obtener sus ecuaciones de valores propios en ambas representaciones.

## 1(a). Componentes cartesianas del momento angular

### Concepto: momento angular orbital

El momento angular orbital clásico se define como

$$
\vec L=\vec r\times\vec p.
$$

En mecánica cuántica se construye el operador correspondiente:

$$
\hat{\vec L}=\hat{\vec r}\times\hat{\vec p}.
$$

Sus componentes son

$$
\hat L_x=\hat y\hat p_z-\hat z\hat p_y,
$$

$$
\hat L_y=\hat z\hat p_x-\hat x\hat p_z,
$$

$$
\hat L_z=\hat x\hat p_y-\hat y\hat p_x.
$$

### Representación en coordenadas

Utilizamos

$$
\hat p_x=-i\hbar\frac{\partial}{\partial x},
\qquad
\hat p_y=-i\hbar\frac{\partial}{\partial y},
\qquad
\hat p_z=-i\hbar\frac{\partial}{\partial z}.
$$

Por consiguiente,

$$
\boxed{
\hat L_x
=
-i\hbar
\left(
y\frac{\partial}{\partial z}
-
z\frac{\partial}{\partial y}
\right)
}
$$

$$
\boxed{
\hat L_y
=
-i\hbar
\left(
z\frac{\partial}{\partial x}
-
x\frac{\partial}{\partial z}
\right)
}
$$

$$
\boxed{
\hat L_z
=
-i\hbar
\left(
x\frac{\partial}{\partial y}
-
y\frac{\partial}{\partial x}
\right)
}
$$

Por ejemplo, la ecuación de valores propios para $\hat L_z$ es

$$
-i\hbar
\left(
x\frac{\partial}{\partial y}
-
y\frac{\partial}{\partial x}
\right)
\psi(\vec r)
=
\ell_z\psi(\vec r).
$$

Las ecuaciones para las otras componentes se obtienen sustituyendo el operador correspondiente.

### Representación en momento

Ahora utilizamos

$$
\hat x=i\hbar\frac{\partial}{\partial p_x},
\qquad
\hat y=i\hbar\frac{\partial}{\partial p_y},
\qquad
\hat z=i\hbar\frac{\partial}{\partial p_z}.
$$

Como las componentes de posición actúan mediante derivadas respecto al momento:

$$
\boxed{
\hat L_x
=
i\hbar
\left(
p_z\frac{\partial}{\partial p_y}
-
p_y\frac{\partial}{\partial p_z}
\right)
}
$$

$$
\boxed{
\hat L_y
=
i\hbar
\left(
p_x\frac{\partial}{\partial p_z}
-
p_z\frac{\partial}{\partial p_x}
\right)
}
$$

$$
\boxed{
\hat L_z
=
i\hbar
\left(
p_y\frac{\partial}{\partial p_x}
-
p_x\frac{\partial}{\partial p_y}
\right)
}
$$

Por ejemplo, la ecuación de valores propios de $\hat L_z$ es

$$
i\hbar
\left(
p_y\frac{\partial}{\partial p_x}
-
p_x\frac{\partial}{\partial p_y}
\right)
\phi(\vec p)
=
\ell_z\phi(\vec p).
$$

Observación: las tres componentes del momento angular no conmutan entre sí:

$$
[\hat L_x,\hat L_y]=i\hbar\hat L_z,
$$

$$
[\hat L_y,\hat L_z]=i\hbar\hat L_x,
$$

$$
[\hat L_z,\hat L_x]=i\hbar\hat L_y.
$$

Por tanto, no se pueden determinar simultáneamente valores propios definidos para las tres componentes.

---

## 1(b). Cuadrado del momento angular

Por definición:

$$
\hat L^2=\hat L_x^2+\hat L_y^2+\hat L_z^2.
$$

El cuadrado del momento angular es especialmente importante porque conmuta con cada una de sus componentes:

$$
[\hat L^2,\hat L_i]=0.
$$

Por esto es posible especificar simultáneamente los valores propios de $\hat L^2$ y de una componente, normalmente $\hat L_z$.

### Expresión en coordenadas cartesianas

Una expresión equivalente es

$$
\hat L^2
=
-\hbar^2
\left[
r^2\nabla^2
-
(\vec r\cdot\nabla)^2
-
\vec r\cdot\nabla
\right].
$$

Aquí

$$
r^2=x^2+y^2+z^2
$$

y

$$
\vec r\cdot\nabla
=
x\frac{\partial}{\partial x}
+
y\frac{\partial}{\partial y}
+
z\frac{\partial}{\partial z}.
$$

Por tanto, la ecuación de valores propios es

$$
\hat L^2\psi(\vec r)
=
\ell^2\psi(\vec r).
$$

Es decir,

$$
-\hbar^2
\left[
r^2\nabla^2
-
(\vec r\cdot\nabla)^2
-
\vec r\cdot\nabla
\right]
\psi(\vec r)
=
\ell^2\psi(\vec r).
$$

### Expresión en coordenadas esféricas

Introduciendo las coordenadas esféricas $(r,\theta,\varphi)$, el operador adquiere una expresión más sencilla:

$$
\boxed{
\hat L^2
=
-\hbar^2
\left[
\frac{1}{\sin\theta}
\frac{\partial}{\partial\theta}
\left(
\sin\theta\frac{\partial}{\partial\theta}
\right)
+
\frac{1}{\sin^2\theta}
\frac{\partial^2}{\partial\varphi^2}
\right]
}
$$

Sus funciones propias angulares son los armónicos esféricos $Y_l^m(\theta,\varphi)$:

$$
\hat L^2Y_l^m
=
\hbar^2l(l+1)Y_l^m.
$$

Los valores propios son

$$
\boxed{
\ell^2=\hbar^2l(l+1)
}
$$

con

$$
l=0,1,2,\ldots
$$

y

$$
m=-l,-l+1,\ldots,l.
$$

### Representación en momento

El operador tiene la misma estructura angular, pero ahora las coordenadas son las coordenadas esféricas del espacio de momentos:

$$
(p,\theta_p,\varphi_p).
$$

Por tanto,

$$
\boxed{
\hat L^2
=
-\hbar^2
\left[
\frac{1}{\sin\theta_p}
\frac{\partial}{\partial\theta_p}
\left(
\sin\theta_p
\frac{\partial}{\partial\theta_p}
\right)
+
\frac{1}{\sin^2\theta_p}
\frac{\partial^2}{\partial\varphi_p^2}
\right]
}
$$

La ecuación de valores propios es

$$
\hat L^2\phi(\vec p)=\ell^2\phi(\vec p).
$$

La dependencia angular de sus soluciones también se describe mediante armónicos esféricos.

---

## 1(c). Hamiltoniano de una partícula en un campo central

### Concepto: potencial central

Un potencial central depende únicamente de la distancia al origen:

$$
V(\vec r)=V(r).
$$

Es decir,

$$
V(r)=V\left(\sqrt{x^2+y^2+z^2}\right).
$$

La energía total es la suma de la energía cinética y la potencial:

$$
\boxed{
\hat H=\frac{\hat{\vec p}^{\,2}}{2m}+V(\hat r)
}
$$

donde

$$
\hat{\vec p}^{\,2}
=
\hat p_x^2+\hat p_y^2+\hat p_z^2.
$$

### Representación en coordenadas

Al sustituir $\hat{\vec p}=-i\hbar\nabla$:

$$
\boxed{
\hat H
=
-\frac{\hbar^2}{2m}\nabla^2+V(r)
}
$$

La ecuación de valores propios es

$$
\boxed{
\left[
-\frac{\hbar^2}{2m}\nabla^2+V(r)
\right]
\psi(\vec r)
=
E\psi(\vec r)
}
$$

En coordenadas esféricas:

$$
-\frac{\hbar^2}{2m}
\left[
\frac{1}{r^2}
\frac{\partial}{\partial r}
\left(
r^2\frac{\partial}{\partial r}
\right)
+
\frac{1}{r^2\sin\theta}
\frac{\partial}{\partial\theta}
\left(
\sin\theta\frac{\partial}{\partial\theta}
\right)
+
\frac{1}{r^2\sin^2\theta}
\frac{\partial^2}{\partial\varphi^2}
\right]\psi
+
V(r)\psi
=
E\psi.
$$

Como el potencial es central, podemos separar las variables:

$$
\psi(r,\theta,\varphi)
=
R(r)Y_l^m(\theta,\varphi).
$$

Esto reduce la ecuación tridimensional a una ecuación radial.

### Representación en momento

En esta representación:

$$
\hat{\vec p}^{\,2}=p^2
$$

y

$$
\hat r=i\hbar\nabla_p.
$$

Por tanto, formalmente:

$$
\boxed{
\hat H
=
\frac{p^2}{2m}
+
V\left(\sqrt{-\hbar^2\nabla_p^2}\right)
}
$$

La ecuación de valores propios queda

$$
\boxed{
\left[
\frac{p^2}{2m}
+
V\left(\sqrt{-\hbar^2\nabla_p^2}\right)
\right]\phi(\vec p)
=
E\phi(\vec p)
}
$$

Esta expresión debe entenderse mediante el cálculo funcional de operadores. En general, un potencial local en coordenadas no se convierte en una función multiplicativa de $p$ en la representación de momento.

Si, por ejemplo,

$$
V(r)=\frac{1}{2}m\omega^2r^2,
$$

entonces

$$
V(\hat r)
=
-\frac{1}{2}m\omega^2\hbar^2\nabla_p^2,
$$

y la ecuación en momento sí es una ecuación diferencial ordinaria en sus componentes.

---

## 1(d). Partícula cargada en presencia de un campo magnético

### Concepto: acoplamiento electromagnético mínimo

Una partícula con carga eléctrica $q$ sometida a un campo electromagnético se describe mediante el acoplamiento mínimo:

$$
\boxed{
\hat H=
\frac{1}{2m}
\left[
\hat{\vec p}-q\vec A(\hat{\vec r})
\right]^2
}
$$

Aquí $\vec A$ es el potencial vectorial electromagnético.

El campo magnético se obtiene mediante

$$
\vec B=\nabla\times\vec A.
$$

El operador que aparece en el hamiltoniano es el momento cinético:

$$
\hat{\vec \Pi}
=
\hat{\vec p}-q\vec A(\hat{\vec r}).
$$

No debe confundirse con el momento canónico $\hat{\vec p}$.

### Representación en coordenadas

Sustituyendo el operador momento:

$$
\boxed{
\hat H
=
\frac{1}{2m}
\left[
-i\hbar\nabla-q\vec A(\vec r)
\right]^2
}
$$

La ecuación de valores propios es

$$
\boxed{
\frac{1}{2m}
\left[
-i\hbar\nabla-q\vec A(\vec r)
\right]^2
\psi(\vec r)
=
E\psi(\vec r)
}
$$

Si se desarrolla el cuadrado, es necesario conservar el orden de los operadores:

$$
\hat H
=
\frac{1}{2m}
\left[
\hat p^2
-q(\hat{\vec p}\cdot\vec A+\vec A\cdot\hat{\vec p})
+q^2A^2
\right].
$$

En particular, posición y momento no conmutan, de modo que no es correcto tratar todas las cantidades como números ordinarios.

Al actuar sobre una función de onda:

$$
\left[-i\hbar\nabla-q\vec A(\vec r)\right]^2\psi
=
-\hbar^2\nabla^2\psi
+
iq\hbar
\left[
(\nabla\cdot\vec A)\psi
+
2\vec A\cdot\nabla\psi
\right]
+
q^2A^2\psi.
$$

### Representación en momento

Como

$$
\hat{\vec r}=i\hbar\nabla_p,
$$

el potencial vectorial se convierte en un operador:

$$
\vec A(\hat{\vec r})
=
\vec A(i\hbar\nabla_p).
$$

Por consiguiente,

$$
\boxed{
\frac{1}{2m}
\left[
\vec p-q\vec A(i\hbar\nabla_p)
\right]^2
\phi(\vec p)
=
E\phi(\vec p)
}
$$

Esta es la ecuación de valores propios en representación de momento.

---

## 1(e). Partícula en un campo central e interactuando con un campo electromagnético

Ahora se combinan las dos contribuciones anteriores.

Si existe un potencial central $V(r)$ y un campo electromagnético descrito por un potencial vectorial $\vec A$ y un potencial escalar $\Phi$, el hamiltoniano es

$$
\boxed{
\hat H
=
\frac{1}{2m}
\left[
\hat{\vec p}-q\vec A(\hat{\vec r})
\right]^2
+
V(\hat r)
+
q\Phi(\hat{\vec r},t)
}
$$

El término $q\Phi$ representa la energía potencial eléctrica.

### Representación en coordenadas

$$
\boxed{
\left\{
\frac{1}{2m}
\left[-i\hbar\nabla-q\vec A(\vec r)\right]^2
+
V(r)+q\Phi(\vec r,t)
\right\}\psi(\vec r)
=
E\psi(\vec r)
}
$$

Esta ecuación es válida como ecuación de valores propios de energía cuando el hamiltoniano no depende explícitamente del tiempo.

Si los campos dependen del tiempo, en general no existe una ecuación de valores propios independiente del tiempo y debe utilizarse la ecuación de Schrödinger dependiente del tiempo.

### Representación en momento

$$
\boxed{
\left\{
\frac{1}{2m}
\left[\vec p-q\vec A(i\hbar\nabla_p)\right]^2
+
V\left(\sqrt{-\hbar^2\nabla_p^2}\right)
+
q\Phi(i\hbar\nabla_p,t)
\right\}\phi(\vec p)
=
E\phi(\vec p)
}
$$

### Resumen del ejercicio 1

Las reglas que se deben recordar son

$$
\boxed{
\begin{aligned}
\text{Coordenadas:}\quad&
\hat{\vec r}=\vec r,
&
\hat{\vec p}=-i\hbar\nabla_r,
\\[2mm]
\text{Momento:}\quad&
\hat{\vec r}=i\hbar\nabla_p,
&
\hat{\vec p}=\vec p.
\end{aligned}
}
$$

La representación no cambia el observable ni su espectro. Cambia la forma matemática en la que actúa sobre la función de onda.

---

# III. PARTÍCULA LIBRE Y PAQUETES DE ONDA

# EJERCICIO 2

## Solución de la ecuación de energía cinética en representación de momento y coordenadas

Se tiene

$$
\frac{\hat p^2}{2m}|E\rangle=E|E\rangle.
$$

Este es el problema de valores propios de una partícula libre.

Para este ejercicio trabajaremos en una dimensión, en concordancia con la ecuación escrita en términos de un único operador de momento.

### Paso 1. Representación en momento

En esta representación:

$$
\hat p=p.
$$

Proyectamos sobre la base de momento:

$$
\langle p|
\frac{\hat p^2}{2m}
|E\rangle
=
E\langle p|E\rangle.
$$

Definiendo

$$
\phi_E(p)=\langle p|E\rangle,
$$

obtenemos

$$
\frac{p^2}{2m}\phi_E(p)
=
E\phi_E(p).
$$

Reorganizando:

$$
\left(\frac{p^2}{2m}-E\right)\phi_E(p)=0.
$$

La ecuación indica que la función solo puede tener soporte en los momentos que satisfacen

$$
\frac{p^2}{2m}=E.
$$

Por tanto,

$$
p=\pm\sqrt{2mE}.
$$

Definimos

$$
p_0=\sqrt{2mE}.
$$

La solución general, entendida como distribución, es

$$
\boxed{
\phi_E(p)
=
C_+\delta(p-p_0)
+
C_-\delta(p+p_0)
}
$$

La energía depende de $p^2$, por lo que los estados con momentos opuestos tienen la misma energía.

No se trata de una función ordinaria normalizable sobre toda la recta: los estados propios de momento y energía de una partícula libre pertenecen al espectro continuo y requieren normalización delta de Dirac.

### Paso 2. Transformación a coordenadas

La transformación de momento a coordenadas es

$$
\psi_E(x)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
\phi_E(p)e^{ipx/\hbar}\,dp.
$$

Sustituimos la solución anterior:

$$
\psi_E(x)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int
\left[
C_+\delta(p-p_0)
+
C_-\delta(p+p_0)
\right]
e^{ipx/\hbar}\,dp.
$$

Utilizando la propiedad

$$
\int f(p)\delta(p-p_0)\,dp=f(p_0),
$$

resulta

$$
\psi_E(x)
=
\frac{1}{\sqrt{2\pi\hbar}}
\left[
C_+e^{ip_0x/\hbar}
+
C_-e^{-ip_0x/\hbar}
\right].
$$

Por tanto,

$$
\boxed{
\psi_E(x)
=
A e^{ikx}+B e^{-ikx}
}
$$

donde

$$
k=\frac{p_0}{\hbar}
=
\frac{\sqrt{2mE}}{\hbar}.
$$

Esta es la solución de la ecuación de Schrödinger para una partícula libre.

### Paso 3. Comprobación directa

El hamiltoniano libre en coordenadas es

$$
\hat H=-\frac{\hbar^2}{2m}\frac{d^2}{dx^2}.
$$

La ecuación de valores propios es

$$
-\frac{\hbar^2}{2m}\frac{d^2\psi}{dx^2}
=
E\psi.
$$

Reordenando:

$$
\frac{d^2\psi}{dx^2}
+
\frac{2mE}{\hbar^2}\psi=0.
$$

Como

$$
k^2=\frac{2mE}{\hbar^2},
$$

obtenemos

$$
\frac{d^2\psi}{dx^2}+k^2\psi=0.
$$

Su solución general es

$$
\boxed{
\psi(x)=Ae^{ikx}+Be^{-ikx}.
}
$$

La solución coincide con la obtenida mediante la transformada de Fourier.

Interpretación:

- $e^{ikx}$ representa una onda que se propaga en la dirección positiva.
- $e^{-ikx}$ representa una onda que se propaga en la dirección negativa.
- Ambas tienen la misma energía porque esta depende de $p^2$.

---

# EJERCICIO 3

## Paquete gaussiano en representación de momento y coordenadas

Se proporciona

$$
\Psi(k)
=
N\exp\left[
-\frac{(k-k_0)^2d^2}{2}
\right].
$$

Aquí $k$ es el número de onda:

$$
p=\hbar k.
$$

El parámetro $k_0$ determina el valor central del número de onda, mientras que $d$ controla la anchura espacial del paquete.

Usaremos la convención de Fourier simétrica:

$$
\psi(x)
=
\frac{1}{\sqrt{2\pi}}
\int_{-\infty}^{\infty}
\Psi(k)e^{ikx}\,dk.
$$

Esta elección implica

$$
\int|\Psi(k)|^2\,dk
=
\int|\psi(x)|^2\,dx.
$$

### Paso 1. Normalización en representación de momento

La condición de normalización es

$$
\int_{-\infty}^{\infty}
|\Psi(k)|^2\,dk=1.
$$

Como $N$ puede elegirse real y positivo:

$$
|\Psi(k)|^2
=
N^2e^{-(k-k_0)^2d^2}.
$$

Entonces

$$
N^2
\int_{-\infty}^{\infty}
e^{-(k-k_0)^2d^2}\,dk=1.
$$

Realizamos el cambio de variable

$$
u=d(k-k_0),
$$

por lo que

$$
dk=\frac{du}{d}.
$$

Así:

$$
N^2\frac{1}{d}
\int_{-\infty}^{\infty}e^{-u^2}\,du=1.
$$

Utilizamos la integral gaussiana:

$$
\int_{-\infty}^{\infty}e^{-u^2}\,du=\sqrt{\pi}.
$$

Resulta

$$
N^2\frac{\sqrt{\pi}}{d}=1.
$$

Por consiguiente,

$$
\boxed{
N=\left(\frac{d^2}{\pi}\right)^{1/4}
}
$$

y la función normalizada es

$$
\boxed{
\Psi(k)
=
\left(\frac{d^2}{\pi}\right)^{1/4}
e^{-(k-k_0)^2d^2/2}
}
$$

### Paso 2. Transformada de Fourier a coordenadas

Tenemos

$$
\psi(x)
=
\frac{N}{\sqrt{2\pi}}
\int_{-\infty}^{\infty}
e^{-(k-k_0)^2d^2/2}e^{ikx}\,dk.
$$

Introducimos

$$
q=k-k_0.
$$

Entonces

$$
k=q+k_0
$$

y

$$
\psi(x)
=
\frac{N}{\sqrt{2\pi}}
e^{ik_0x}
\int_{-\infty}^{\infty}
e^{-d^2q^2/2}e^{iqx}\,dq.
$$

Utilizamos la transformada gaussiana:

$$
\int_{-\infty}^{\infty}
e^{-\alpha q^2+\beta q}\,dq
=
\sqrt{\frac{\pi}{\alpha}}
e^{\beta^2/(4\alpha)}.
$$

En nuestro caso:

$$
\alpha=\frac{d^2}{2},
\qquad
\beta=ix.
$$

Así:

$$
\int_{-\infty}^{\infty}
e^{-d^2q^2/2}e^{iqx}\,dq
=
\frac{\sqrt{2\pi}}{d}
e^{-x^2/(2d^2)}.
$$

Finalmente,

$$
\psi(x)
=
\frac{N}{d}
e^{-x^2/(2d^2)}
e^{ik_0x}.
$$

Sustituyendo $N$:

$$
\boxed{
\psi(x)
=
\left(\frac{1}{\pi d^2}\right)^{1/4}
e^{-x^2/(2d^2)}
e^{ik_0x}
}
$$

Esta es la función de onda del paquete gaussiano en coordenadas.

El factor $e^{ik_0x}$ representa una fase espacial asociada al momento central. No modifica la densidad de probabilidad.

### Paso 3. Comprobación de la normalización en coordenadas

Calculamos el módulo cuadrado:

$$
|\psi(x)|^2
=
\left(\frac{1}{\pi d^2}\right)^{1/2}
e^{-x^2/d^2}.
$$

Por tanto:

$$
\int_{-\infty}^{\infty}
|\psi(x)|^2\,dx
=
\frac{1}{\sqrt{\pi}d}
\int_{-\infty}^{\infty}e^{-x^2/d^2}\,dx.
$$

Haciendo

$$
u=\frac{x}{d},
$$

se obtiene

$$
\int_{-\infty}^{\infty}e^{-x^2/d^2}\,dx
=
d\sqrt{\pi}.
$$

Por tanto,

$$
\boxed{
\int|\psi(x)|^2\,dx=1.
}
$$

La transformada de Fourier conserva la normalización.

### Paso 4. Distribución de probabilidad del número de onda

La densidad de probabilidad en el espacio de $k$ es

$$
\boxed{
|\Psi(k)|^2
=
\frac{d}{\sqrt{\pi}}
e^{-d^2(k-k_0)^2}
}
$$

Esta distribución es una gaussiana centrada en $k_0$.

Su máximo es

$$
|\Psi(k_0)|^2=\frac{d}{\sqrt{\pi}}.
$$

Para encontrar los puntos donde la distribución ha disminuido a $1/e$ de su valor máximo, planteamos

$$
|\Psi(k)|^2
=
\frac{1}{e}|\Psi(k_0)|^2.
$$

Esto implica

$$
e^{-d^2(k-k_0)^2}=e^{-1}.
$$

Por lo tanto,

$$
d^2(k-k_0)^2=1.
$$

De aquí:

$$
k-k_0=\pm\frac{1}{d}.
$$

Los puntos son

$$
k_-=k_0-\frac{1}{d},
\qquad
k_+=k_0+\frac{1}{d}.
$$

La anchura completa es

$$
k_+-k_-=\frac{2}{d}.
$$

La semianchura es

$$
\boxed{
\Delta k_{\text{1/e}}=\frac{1}{d}.
}
$$

Como $p=\hbar k$:

$$
\boxed{
\Delta p_{\text{1/e}}=\frac{\hbar}{d}.
}
$$

### Paso 5. Distribución de probabilidad de la posición

En coordenadas:

$$
\boxed{
|\psi(x)|^2
=
\frac{1}{\sqrt{\pi}d}
e^{-x^2/d^2}
}
$$

La distribución está centrada en $x=0$.

Su máximo es

$$
|\psi(0)|^2=\frac{1}{\sqrt{\pi}d}.
$$

Buscamos los puntos donde la distribución es $1/e$ del máximo:

$$
e^{-x^2/d^2}=e^{-1}.
$$

Entonces

$$
\frac{x^2}{d^2}=1.
$$

Por tanto,

$$
x=\pm d.
$$

La semianchura es

$$
\boxed{
\Delta x_{\text{1/e}}=d.
}
$$

Multiplicando las dos semianchuras:

$$
\boxed{
\Delta x_{\text{1/e}}\Delta p_{\text{1/e}}=\hbar.
}
$$

### Paso 6. Gráficas de las distribuciones

La distribución de momento tiene forma gaussiana:

$$
|\Psi(k)|^2
=
\frac{d}{\sqrt{\pi}}e^{-d^2(k-k_0)^2}.
$$

Su centro se encuentra en $k_0$ y los puntos a $1/e$ están en

$$
k_0-\frac{1}{d},
\qquad
k_0+\frac{1}{d}.
$$

La distribución de posición también es gaussiana:

$$
|\psi(x)|^2
=
\frac{1}{\sqrt{\pi}d}e^{-x^2/d^2}.
$$

Su centro está en cero y los puntos a $1/e$ son

$$
-d,\qquad d.
$$

Si se representa la primera distribución en función de $k$, se obtiene una gaussiana centrada en $k_0$. Si se representa la segunda en función de $x$, se obtiene otra gaussiana centrada en cero.

El parámetro $d$ tiene efectos opuestos en ambas distribuciones:

- Al aumentar $d$, la distribución de posición se ensancha.
- Al aumentar $d$, la distribución de momento se estrecha.

Esta es una manifestación de la complementariedad entre posición y momento.

### Paso 7. Valores esperados de los observables

Para un observable $\hat O$, el valor esperado es

$$
\langle\hat O\rangle
=
\int_{-\infty}^{\infty}
\psi^*(x)\hat O\psi(x)\,dx.
$$

La incertidumbre estadística se define como

$$
\Delta O
=
\sqrt{
\langle\hat O^2\rangle
-
\langle\hat O\rangle^2
}.
$$

#### Valor esperado de posición

$$
\langle\hat x\rangle
=
\int_{-\infty}^{\infty}
x|\psi(x)|^2\,dx.
$$

Como $|\psi(x)|^2$ es par y $x$ es impar, el integrando es impar.

La integral sobre toda la recta es cero:

$$
\boxed{
\langle\hat x\rangle=0.
}
$$

#### Valor esperado de posición al cuadrado

$$
\langle\hat x^2\rangle
=
\int_{-\infty}^{\infty}
x^2|\psi(x)|^2\,dx.
$$

Sustituyendo:

$$
\langle\hat x^2\rangle
=
\frac{1}{\sqrt{\pi}d}
\int_{-\infty}^{\infty}
x^2e^{-x^2/d^2}\,dx.
$$

Utilizando la integral gaussiana con segundo momento:

$$
\int_{-\infty}^{\infty}
x^2e^{-x^2/d^2}\,dx
=
\frac{\sqrt{\pi}d^3}{2},
$$

obtenemos

$$
\boxed{
\langle\hat x^2\rangle=\frac{d^2}{2}.
}
$$

#### Valor esperado del momento

En representación de coordenadas:

$$
\hat p=-i\hbar\frac{\partial}{\partial x}.
$$

La derivada de la función de onda es

$$
\frac{d\psi}{dx}
=
\left(
-\frac{x}{d^2}+ik_0
\right)\psi.
$$

Por tanto,

$$
\hat p\psi
=
-i\hbar
\left(
-\frac{x}{d^2}+ik_0
\right)\psi.
$$

Es decir,

$$
\hat p\psi
=
\left(
\hbar k_0
+
i\hbar\frac{x}{d^2}
\right)\psi.
$$

Al calcular el valor esperado, el término proporcional a $x$ se anula por simetría:

$$
\boxed{
\langle\hat p\rangle=\hbar k_0.
}
$$

#### Valor esperado del momento al cuadrado

Podemos calcularlo aprovechando que

$$
\hat p^2=-\hbar^2\frac{d^2}{dx^2}.
$$

La segunda derivada es

$$
\frac{d^2\psi}{dx^2}
=
\left[
\frac{x^2}{d^4}
-\frac{1}{d^2}
-\frac{2ik_0x}{d^2}
-k_0^2
\right]\psi.
$$

Por tanto,

$$
\langle\hat p^2\rangle
=
-\hbar^2
\int\psi^*
\frac{d^2\psi}{dx^2}\,dx.
$$

Los términos impares se anulan. Utilizando

$$
\langle x^2\rangle=\frac{d^2}{2},
$$

resulta

$$
\boxed{
\langle\hat p^2\rangle
=
\hbar^2
\left(
k_0^2+\frac{1}{2d^2}
\right).
}
$$

### Paso 8. Incertidumbres estadísticas

Para la posición:

$$
\Delta x
=
\sqrt{
\langle\hat x^2\rangle
-
\langle\hat x\rangle^2
}.
$$

Sustituyendo:

$$
\Delta x
=
\sqrt{\frac{d^2}{2}}.
$$

Por tanto,

$$
\boxed{
\Delta x=\frac{d}{\sqrt 2}.
}
$$

Para el momento:

$$
\Delta p
=
\sqrt{
\langle\hat p^2\rangle
-
\langle\hat p\rangle^2
}.
$$

Sustituyendo:

$$
\Delta p
=
\sqrt{
\hbar^2
\left(k_0^2+\frac{1}{2d^2}\right)
-
\hbar^2k_0^2
}.
$$

Así:

$$
\boxed{
\Delta p=\frac{\hbar}{\sqrt 2d}.
}
$$

El producto es

$$
\boxed{
\Delta x\Delta p=\frac{\hbar}{2}.
}
$$

### Conclusión importante del ejercicio 3

El enunciado utiliza dos definiciones diferentes de anchura.

La primera es la semianchura de la distribución a $1/e$:

$$
\Delta x_{\text{1/e}}=d,
\qquad
\Delta p_{\text{1/e}}=\frac{\hbar}{d}.
$$

Esta definición produce

$$
\Delta x_{\text{1/e}}\Delta p_{\text{1/e}}=\hbar.
$$

La segunda es la incertidumbre estadística definida mediante la varianza:

$$
\Delta x_{\text{estadística}}
=
\sqrt{\langle x^2\rangle-\langle x\rangle^2},
$$

$$
\Delta p_{\text{estadística}}
=
\sqrt{\langle p^2\rangle-\langle p\rangle^2}.
$$

Los resultados son

$$
\Delta x_{\text{estadística}}=\frac{d}{\sqrt2},
$$

$$
\Delta p_{\text{estadística}}=\frac{\hbar}{\sqrt2d}.
$$

Por consiguiente,

$$
\boxed{
\Delta x_{\text{estadística}}
\Delta p_{\text{estadística}}
=
\frac{\hbar}{2}.
}
$$

No son iguales las dos definiciones de anchura.

La segunda es la incertidumbre estándar que aparece en el principio de incertidumbre de Heisenberg:

$$
\boxed{
\Delta x\Delta p\geq\frac{\hbar}{2}.
}
$$

El paquete gaussiano considerado alcanza exactamente el límite inferior.

---

# IV. POTENCIALES DISCONTINUOS: UNA DIMENSIÓN

# EJERCICIO 4

## Pozo de potencial infinito

Se tiene

$$
V(x)=
\begin{cases}
\infty, & x<-\frac a2,\\
0, & -\frac a2\leq x\leq\frac a2,\\
\infty, & x>\frac a2.
\end{cases}
$$

Este sistema es el pozo infinito unidimensional centrado en el origen.

### Conceptos necesarios

En la región interior, la partícula se comporta como una partícula libre.

Fuera de la región permitida, la energía potencial es infinita. La probabilidad de encontrar la partícula allí debe ser cero.

Por tanto,

$$
\psi(x)=0,
\qquad
|x|>\frac a2.
$$

Las paredes imponen condiciones de frontera:

$$
\boxed{
\psi\left(-\frac a2\right)=0,
\qquad
\psi\left(\frac a2\right)=0.
}
$$

Una precisión importante: en el pozo de potencial infinito no debe exigirse que la derivada de la función de onda sea continua en las paredes. La condición física es que la función de onda se anule en ellas. La derivada puede presentar un salto al pasar de la región interior a la exterior, debido al límite de potencial infinito.

### Paso 1. Ecuación de Schrödinger en la región interior

En la región II:

$$
V(x)=0.
$$

La ecuación de Schrödinger es

$$
-\frac{\hbar^2}{2m}\frac{d^2\psi_{II}}{dx^2}
=
E\psi_{II}.
$$

Reorganizamos:

$$
\frac{d^2\psi_{II}}{dx^2}
+
\frac{2mE}{\hbar^2}\psi_{II}=0.
$$

Definimos

$$
k^2=\frac{2mE}{\hbar^2}.
$$

La ecuación queda

$$
\psi_{II}''+k^2\psi_{II}=0.
$$

Su solución general es

$$
\psi_{II}(x)=A\sin(kx)+B\cos(kx).
$$

### Paso 2. Aplicación de las condiciones de frontera

Primera frontera:

$$
\psi_{II}\left(-\frac a2\right)=0.
$$

Entonces

$$
-A\sin\left(\frac{ka}{2}\right)
+
B\cos\left(\frac{ka}{2}\right)=0.
$$

Segunda frontera:

$$
\psi_{II}\left(\frac a2\right)=0.
$$

Por tanto,

$$
A\sin\left(\frac{ka}{2}\right)
+
B\cos\left(\frac{ka}{2}\right)=0.
$$

Sumando y restando ambas ecuaciones:

$$
2B\cos\left(\frac{ka}{2}\right)=0,
$$

$$
2A\sin\left(\frac{ka}{2}\right)=0.
$$

Para obtener soluciones no triviales hay dos posibilidades.

Primera posibilidad:

$$
B=0,
\qquad
\sin\left(\frac{ka}{2}\right)=0.
$$

Por tanto,

$$
\frac{ka}{2}=n\pi.
$$

Segunda posibilidad:

$$
A=0,
\qquad
\cos\left(\frac{ka}{2}\right)=0.
$$

Así:

$$
\frac{ka}{2}
=
\left(n+\frac12\right)\pi.
$$

Ambas familias se pueden reunir en una sola expresión:

$$
\boxed{
k_n=\frac{n\pi}{a},
\qquad n=1,2,3,\ldots
}
$$

### Paso 3. Valores propios de energía

Utilizando

$$
E=\frac{\hbar^2k^2}{2m},
$$

obtenemos

$$
\boxed{
E_n=\frac{\hbar^2\pi^2n^2}{2ma^2}.
}
$$

La energía está cuantizada.

### Paso 4. Funciones propias

Una expresión conveniente para las funciones propias es

$$
\boxed{
\psi_n(x)=
\begin{cases}
\sqrt{\frac2a}
\sin\left[
\frac{n\pi}{a}
\left(x+\frac a2\right)
\right],
&
-\frac a2\leq x\leq\frac a2,
\\[3mm]
0,
&
\text{fuera del pozo}.
\end{cases}
}
$$

La constante se obtiene imponiendo

$$
\int_{-a/2}^{a/2}|\psi_n(x)|^2\,dx=1.
$$

### Paso 5. Primeras tres funciones propias

Para el estado fundamental, $n=1$:

$$
\boxed{
\psi_1(x)=\sqrt{\frac2a}\cos\left(\frac{\pi x}{a}\right)
}
$$

dentro del pozo.

Para el segundo estado, $n=2$:

$$
\boxed{
\psi_2(x)=-\sqrt{\frac2a}\sin\left(\frac{2\pi x}{a}\right)
}
$$

Para el tercer estado, $n=3$:

$$
\boxed{
\psi_3(x)=-\sqrt{\frac2a}\cos\left(\frac{3\pi x}{a}\right)
}
$$

Los signos globales de las funciones propias son convencionales y no afectan las densidades de probabilidad.

Las energías correspondientes son

$$
E_1=\frac{\hbar^2\pi^2}{2ma^2},
$$

$$
E_2=4E_1,
$$

$$
E_3=9E_1.
$$

### Paso 6. Probabilidad de localizar la partícula

La densidad de probabilidad es

$$
\rho_n(x)=|\psi_n(x)|^2.
$$

En la región exterior:

$$
\rho_n(x)=0.
$$

En el interior:

$$
\rho_n(x)
=
\frac2a
\sin^2\left[
\frac{n\pi}{a}
\left(x+\frac a2\right)
\right].
$$

La partícula tiene probabilidad total uno de estar dentro del pozo.

Si $\Omega$ es una región dentro del pozo:

$$
P(\Omega)
=
\int_\Omega|\psi_n(x)|^2\,dx.
$$

### Paso 7. Nodos de las funciones propias

Los nodos son los puntos donde

$$
\psi_n(x)=0.
$$

Además de las dos paredes, la función propia del estado $n$ tiene $n-1$ nodos interiores.

Por tanto:

- Estado $n=1$: ningún nodo interior.
- Estado $n=2$: un nodo interior, en $x=0$.
- Estado $n=3$: dos nodos interiores, en $x=-a/6$ y $x=a/6$.

En general:

$$
x_j=-\frac a2+\frac{ja}{n},
\qquad
j=0,1,\ldots,n.
$$

Los extremos corresponden a las paredes y los demás son nodos interiores.

### Paso 8. Paridad

El potencial es simétrico:

$$
V(-x)=V(x).
$$

Por ello, las funciones propias pueden elegirse con paridad definida.

Para el pozo centrado:

$$
\boxed{
\psi_n(-x)=(-1)^{n+1}\psi_n(x).
}
$$

Por tanto:

- Si $n$ es impar, la función propia es par.
- Si $n$ es par, la función propia es impar.

En particular:

$$
\psi_1(-x)=\psi_1(x),
$$

$$
\psi_2(-x)=-\psi_2(x),
$$

$$
\psi_3(-x)=\psi_3(x).
$$

---

# EJERCICIO 5

## Barrera y pozo rectangular finitos

Se estudia la dispersión de una partícula que incide sobre un potencial rectangular.

La diferencia respecto al ejercicio 4 es que el potencial ahora es finito. Por eso la función de onda puede penetrar dentro de la región de potencial y, para ciertos valores de energía, atravesarla.

Supondremos una partícula que incide desde la izquierda y tiene energía $E>0$.

Definimos la anchura total de la región:

$$
L=2a.
$$

En las expresiones siguientes se utiliza el origen desplazado $y=x+a$, de modo que la región de potencial corresponde a $0\leq y\leq L$. El desplazamiento modifica algunas fases de las amplitudes, pero no las probabilidades de transmisión y reflexión.

## 5(a). Barrera repulsiva

$$
V(x)=
\begin{cases}
V_0, & -a\leq x\leq a,\\
0, & \text{fuera}.
\end{cases}
$$

### Paso 1. Soluciones fuera de la barrera

En las regiones exteriores:

$$
V=0.
$$

La ecuación de Schrödinger es

$$
-\frac{\hbar^2}{2m}\psi''=E\psi.
$$

Definimos

$$
\boxed{
k=\frac{\sqrt{2mE}}{\hbar}.
}
$$

La solución incidente desde la izquierda es

$$
\psi_I(y)=e^{iky}+re^{-iky}.
$$

El primer término es la onda incidente y el segundo representa la onda reflejada.

En la región III únicamente existe una onda transmitida:

$$
\psi_{III}(y)=te^{iky}.
$$

Los coeficientes $r$ y $t$ son amplitudes de reflexión y transmisión.

### Caso i. $E<V_0$

En el interior de la barrera:

$$
V=V_0.
$$

La ecuación es

$$
-\frac{\hbar^2}{2m}\psi_{II}''
+
V_0\psi_{II}
=
E\psi_{II}.
$$

Reordenando:

$$
\psi_{II}''
=
\frac{2m(V_0-E)}{\hbar^2}\psi_{II}.
$$

Definimos

$$
\boxed{
\kappa=
\frac{\sqrt{2m(V_0-E)}}{\hbar}.
}
$$

La solución interior es

$$
\boxed{
\psi_{II}(y)
=
Ae^{\kappa y}+Be^{-\kappa y}.
}
$$

Aunque la energía sea menor que la barrera, la función de onda no desaparece dentro de ella. Presenta una solución exponencial.

### Paso 2. Condiciones de empalme

Como el potencial es finito, la función de onda y su primera derivada son continuas.

En $y=0$:

$$
1+r=A+B,
$$

$$
ik(1-r)=\kappa(A-B).
$$

En $y=L$:

$$
Ae^{\kappa L}+Be^{-\kappa L}
=
te^{ikL},
$$

$$
\kappa
\left(
Ae^{\kappa L}-Be^{-\kappa L}
\right)
=
ikte^{ikL}.
$$

Estas cuatro ecuaciones permiten obtener $A$, $B$, $r$ y $t$.

### Paso 3. Coeficientes de transmisión y reflexión

El coeficiente de transmisión es

$$
T=\frac{j_{\mathrm{transmitida}}}
{j_{\mathrm{incidente}}}.
$$

Como el potencial tiene el mismo valor en las dos regiones exteriores, los números de onda exteriores coinciden y resulta

$$
T=|t|^2.
$$

Al resolver las condiciones de empalme se obtiene

$$
\boxed{
T=
\frac{1}{
1+
\frac{V_0^2}{4E(V_0-E)}
\sinh^2(\kappa L)
}
}
$$

Con $L=2a$:

$$
\boxed{
T=
\frac{1}{
1+
\frac{V_0^2}{4E(V_0-E)}
\sinh^2(2\kappa a)
}
}
$$

El coeficiente de reflexión es

$$
\boxed{
R=1-T.
}
$$

La conservación de la corriente de probabilidad exige

$$
R+T=1.
$$

### Interpretación física

Aunque $E<V_0$, existe una probabilidad distinta de cero de que la partícula atraviese la barrera.

Este fenómeno se denomina efecto túnel.

La transmisión disminuye cuando aumenta la anchura de la barrera o cuando aumenta la diferencia entre la energía potencial y la energía de la partícula.

Para una barrera muy ancha:

$$
\kappa L\gg1,
$$

la función $\sinh(\kappa L)$ crece exponencialmente y la transmisión se hace muy pequeña.

---

### Caso ii. $E>V_0$

Ahora la energía de la partícula es superior a la altura de la barrera.

En el interior:

$$
E-V_0>0.
$$

La ecuación de Schrödinger queda

$$
\psi_{II}''
+
\frac{2m(E-V_0)}{\hbar^2}\psi_{II}=0.
$$

Definimos

$$
\boxed{
q=\frac{\sqrt{2m(E-V_0)}}{\hbar}.
}
$$

La solución interior es

$$
\boxed{
\psi_{II}(y)=Ae^{iqy}+Be^{-iqy}.
}
$$

Las condiciones de empalme son las mismas que en el caso anterior, sustituyendo $\kappa$ por $iq$.

El resultado para la transmisión es

$$
\boxed{
T=
\frac{1}{
1+
\frac{V_0^2}{4E(E-V_0)}
\sin^2(qL)
}
}
$$

o, utilizando $L=2a$:

$$
\boxed{
T=
\frac{1}{
1+
\frac{V_0^2}{4E(E-V_0)}
\sin^2(2qa)
}
}
$$

El coeficiente de reflexión es

$$
\boxed{
R=1-T.
}
$$

### Resonancias de transmisión

Cuando

$$
\sin(qL)=0,
$$

se obtiene

$$
qL=n\pi.
$$

Para esos valores:

$$
\boxed{
T=1,
\qquad
R=0.
}
$$

La partícula atraviesa completamente la barrera aunque el potencial sea distinto de cero dentro de ella.

Esto ocurre por interferencia constructiva de las ondas que se propagan dentro de la región de potencial.

### ¿Cuál es la probabilidad de localizar la partícula en las diferentes regiones?

Las densidades de probabilidad son:

Región I:

$$
|\psi_I(y)|^2
=
|e^{iky}+re^{-iky}|^2.
$$

Región II:

$$
|\psi_{II}(y)|^2
=
|Ae^{iqy}+Be^{-iqy}|^2
$$

para $E>V_0$, y

$$
|\psi_{II}(y)|^2
=
|Ae^{\kappa y}+Be^{-\kappa y}|^2
$$

para $E<V_0$.

Región III:

$$
|\psi_{III}(y)|^2=|t|^2=T.
$$

En estados de dispersión las ondas incidentes se extienden sobre regiones infinitas y no están normalizadas a uno en toda la recta.

Por tanto, $R$ y $T$ representan probabilidades asociadas a los flujos incidentes, reflejados y transmitidos, no probabilidades obtenidas integrando directamente la densidad sobre semirrectas infinitas.

---

## 5(b). Pozo rectangular atractivo

Ahora el potencial es

$$
V(x)=
\begin{cases}
-V_0, & -a\leq x\leq a,\\
0, & \text{fuera}.
\end{cases}
$$

Se considera nuevamente una partícula que incide desde la izquierda con $E>0$.

### Paso 1. Solución fuera del pozo

Las regiones exteriores no cambian:

$$
\psi_I=e^{iky}+re^{-iky},
$$

$$
\psi_{III}=te^{iky},
$$

con

$$
k=\frac{\sqrt{2mE}}{\hbar}.
$$

### Paso 2. Solución dentro del pozo

Dentro:

$$
V=-V_0.
$$

La ecuación de Schrödinger es

$$
-\frac{\hbar^2}{2m}\psi_{II}''
-
V_0\psi_{II}
=
E\psi_{II}.
$$

Reordenando:

$$
\psi_{II}''
+
\frac{2m(E+V_0)}{\hbar^2}
\psi_{II}=0.
$$

Definimos

$$
\boxed{
q=\frac{\sqrt{2m(E+V_0)}}{\hbar}.
}
$$

La solución es

$$
\psi_{II}=Ae^{iqy}+Be^{-iqy}.
$$

### Paso 3. Condiciones de empalme

En las dos fronteras:

$$
\psi_I(0)=\psi_{II}(0),
$$

$$
\psi_I'(0)=\psi_{II}'(0),
$$

$$
\psi_{II}(L)=\psi_{III}(L),
$$

$$
\psi_{II}'(L)=\psi_{III}'(L).
$$

Al resolver estas ecuaciones:

$$
\boxed{
T=
\frac{1}{
1+
\frac{V_0^2}{4E(E+V_0)}
\sin^2(qL)
}
}
$$

y

$$
\boxed{
R=1-T.
}
$$

### Paso 4. ¿Por qué se anula el coeficiente de reflexión para ciertas energías?

Si

$$
qL=n\pi,
$$

entonces

$$
\sin(qL)=0.
$$

Por tanto,

$$
T=1,
\qquad
R=0.
$$

La partícula no sufre reflexión.

La explicación cualitativa es que la onda que se propaga dentro del pozo puede reflejarse parcialmente en ambas fronteras. Las distintas contribuciones reflejadas interfieren entre sí.

Cuando se cumple la condición de resonancia, la interferencia elimina la onda reflejada total y produce transmisión completa.

La condición también puede escribirse como

$$
\boxed{
\sqrt{2m(E+V_0)}\frac{L}{\hbar}=n\pi.
}
$$

Esto equivale a que dentro del pozo quepa un número entero de semilongitudes de onda.

---

# EJERCICIO 6

## Funciones de distribución de posición y momento en el pozo infinito

Se considera el mismo pozo del ejercicio 4:

$$
V(x)=
\begin{cases}
0, & -\frac a2\leq x\leq\frac a2,\\
\infty, & \text{fuera}.
\end{cases}
$$

Se estudiarán el primer y segundo estado estacionario.

Las funciones propias normalizadas son

$$
\psi_n(x)=
\sqrt{\frac2a}
\sin\left[
\frac{n\pi}{a}
\left(x+\frac a2\right)
\right].
$$

Sus energías son

$$
E_n=\frac{\hbar^2\pi^2n^2}{2ma^2}.
$$

## 6(a). Distribución de posición y momento

### Primer estado estacionario

Para $n=1$:

$$
\psi_1(x)
=
\sqrt{\frac2a}
\cos\left(\frac{\pi x}{a}\right).
$$

La densidad de probabilidad de posición es

$$
\boxed{
|\psi_1(x)|^2
=
\frac2a
\cos^2\left(\frac{\pi x}{a}\right)
}
$$

dentro del pozo, y cero fuera.

Tiene un máximo en $x=0$ y se anula en las paredes.

La distribución de momento se obtiene mediante la transformada de Fourier:

$$
\phi_1(p)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-a/2}^{a/2}
\psi_1(x)e^{-ipx/\hbar}\,dx.
$$

Definimos

$$
k=\frac p\hbar,
\qquad
q_1=\frac{\pi}{a}.
$$

Utilizando la integral de la función coseno:

$$
\boxed{
\phi_1(p)
=
\frac{\sqrt{2/a}}{\sqrt{2\pi\hbar}}
\left[
\frac{\sin[(k-q_1)a/2]}{k-q_1}
+
\frac{\sin[(k+q_1)a/2]}{k+q_1}
\right].
}
$$

La densidad de probabilidad es

$$
\boxed{
\rho_1(p)=|\phi_1(p)|^2.
}
$$

Como el estado fundamental tiene paridad par, su distribución de momento también es par:

$$
\rho_1(-p)=\rho_1(p).
$$

Además, presenta un máximo central en $p=0$.

### Segundo estado estacionario

Para $n=2$, podemos escoger la función propia equivalente

$$
\psi_2(x)
=
\sqrt{\frac2a}
\sin\left(\frac{2\pi x}{a}\right).
$$

Su densidad de posición es

$$
\boxed{
|\psi_2(x)|^2
=
\frac2a
\sin^2\left(\frac{2\pi x}{a}\right).
}
$$

Tiene nodos en

$$
x=-\frac a2,\qquad x=0,\qquad x=\frac a2.
$$

La función es impar, pero su densidad es par.

Para la representación de momento:

$$
\phi_2(p)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-a/2}^{a/2}
\psi_2(x)e^{-ikx}\,dx.
$$

Tomando

$$
q_2=\frac{2\pi}{a},
$$

la integral da

$$
\boxed{
\phi_2(p)
=
\frac{-i\sqrt{2/a}}{\sqrt{2\pi\hbar}}
\left[
\frac{\sin[(k-q_2)a/2]}{k-q_2}
-
\frac{\sin[(k+q_2)a/2]}{k+q_2}
\right].
}
$$

El factor de fase $-i$ depende de la convención y no modifica la densidad.

La distribución es

$$
\boxed{
\rho_2(p)=|\phi_2(p)|^2.
}
$$

Debido a que $\psi_2$ es impar, su transformada tiene una propiedad de paridad distinta de la del primer estado. En particular,

$$
\boxed{
\phi_2(0)=0.
}
$$

Por tanto,

$$
\rho_2(0)=0.
$$

### Comparación de las distribuciones

Estado fundamental:

- La densidad de posición presenta un máximo central.
- La distribución de momento también presenta un máximo central.
- La función de onda es par.

Segundo estado:

- La densidad de posición tiene dos máximos simétricos.
- La distribución de momento se anula en $p=0$.
- La función de onda es impar.

---

## 6(b). Valores esperados de posición y momento

El potencial está centrado en el origen. Además, los estados propios tienen paridad definida.

### Valor esperado de posición

Para ambos estados:

$$
\langle x\rangle_n
=
\int_{-a/2}^{a/2}x|\psi_n(x)|^2\,dx.
$$

La función $|\psi_n(x)|^2$ es par, mientras que $x$ es impar.

Por tanto,

$$
\boxed{
\langle x\rangle_n=0.
}
$$

### Valor esperado de momento

El valor esperado es

$$
\langle p\rangle_n
=
\int\psi_n^*(x)
\left(-i\hbar\frac{d}{dx}\right)
\psi_n(x)\,dx.
$$

Como las funciones propias son reales y se anulan en los extremos, el valor esperado resulta cero:

$$
\boxed{
\langle p\rangle_n=0.
}
$$

### Interpretación

El valor esperado de posición representa el promedio estadístico de los resultados de muchas mediciones de posición sobre sistemas preparados en el mismo estado.

El valor esperado de momento representa el promedio estadístico de los resultados de muchas mediciones de momento.

No significan necesariamente que la partícula se encuentre físicamente en esa posición ni que tenga exactamente ese momento en cada medición.

---

## 6(c). Incertidumbres del primer estado

Para la posición:

$$
\Delta x
=
\sqrt{\langle x^2\rangle-\langle x\rangle^2}.
$$

Como $\langle x\rangle=0$:

$$
\Delta x=\sqrt{\langle x^2\rangle}.
$$

Para una función propia del pozo infinito centrado:

$$
\boxed{
\langle x^2\rangle_n
=
a^2
\left(
\frac1{12}
-
\frac{1}{2n^2\pi^2}
\right).
}
$$

Por tanto,

$$
\Delta x_n
=
a
\sqrt{
\frac1{12}
-
\frac{1}{2n^2\pi^2}
}.
$$

Para el primer estado:

$$
\boxed{
\Delta x_1
=
a\sqrt{
\frac1{12}-\frac1{2\pi^2}
}.
}
$$

Para el momento, usamos el resultado

$$
\langle p^2\rangle_n
=
2mE_n.
$$

Entonces

$$
\langle p^2\rangle_n
=
\frac{\hbar^2n^2\pi^2}{a^2}.
$$

Como $\langle p\rangle=0$:

$$
\Delta p_n=\sqrt{\langle p^2\rangle_n}.
$$

Por tanto,

$$
\boxed{
\Delta p_n=\frac{n\pi\hbar}{a}.
}
$$

En el primer estado:

$$
\boxed{
\Delta p_1=\frac{\pi\hbar}{a}.
}
$$

El producto es

$$
\Delta x_1\Delta p_1
=
\pi\hbar
\sqrt{
\frac1{12}-\frac1{2\pi^2}
}.
$$

Simplificando:

$$
\boxed{
\Delta x_1\Delta p_1
=
\hbar
\sqrt{
\frac{\pi^2}{12}-\frac12
}.
}
$$

Numéricamente es aproximadamente

$$
\Delta x_1\Delta p_1\approx0.568\hbar.
$$

Por tanto:

$$
\boxed{
\Delta x_1\Delta p_1>\frac{\hbar}{2}.
}
$$

Se satisface el principio de incertidumbre.

---

## 6(d). Incertidumbres del segundo estado

Para $n=2$:

$$
\langle x\rangle_2=0,
\qquad
\langle p\rangle_2=0.
$$

La incertidumbre de posición es

$$
\boxed{
\Delta x_2
=
a\sqrt{
\frac1{12}-\frac1{8\pi^2}
}.
}
$$

La incertidumbre de momento es

$$
\boxed{
\Delta p_2=\frac{2\pi\hbar}{a}.
}
$$

El producto es

$$
\Delta x_2\Delta p_2
=
2\pi\hbar
\sqrt{
\frac1{12}-\frac1{8\pi^2}
}.
$$

Así:

$$
\boxed{
\Delta x_2\Delta p_2
=
\hbar
\sqrt{
\frac{\pi^2}{3}-\frac12
}.
}
$$

Numéricamente:

$$
\Delta x_2\Delta p_2\approx1.67\hbar.
$$

También se cumple

$$
\Delta x_2\Delta p_2>\frac{\hbar}{2}.
$$

### Interpretación comparativa

El segundo estado presenta una distribución con mayor estructura espacial, mayor energía y mayor incertidumbre de momento.

La posición sigue estando confinada al mismo intervalo, pero el incremento de la energía eleva el valor de $\Delta p$.

---

# EJERCICIO 7

## Escape de un electrón desde la superficie de un metal

El potencial es

$$
V(x)=
\begin{cases}
-V_0, & x<0,\\
0, & x>0.
\end{cases}
$$

La región $x<0$ corresponde al interior del metal y $x>0$ al exterior.

El electrón se aproxima desde el interior con momento

$$
p=\hbar k
$$

en dirección positiva.

### Paso 1. Energía total del electrón

En el interior, la energía cinética es

$$
K_{\mathrm{int}}=\frac{\hbar^2k^2}{2m}.
$$

Como el potencial es $-V_0$, la energía total es

$$
\boxed{
E=\frac{\hbar^2k^2}{2m}-V_0.
}
$$

La energía total debe conservarse al atravesar la superficie.

### Paso 2. Condición para que exista una onda transmitida

Fuera del metal, el potencial es cero.

Por tanto, la energía cinética exterior debe ser

$$
E=\frac{\hbar^2q^2}{2m}.
$$

Entonces

$$
q^2=\frac{2mE}{\hbar^2}.
$$

Sustituyendo la energía total:

$$
q^2
=
k^2-\frac{2mV_0}{\hbar^2}.
$$

Así:

$$
\boxed{
q=
\sqrt{
k^2-\frac{2mV_0}{\hbar^2}
}.
}
$$

Para que $q$ sea real se requiere

$$
\boxed{
k^2>\frac{2mV_0}{\hbar^2}.
}
$$

Equivalente a

$$
E>0.
$$

Si la energía total es menor o igual a cero, la región exterior no admite una onda propagante con flujo transmitido y el electrón no puede escapar como partícula libre en este modelo.

### Paso 3. Funciones de onda

En el interior:

$$
\psi_I(x)=e^{ikx}+re^{-ikx}.
$$

En el exterior:

$$
\psi_{II}(x)=te^{iqx}.
$$

### Paso 4. Condiciones de empalme

En $x=0$:

$$
1+r=t.
$$

Para las derivadas:

$$
ik(1-r)=iqt.
$$

Dividiendo entre $i$:

$$
k(1-r)=qt.
$$

Utilizamos

$$
t=1+r.
$$

Entonces:

$$
k(1-r)=q(1+r).
$$

Despejando:

$$
k-kr=q+qr,
$$

$$
k-q=r(k+q).
$$

Por tanto:

$$
\boxed{
r=\frac{k-q}{k+q}.
}
$$

La amplitud de transmisión es

$$
t=1+r.
$$

Así:

$$
\boxed{
t=\frac{2k}{k+q}.
}
$$

### Paso 5. Probabilidad de escape

El coeficiente de transmisión debe tener en cuenta que las velocidades de las ondas incidente y transmitida son diferentes.

En particular:

$$
T=\frac{q}{k}|t|^2.
$$

Sustituyendo:

$$
T=
\frac{q}{k}
\left(\frac{2k}{k+q}\right)^2.
$$

Finalmente:

$$
\boxed{
T=\frac{4kq}{(k+q)^2}.
}
$$

La probabilidad de reflexión es

$$
\boxed{
R=
\left(\frac{k-q}{k+q}\right)^2.
}
$$

Se verifica que

$$
R+T=1.
$$

Sustituyendo $q$:

$$
\boxed{
T=
\frac{
4k\sqrt{k^2-\frac{2mV_0}{\hbar^2}}
}{
\left(
k+\sqrt{k^2-\frac{2mV_0}{\hbar^2}}
\right)^2
}.
}
$$

Este es el resultado del modelo de superficie metálica.

La probabilidad de escape depende de la energía del electrón con respecto al nivel exterior. No basta con que el electrón tenga momento no nulo dentro del metal: también debe tener energía total suficiente para propagarse fuera.

---

# EJERCICIO 8

## Potencial delta de Dirac

Se tiene

$$
V(x)=c\delta(x).
$$

La delta de Dirac satisface

$$
\int_{-\infty}^{\infty}
f(x)\delta(x)\,dx=f(0).
$$

El parámetro $c$ determina si el potencial es atractivo o repulsivo:

- $c>0$: potencial repulsivo.
- $c<0$: potencial atractivo.

La ecuación de Schrödinger es

$$
-\frac{\hbar^2}{2m}\psi''(x)
+
c\delta(x)\psi(x)
=
E\psi(x).
$$

## 8(a). Solución del problema de valores propios

### Paso 1. Ecuación fuera del origen

Para $x\neq0$:

$$
\delta(x)=0.
$$

Por tanto,

$$
-\frac{\hbar^2}{2m}\psi''(x)=E\psi(x).
$$

La función de onda satisface la ecuación de una partícula libre a cada lado del origen.

Para energías positivas:

$$
E=\frac{\hbar^2k^2}{2m}.
$$

### Paso 2. Continuidad de la función de onda

Para una delta de Dirac ideal, la función de onda es continua:

$$
\boxed{
\psi(0^-)=\psi(0^+).
}
$$

Sin embargo, su derivada no es continua.

### Paso 3. Salto de la derivada

Integramos la ecuación de Schrödinger entre $-\epsilon$ y $+\epsilon$:

$$
-\frac{\hbar^2}{2m}
\int_{-\epsilon}^{+\epsilon}\psi''(x)\,dx
+
c\int_{-\epsilon}^{+\epsilon}
\delta(x)\psi(x)\,dx
=
E\int_{-\epsilon}^{+\epsilon}\psi(x)\,dx.
$$

En el límite $\epsilon\to0$, el último término desaparece.

El primer término produce

$$
-\frac{\hbar^2}{2m}
\left[
\psi'(0^+)-\psi'(0^-)
\right].
$$

El segundo produce

$$
c\psi(0).
$$

Así:

$$
-\frac{\hbar^2}{2m}
\left[
\psi'(0^+)-\psi'(0^-)
\right]
+
c\psi(0)=0.
$$

Finalmente:

$$
\boxed{
\psi'(0^+)-\psi'(0^-)
=
\frac{2mc}{\hbar^2}\psi(0).
}
$$

Esta es la condición de salto característica del potencial delta.

### Paso 4. Estados de dispersión

Consideramos una partícula que incide desde la izquierda.

Para $x<0$:

$$
\psi_I(x)=e^{ikx}+re^{-ikx}.
$$

Para $x>0$:

$$
\psi_{II}(x)=te^{ikx}.
$$

Continuidad en el origen:

$$
1+r=t.
$$

Derivadas:

$$
\psi_I'(0)=ik(1-r),
$$

$$
\psi_{II}'(0)=ikt.
$$

La condición de salto proporciona

$$
ikt-ik(1-r)
=
\frac{2mc}{\hbar^2}t.
$$

Usando $t=1+r$:

$$
2ikr=\frac{2mc}{\hbar^2}(1+r).
$$

Definimos

$$
\lambda=\frac{2mc}{\hbar^2}.
$$

Entonces

$$
2ikr=\lambda(1+r).
$$

Despejando:

$$
\boxed{
r=\frac{\lambda}{2ik-\lambda}.
}
$$

La amplitud de transmisión es

$$
t=1+r.
$$

Por tanto,

$$
\boxed{
t=\frac{2ik}{2ik-\lambda}.
}
$$

### Paso 5. Coeficientes de reflexión y transmisión

El coeficiente de reflexión es

$$
R=|r|^2.
$$

Así:

$$
\boxed{
R=
\frac{\lambda^2}{4k^2+\lambda^2}.
}
$$

El coeficiente de transmisión es

$$
T=|t|^2.
$$

Por tanto:

$$
\boxed{
T=
\frac{4k^2}{4k^2+\lambda^2}.
}
$$

Utilizando

$$
\lambda=\frac{2mc}{\hbar^2},
$$

obtenemos

$$
\boxed{
T=
\frac{1}{
1+\left(\frac{mc}{\hbar^2k}\right)^2
}
}
$$

y

$$
\boxed{
R=
\frac{
\left(\frac{mc}{\hbar^2k}\right)^2
}{
1+\left(\frac{mc}{\hbar^2k}\right)^2
}.
}
$$

Se verifica

$$
R+T=1.
$$

El resultado para la dispersión es válido tanto para $c>0$ como para $c<0$.

---

## 8(b). Estado base para el potencial atractivo

Ahora

$$
c<0.
$$

El potencial es atractivo y puede admitir un estado ligado.

Los estados ligados deben tener energía negativa:

$$
E<0.
$$

Definimos

$$
E=-\frac{\hbar^2\kappa^2}{2m},
\qquad \kappa>0.
$$

### Paso 1. Solución fuera del origen

Para $x\neq0$:

$$
-\frac{\hbar^2}{2m}\psi''=E\psi.
$$

Sustituyendo la energía:

$$
\psi''=\kappa^2\psi.
$$

La solución que permanece acotada cuando $x\to\pm\infty$ es

$$
\psi(x)=
\begin{cases}
Ae^{\kappa x}, & x<0,\\
Be^{-\kappa x}, & x>0.
\end{cases}
$$

### Paso 2. Continuidad

En el origen:

$$
A=B.
$$

Por tanto, podemos escribir

$$
\psi(x)=Ce^{-\kappa|x|}.
$$

### Paso 3. Condición de salto

La derivada por la derecha es

$$
\psi'(0^+)=-\kappa C.
$$

La derivada por la izquierda es

$$
\psi'(0^-)=\kappa C.
$$

Entonces:

$$
\psi'(0^+)-\psi'(0^-)
=
-2\kappa C.
$$

Aplicando la condición de salto:

$$
-2\kappa C
=
\frac{2mc}{\hbar^2}C.
$$

Para una solución no nula:

$$
-2\kappa=\frac{2mc}{\hbar^2}.
$$

Así:

$$
\boxed{
\kappa=-\frac{mc}{\hbar^2}.
}
$$

Como $c<0$, se cumple $\kappa>0$.

### Paso 4. Energía del estado ligado

Sustituimos en

$$
E=-\frac{\hbar^2\kappa^2}{2m}.
$$

Obtenemos

$$
\boxed{
E_0=-\frac{mc^2}{2\hbar^2}.
}
$$

Es el único estado ligado del potencial delta atractivo en una dimensión.

### Paso 5. Normalización

La función de onda es

$$
\psi_0(x)=Ce^{-\kappa|x|}.
$$

Imponemos

$$
\int_{-\infty}^{\infty}|\psi_0(x)|^2\,dx=1.
$$

Por simetría:

$$
2C^2\int_0^\infty e^{-2\kappa x}\,dx=1.
$$

La integral vale

$$
\frac{1}{2\kappa}.
$$

Entonces

$$
2C^2\frac{1}{2\kappa}=1.
$$

Así:

$$
C^2=\kappa.
$$

Por tanto:

$$
\boxed{
\psi_0(x)=\sqrt{\kappa}e^{-\kappa|x|}
}
$$

con

$$
\boxed{
\kappa=\frac{m|c|}{\hbar^2}.
}
$$

La energía es negativa y la función de onda decae exponencialmente a ambos lados del origen.

---

# V. POTENCIAL CONTINUO: UNA DIMENSIÓN

# EJERCICIO 9

## Partícula sometida a un potencial lineal

Se considera

$$
V(x)=Kx,
\qquad K>0.
$$

Este problema es relevante porque su solución se expresa mediante las funciones de Airy.

La energía potencial crece cuando aumenta $x$ y disminuye indefinidamente cuando $x\to-\infty$.

No existen estados ligados normalizables en toda la recta: las soluciones de energía pertenecen al espectro continuo.

## 9(a). Solución en representación de momento

### Paso 1. Hamiltoniano

$$
\hat H=\frac{\hat p^2}{2m}+K\hat x.
$$

En representación de momento:

$$
\hat p=p,
$$

$$
\hat x=i\hbar\frac{\partial}{\partial p}.
$$

Por tanto:

$$
\boxed{
\hat H=
\frac{p^2}{2m}
+
i\hbar K\frac{\partial}{\partial p}.
}
$$

### Paso 2. Ecuación de valores propios

La ecuación es

$$
\left[
\frac{p^2}{2m}
+
i\hbar K\frac{\partial}{\partial p}
\right]\phi_E(p)
=
E\phi_E(p).
$$

Despejando la derivada:

$$
i\hbar K\frac{d\phi_E}{dp}
=
\left(
E-\frac{p^2}{2m}
\right)\phi_E.
$$

Dividiendo:

$$
\frac{1}{\phi_E}\frac{d\phi_E}{dp}
=
\frac{1}{i\hbar K}
\left(
E-\frac{p^2}{2m}
\right).
$$

Como

$$
\frac1i=-i,
$$

tenemos

$$
\frac{d\ln\phi_E}{dp}
=
\frac{i}{\hbar K}
\left(
\frac{p^2}{2m}-E
\right).
$$

### Paso 3. Integración

Integramos respecto a $p$:

$$
\ln\phi_E(p)
=
\frac{i}{\hbar K}
\left(
\frac{p^3}{6m}-Ep
\right)
+C.
$$

Por tanto:

$$
\boxed{
\phi_E(p)
=
C_E
\exp\left[
\frac{i}{\hbar K}
\left(
\frac{p^3}{6m}-Ep
\right)
\right].
}
$$

Esta es la solución en representación de momento.

### Paso 4. Transformación a coordenadas

La transformación de Fourier es

$$
\psi_E(x)
=
\frac{1}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
e^{ipx/\hbar}\phi_E(p)\,dp.
$$

Sustituyendo:

$$
\psi_E(x)
=
\frac{C_E}{\sqrt{2\pi\hbar}}
\int
\exp\left\{
\frac{i}{\hbar}
\left[
\frac{p^3}{6mK}
+
\left(x-\frac EK\right)p
\right]
\right\}dp.
$$

Introducimos el parámetro

$$
\boxed{
a=\left(\frac{2mK}{\hbar^2}\right)^{1/3}.
}
$$

Realizamos el cambio de variable

$$
p=\hbar at.
$$

Entonces:

$$
dp=\hbar a\,dt.
$$

Además:

$$
\frac{p^3}{6mK\hbar}
=
\frac{t^3}{3}.
$$

El término lineal se convierte en

$$
\frac{1}{\hbar}
\left(x-\frac EK\right)p
=
a\left(x-\frac EK\right)t.
$$

Por consiguiente:

$$
\psi_E(x)
=
\frac{C_E\hbar a}{\sqrt{2\pi\hbar}}
\int_{-\infty}^{\infty}
e^{i[t^3/3+zt]}\,dt,
$$

donde

$$
z=a\left(x-\frac EK\right).
$$

### Paso 5. Función de Airy

La función de Airy de primera especie se puede definir mediante

$$
\boxed{
Ai(z)
=
\frac1{2\pi}
\int_{-\infty}^{\infty}
e^{i(t^3/3+zt)}\,dt.
}
$$

Por tanto:

$$
\int_{-\infty}^{\infty}
e^{i(t^3/3+zt)}\,dt
=
2\pi Ai(z).
$$

Sustituyendo:

$$
\psi_E(x)
=
C_Ea\sqrt{2\pi\hbar}
Ai\left[
a\left(x-\frac EK\right)
\right].
$$

### Paso 6. Elección de la normalización

Para utilizar estados normalizados a delta de Dirac en energía, escogemos

$$
C_E=\frac1{\sqrt{2\pi\hbar K}}.
$$

Se obtiene

$$
\boxed{
\psi_E(x)
=
\frac{a}{\sqrt K}
Ai\left[
a\left(x-\frac EK\right)
\right].
}
$$

Este es precisamente el resultado solicitado.

### Comprobación directa

La ecuación de Schrödinger en coordenadas es

$$
-\frac{\hbar^2}{2m}\psi''(x)+Kx\psi(x)=E\psi(x).
$$

Reorganizando:

$$
\psi''(x)
=
\frac{2mK}{\hbar^2}
\left(x-\frac EK\right)\psi(x).
$$

Como

$$
a^3=\frac{2mK}{\hbar^2},
$$

y definimos

$$
z=a\left(x-\frac EK\right),
$$

entonces

$$
\frac{d^2\psi}{dx^2}
=
a^2\frac{d^2\psi}{dz^2}.
$$

La ecuación se convierte en

$$
\frac{d^2\psi}{dz^2}-z\psi=0.
$$

Esta es la ecuación de Airy.

Sus dos soluciones independientes son

$$
Ai(z),
\qquad Bi(z).
$$

La solución solicitada utiliza $Ai(z)$.

La función $Bi(z)$ crece exponencialmente cuando $z\to+\infty$, mientras que $Ai(z)$ decae en esa dirección. La elección de $Ai$ corresponde al comportamiento físicamente apropiado cuando se requiere una solución que no diverja hacia $x\to+\infty$.

---

## 9(b). Relación de completez

La completez expresa que el conjunto de estados propios de energía permite reconstruir cualquier función del espacio de Hilbert apropiado.

En representación de coordenadas:

$$
\boxed{
\int_{-\infty}^{\infty}
\psi_E(x)\psi_E^*(x')\,dE
=
\delta(x-x').
}
$$

Para este problema:

$$
\psi_E(x)
=
\frac{a}{\sqrt K}
Ai\left[
a\left(x-\frac EK\right)
\right].
$$

Sustituyendo:

$$
\int_{-\infty}^{\infty}
\frac{a^2}{K}
Ai\left[
a\left(x-\frac EK\right)
\right]
Ai\left[
a\left(x'-\frac EK\right)
\right]dE
=
\delta(x-x').
$$

Hacemos el cambio de variable

$$
u=-\frac{aE}{K}.
$$

Entonces:

$$
dE=-\frac Ka\,du.
$$

Los argumentos de las funciones Airy son

$$
ax+u,
\qquad
ax'+u.
$$

Así, la integral queda

$$
a
\int_{-\infty}^{\infty}
Ai(ax+u)Ai(ax'+u)\,du.
$$

Se utiliza la identidad de completez de Airy:

$$
\boxed{
\int_{-\infty}^{\infty}
Ai(u+s)Ai(u+t)\,du
=
\delta(s-t).
}
$$

Tomando

$$
s=ax,
\qquad t=ax',
$$

obtenemos

$$
a\delta(ax-ax').
$$

Utilizando la propiedad de escalamiento de la delta:

$$
\delta(a(x-x'))=\frac1a\delta(x-x'),
$$

para $a>0$, finalmente:

$$
a\frac1a\delta(x-x')=\delta(x-x').
$$

Por tanto:

$$
\boxed{
\int_{-\infty}^{\infty}
\psi_E(x)\psi_E^*(x')\,dE
=
\delta(x-x').
}
$$

Queda demostrada la relación de completez.

---

# VI. POTENCIALES DISCONTINUOS: DOS DIMENSIONES

# EJERCICIO 10

## Partícula en una caja cuadrada bidimensional

Se considera

$$
V(x_1,x_2)=V(x_1)+V(x_2),
$$

con

$$
V(x_i)=
\begin{cases}
0, & -\frac a2\leq x_i\leq\frac a2,\\
\infty, & \text{fuera}.
\end{cases}
$$

La partícula está confinada a una región cuadrada de lado $a$.

### Concepto: separación de variables

El hamiltoniano es

$$
\hat H
=
-\frac{\hbar^2}{2m}
\left(
\frac{\partial^2}{\partial x_1^2}
+
\frac{\partial^2}{\partial x_2^2}
\right)
+
V(x_1)+V(x_2).
$$

Como el potencial es separable, buscamos soluciones de la forma

$$
\psi(x_1,x_2)
=
X(x_1)Y(x_2).
$$

Esto permite transformar una ecuación diferencial bidimensional en dos ecuaciones unidimensionales.

## 10(a). Valores propios de energía

### Paso 1. Ecuación de Schrödinger

En el interior de la caja:

$$
-\frac{\hbar^2}{2m}
\left(
\frac{\partial^2\psi}{\partial x_1^2}
+
\frac{\partial^2\psi}{\partial x_2^2}
\right)
=
E\psi.
$$

Sustituimos

$$
\psi=X(x_1)Y(x_2).
$$

Entonces:

$$
-\frac{\hbar^2}{2m}
\left(
Y\frac{d^2X}{dx_1^2}
+
X\frac{d^2Y}{dx_2^2}
\right)
=
EXY.
$$

Dividimos por $XY$:

$$
-\frac{\hbar^2}{2m}
\left[
\frac1X\frac{d^2X}{dx_1^2}
+
\frac1Y\frac{d^2Y}{dx_2^2}
\right]
=
E.
$$

Cada término depende de una variable distinta. Por tanto, ambos deben ser constantes.

Introducimos las energías de separación:

$$
E=E_1+E_2.
$$

### Paso 2. Ecuaciones unidimensionales

Para $x_1$:

$$
-\frac{\hbar^2}{2m}\frac{d^2X}{dx_1^2}
=
E_1X.
$$

Para $x_2$:

$$
-\frac{\hbar^2}{2m}\frac{d^2Y}{dx_2^2}
=
E_2Y.
$$

Son exactamente los problemas del pozo infinito unidimensional del ejercicio 4.

Por tanto:

$$
X_{n_1}(x_1)
=
\sqrt{\frac2a}
\sin\left[
\frac{n_1\pi}{a}
\left(x_1+\frac a2\right)
\right],
$$

$$
Y_{n_2}(x_2)
=
\sqrt{\frac2a}
\sin\left[
\frac{n_2\pi}{a}
\left(x_2+\frac a2\right)
\right].
$$

### Paso 3. Funciones propias bidimensionales

Multiplicamos las soluciones:

$$
\boxed{
\psi_{n_1,n_2}(x_1,x_2)
=
\frac2a
\sin\left[
\frac{n_1\pi}{a}
\left(x_1+\frac a2\right)
\right]
\sin\left[
\frac{n_2\pi}{a}
\left(x_2+\frac a2\right)
\right].
}
$$

Aquí

$$
n_1,n_2=1,2,3,\ldots
$$

La función se anula fuera de la caja.

### Paso 4. Valores propios de energía

Las energías individuales son

$$
E_{n_1}
=
\frac{\hbar^2\pi^2n_1^2}{2ma^2},
$$

$$
E_{n_2}
=
\frac{\hbar^2\pi^2n_2^2}{2ma^2}.
$$

La energía total es la suma:

$$
E_{n_1,n_2}=E_{n_1}+E_{n_2}.
$$

Por tanto:

$$
\boxed{
E_{n_1,n_2}
=
\frac{\hbar^2\pi^2}{2ma^2}
(n_1^2+n_2^2).
}
$$

### Paso 5. Degeneración del espectro

La energía depende de la suma de los cuadrados de los números cuánticos.

Por ejemplo:

$$
E_{1,2}=E_{2,1}.
$$

Esto ocurre porque

$$
1^2+2^2=2^2+1^2.
$$

Por tanto, existen dos estados distintos con la misma energía.

Los primeros niveles son:

$$
\begin{array}{c|c|c}
(n_1,n_2)&n_1^2+n_2^2&\text{Degeneración}\\
\hline
(1,1)&2&1\\
(1,2),(2,1)&5&2\\
(2,2)&8&1\\
(1,3),(3,1)&10&2\\
(2,3),(3,2)&13&2\\
(1,4),(4,1)&17&2
\end{array}
$$

Definiendo

$$
E_0=\frac{\hbar^2\pi^2}{2ma^2},
$$

los niveles son

$$
2E_0,\quad
5E_0,\quad
8E_0,\quad
10E_0,\ldots
$$

El primer nivel tiene degeneración uno. El primer nivel excitado tiene degeneración dos.

---

## 10(b). Operadores que conmutan y CCOC

Se tiene

$$
\hat H=\hat H_1+\hat H_2,
$$

donde

$$
\hat H_1=
\frac{\hat p_1^2}{2m}+V(\hat x_1),
$$

$$
\hat H_2=
\frac{\hat p_2^2}{2m}+V(\hat x_2).
$$

Como los operadores actúan sobre grados de libertad distintos:

$$
[\hat x_1,\hat x_2]=0,
$$

$$
[\hat p_1,\hat p_2]=0,
$$

$$
[\hat H_1,\hat H_2]=0.
$$

Por tanto, existe una base de estados propios simultáneos.

### Paso 1. Estados propios de cada operador

Se cumple

$$
\hat H_1|n_1\rangle
=
E_{n_1}|n_1\rangle,
$$

$$
\hat H_2|n_2\rangle
=
E_{n_2}|n_2\rangle.
$$

Construimos el producto tensorial:

$$
|n_1,n_2\rangle
=
|n_1\rangle\otimes|n_2\rangle.
$$

### Paso 2. Acción del hamiltoniano total

Aplicamos:

$$
\hat H|n_1,n_2\rangle
=
(\hat H_1+\hat H_2)
|n_1,n_2\rangle.
$$

Separando las contribuciones:

$$
\hat H|n_1,n_2\rangle
=
(\hat H_1|n_1\rangle)\otimes|n_2\rangle
+
|n_1\rangle\otimes(\hat H_2|n_2\rangle).
$$

Sustituyendo los valores propios:

$$
=
E_{n_1}|n_1\rangle\otimes|n_2\rangle
+
E_{n_2}|n_1\rangle\otimes|n_2\rangle.
$$

Factorizando:

$$
\hat H|n_1,n_2\rangle
=
(E_{n_1}+E_{n_2})|n_1,n_2\rangle.
$$

Por tanto:

$$
\boxed{
E_{n_1,n_2}=E_{n_1}+E_{n_2}.
}
$$

Los estados propios simultáneos de $\hat H_1$ y $\hat H_2$ diagonalizan el hamiltoniano total.

### Paso 3. Funciones propias en coordenadas

La representación en coordenadas de un estado producto es

$$
\langle x_1,x_2|n_1,n_2\rangle
=
\langle x_1|n_1\rangle
\langle x_2|n_2\rangle.
$$

Por tanto:

$$
\boxed{
\psi_{n_1,n_2}(x_1,x_2)
=
\frac2a
\sin\left[
\frac{n_1\pi}{a}
\left(x_1+\frac a2\right)
\right]
\sin\left[
\frac{n_2\pi}{a}
\left(x_2+\frac a2\right)
\right].
}
$$

Es el mismo resultado que se obtuvo en la parte 10(a).

---

## 10(c). Simetrías y caja rectangular

### Simetrías de la caja cuadrada

El potencial satisface

$$
V(-x_1,x_2)=V(x_1,x_2),
$$

$$
V(x_1,-x_2)=V(x_1,x_2).
$$

También es invariante ante el intercambio de coordenadas:

$$
V(x_1,x_2)=V(x_2,x_1).
$$

Por tanto, posee:

- Simetría de reflexión respecto al eje $x_1$.
- Simetría de reflexión respecto al eje $x_2$.
- Simetría de intercambio de los ejes.
- Simetrías rotacionales de la geometría cuadrada.

En conjunto, las simetrías geométricas corresponden al grupo diédrico $D_4$.

La degeneración asociada al intercambio $n_1\leftrightarrow n_2$ es una consecuencia directa de la igualdad de los lados.

### Caja rectangular

Ahora los lados son $a$ y $b$.

El potencial es

$$
V(x_1,x_2)=V_a(x_1)+V_b(x_2).
$$

Las energías son

$$
\boxed{
E_{n_1,n_2}
=
\frac{\hbar^2\pi^2}{2m}
\left(
\frac{n_1^2}{a^2}
+
\frac{n_2^2}{b^2}
\right).
}
$$

En general, si $a\neq b$, los estados $(n_1,n_2)$ y $(n_2,n_1)$ ya no tienen la misma energía.

Por ello, la degeneración asociada al intercambio de coordenadas normalmente desaparece.

Pueden existir degeneraciones accidentales para ciertas proporciones entre $a$ y $b$, pero no son obligatorias.

### Primer nivel excitado

El estado fundamental es

$$
(n_1,n_2)=(1,1).
$$

Los posibles primeros estados excitados son

$$
(2,1),
\qquad
(1,2).
$$

Sus energías son

$$
E_{2,1}
=
\frac{\hbar^2\pi^2}{2m}
\left(
\frac4{a^2}+\frac1{b^2}
\right),
$$

$$
E_{1,2}
=
\frac{\hbar^2\pi^2}{2m}
\left(
\frac1{a^2}+\frac4{b^2}
\right).
$$

El primer nivel excitado corresponde al menor de estos valores.

Si $a=b$, ambos son iguales y el nivel es doblemente degenerado.

Si $a\neq b$, generalmente uno tiene menor energía que el otro y la degeneración desaparece.

---

# VII. POTENCIALES DISCONTINUOS: TRES DIMENSIONES

# EJERCICIO 11

## Partícula en una caja tridimensional

Se considera una partícula en una caja rectangular:

$$
V(\vec r)=
\begin{cases}
0, &
-a\leq x_1\leq a,\\
&-b\leq x_2\leq b,\\
&-c\leq x_3\leq c,
\\
\infty, &\text{fuera de la caja}.
\end{cases}
$$

Las longitudes de los lados son

$$
L_1=2a,
\qquad
L_2=2b,
\qquad
L_3=2c.
$$

### Paso 1. Hamiltoniano

Dentro de la caja, el potencial es cero.

El hamiltoniano es

$$
\hat H
=
-\frac{\hbar^2}{2m}
\left(
\frac{\partial^2}{\partial x_1^2}
+
\frac{\partial^2}{\partial x_2^2}
+
\frac{\partial^2}{\partial x_3^2}
\right).
$$

La ecuación de Schrödinger es

$$
-\frac{\hbar^2}{2m}
\left(
\frac{\partial^2\psi}{\partial x_1^2}
+
\frac{\partial^2\psi}{\partial x_2^2}
+
\frac{\partial^2\psi}{\partial x_3^2}
\right)
=
E\psi.
$$

### Paso 2. Separación de variables

Buscamos una solución de la forma

$$
\psi(x_1,x_2,x_3)
=
X_1(x_1)X_2(x_2)X_3(x_3).
$$

Sustituimos y dividimos por el producto:

$$
-\frac{\hbar^2}{2m}
\left[
\frac{X_1''}{X_1}
+
\frac{X_2''}{X_2}
+
\frac{X_3''}{X_3}
\right]
=
E.
$$

Como cada término depende de una variable diferente, asignamos tres constantes de separación:

$$
E=E_1+E_2+E_3.
$$

Cada función satisface una ecuación unidimensional:

$$
-\frac{\hbar^2}{2m}X_1''=E_1X_1,
$$

$$
-\frac{\hbar^2}{2m}X_2''=E_2X_2,
$$

$$
-\frac{\hbar^2}{2m}X_3''=E_3X_3.
$$

### Paso 3. Condiciones de frontera

En la primera dirección:

$$
X_1(-a)=0,
\qquad
X_1(a)=0.
$$

En la segunda:

$$
X_2(-b)=0,
\qquad
X_2(b)=0.
$$

En la tercera:

$$
X_3(-c)=0,
\qquad
X_3(c)=0.
$$

Son tres problemas de pozo infinito unidimensional.

### Paso 4. Funciones propias

Las funciones normalizadas de cada dirección son

$$
X_{n_1}(x_1)
=
\frac1{\sqrt a}
\sin\left[
\frac{n_1\pi(x_1+a)}{2a}
\right],
$$

$$
X_{n_2}(x_2)
=
\frac1{\sqrt b}
\sin\left[
\frac{n_2\pi(x_2+b)}{2b}
\right],
$$

$$
X_{n_3}(x_3)
=
\frac1{\sqrt c}
\sin\left[
\frac{n_3\pi(x_3+c)}{2c}
\right].
$$

Por tanto:

$$
\boxed{
\psi_{n_1,n_2,n_3}(x_1,x_2,x_3)
=
\frac1{\sqrt{abc}}
\prod_{i=1}^{3}
\sin\left[
\frac{n_i\pi(x_i+a_i)}{2a_i}
\right]
}
$$

donde se utiliza

$$
a_1=a,\qquad a_2=b,\qquad a_3=c.
$$

Los números cuánticos son

$$
n_1,n_2,n_3=1,2,3,\ldots
$$

La función se anula fuera de la caja.

### Paso 5. Espectro de energía

Las energías individuales son

$$
E_1=
\frac{\hbar^2\pi^2n_1^2}{8ma^2},
$$

$$
E_2=
\frac{\hbar^2\pi^2n_2^2}{8mb^2},
$$

$$
E_3=
\frac{\hbar^2\pi^2n_3^2}{8mc^2}.
$$

La energía total es la suma:

$$
E=E_1+E_2+E_3.
$$

Por tanto:

$$
\boxed{
E_{n_1,n_2,n_3}
=
\frac{\hbar^2\pi^2}{8m}
\left(
\frac{n_1^2}{a^2}
+
\frac{n_2^2}{b^2}
+
\frac{n_3^2}{c^2}
\right).
}
$$

Este es el espectro de energía del sistema.

### Paso 6. Estados estacionarios

Cada estado propio evoluciona con una fase temporal:

$$
\boxed{
\Psi_{n_1,n_2,n_3}
(\vec r,t)
=
\psi_{n_1,n_2,n_3}(\vec r)
e^{-iE_{n_1,n_2,n_3}t/\hbar}.
}
$$

La densidad de probabilidad de un estado estacionario no depende del tiempo.

### Paso 7. Degeneración del espectro

La degeneración depende de los valores relativos de $a$, $b$ y $c$.

#### Caso 1. Caja cúbica

Si

$$
a=b=c,
$$

la energía se reduce a

$$
\boxed{
E_{n_1,n_2,n_3}
=
\frac{\hbar^2\pi^2}{8ma^2}
(n_1^2+n_2^2+n_3^2).
}
$$

La energía es invariante al permutar los tres números cuánticos.

Por ejemplo:

$$
E_{2,1,1}
=
E_{1,2,1}
=
E_{1,1,2}.
$$

Este nivel tiene degeneración tres.

Otros ejemplos:

$$
E_{2,2,1}
=
E_{2,1,2}
=
E_{1,2,2}.
$$

También presenta degeneración tres.

Para el estado fundamental:

$$
(n_1,n_2,n_3)=(1,1,1).
$$

Su degeneración es uno.

Los primeros niveles de la caja cúbica son:

$$
\begin{array}{c|c|c}
(n_1,n_2,n_3)&n_1^2+n_2^2+n_3^2&g\\
\hline
(1,1,1)&3&1\\
(2,1,1)\text{ y permutaciones}&6&3\\
(2,2,1)\text{ y permutaciones}&9&3\\
(3,1,1)\text{ y permutaciones}&11&3\\
(2,2,2)&12&1\\
(3,2,1)\text{ y permutaciones}&14&6
\end{array}
$$

#### Caso 2. Dos dimensiones iguales

Supongamos

$$
a=b\neq c.
$$

Entonces:

$$
E_{n_1,n_2,n_3}
=
\frac{\hbar^2\pi^2}{8m}
\left[
\frac{n_1^2+n_2^2}{a^2}
+
\frac{n_3^2}{c^2}
\right].
$$

Existe simetría ante el intercambio

$$
n_1\leftrightarrow n_2.
$$

Por tanto, si $n_1\neq n_2$, estos estados tienen al menos degeneración dos.

Si $n_1=n_2$, esa degeneración por intercambio no aparece.

#### Caso 3. Tres dimensiones diferentes

Si

$$
a\neq b,\qquad b\neq c,\qquad a\neq c,
$$

no hay una simetría geométrica que obligue a que las permutaciones de los números cuánticos tengan la misma energía.

En general, los niveles son no degenerados.

Sin embargo, pueden aparecer degeneraciones accidentales para determinadas proporciones entre las dimensiones.

### Justificación

La degeneración surge cuando diferentes combinaciones de números cuánticos producen el mismo valor de la energía.

Para una caja cúbica, esto sucede de manera natural porque la energía depende de una suma simétrica de cuadrados.

Al romper la simetría geométrica haciendo diferentes las dimensiones, normalmente se rompe también esa igualdad energética.

---

# VIII. POTENCIAL LINEAL: TRES DIMENSIONES

# EJERCICIO 12

## Partícula tridimensional sometida a un potencial lineal en una dirección

El potencial está dado por

$$
V(\hat x_1)=k\hat x_1.
$$

La partícula tiene tres grados de libertad translacionales.

Se supone que no existe confinamiento en las direcciones $x_2$ y $x_3$.

### Paso 1. Hamiltoniano

El hamiltoniano es

$$
\hat H
=
\frac{\hat p_1^2}{2m}
+
\frac{\hat p_2^2}{2m}
+
\frac{\hat p_3^2}{2m}
+
k\hat x_1.
$$

Lo reescribimos como suma:

$$
\hat H=\hat H_1+\hat H_2+\hat H_3,
$$

con

$$
\hat H_1=
\frac{\hat p_1^2}{2m}+k\hat x_1,
$$

$$
\hat H_2=\frac{\hat p_2^2}{2m},
$$

$$
\hat H_3=\frac{\hat p_3^2}{2m}.
$$

Los tres operadores actúan sobre variables diferentes y conmutan entre sí.

Por tanto, podemos buscar soluciones separables.

### Paso 2. Separación de variables

Buscamos:

$$
\psi(x_1,x_2,x_3)
=
X(x_1)Y(x_2)Z(x_3).
$$

La ecuación de Schrödinger es

$$
-\frac{\hbar^2}{2m}
\left(
\frac{\partial^2\psi}{\partial x_1^2}
+
\frac{\partial^2\psi}{\partial x_2^2}
+
\frac{\partial^2\psi}{\partial x_3^2}
\right)
+
kx_1\psi
=
E\psi.
$$

Sustituimos el producto:

$$
-\frac{\hbar^2}{2m}
\left(
X''YZ+XY''Z+XYZ''
\right)
+
kx_1XYZ
=
EXYZ.
$$

Dividimos entre $XYZ$:

$$
-\frac{\hbar^2}{2m}
\left(
\frac{X''}{X}
+
\frac{Y''}{Y}
+
\frac{Z''}{Z}
\right)
+
kx_1=E.
$$

Asignamos constantes de separación:

$$
E=E_1+E_2+E_3.
$$

Se obtienen las ecuaciones:

$$
-\frac{\hbar^2}{2m}X''(x_1)
+
kx_1X(x_1)
=
E_1X(x_1),
$$

$$
-\frac{\hbar^2}{2m}Y''(x_2)
=
E_2Y(x_2),
$$

$$
-\frac{\hbar^2}{2m}Z''(x_3)
=
E_3Z(x_3).
$$

### Paso 3. Solución en la primera dirección

La primera ecuación es el problema del potencial lineal del ejercicio 9.

Por tanto:

$$
X_{E_1}(x_1)
=
\frac{\alpha}{\sqrt k}
Ai\left[
\alpha\left(x_1-\frac{E_1}{k}\right)
\right],
$$

donde

$$
\boxed{
\alpha=
\left(
\frac{2mk}{\hbar^2}
\right)^{1/3}.
}
$$

Los valores de energía $E_1$ pertenecen a un espectro continuo.

### Paso 4. Solución en las otras dos direcciones

Para la segunda dirección:

$$
-\frac{\hbar^2}{2m}Y''=E_2Y.
$$

Su solución es

$$
Y(x_2)=A_2e^{ik_2x_2}+B_2e^{-ik_2x_2},
$$

donde

$$
E_2=\frac{\hbar^2k_2^2}{2m}.
$$

Para la tercera dirección:

$$
Z(x_3)=A_3e^{ik_3x_3}+B_3e^{-ik_3x_3},
$$

con

$$
E_3=\frac{\hbar^2k_3^2}{2m}.
$$

Podemos elegir ondas planas como base:

$$
Y_{k_2}(x_2)=e^{ik_2x_2},
$$

$$
Z_{k_3}(x_3)=e^{ik_3x_3}.
$$

### Paso 5. Valores propios de energía

La energía total es

$$
E=E_1+E_2+E_3.
$$

Por tanto:

$$
\boxed{
E=
E_1+
\frac{\hbar^2k_2^2}{2m}
+
\frac{\hbar^2k_3^2}{2m}.
}
$$

### Paso 6. Funciones propias tridimensionales

Multiplicando las tres soluciones:

$$
\boxed{
\psi_{E_1,k_2,k_3}
(x_1,x_2,x_3)
=
\frac{\alpha}{\sqrt k}
Ai\left[
\alpha\left(x_1-\frac{E_1}{k}\right)
\right]
e^{ik_2x_2}
e^{ik_3x_3}.
}
$$

Esta es una familia de funciones propias del hamiltoniano.

Las funciones son estados generalizados y no son normalizables de manera ordinaria en todo el espacio, porque tanto el espectro de Airy como los estados de onda plana corresponden a espectros continuos.

### Paso 7. Estados estacionarios

La dependencia temporal se obtiene mediante el factor de fase:

$$
\Psi_{E_1,k_2,k_3}
(\vec r,t)
=
\psi_{E_1,k_2,k_3}(\vec r)
e^{-iEt/\hbar}.
$$

Por tanto:

$$
\boxed{
\begin{aligned}
\Psi_{E_1,k_2,k_3}
(\vec r,t)
={}&
\frac{\alpha}{\sqrt k}
Ai\left[
\alpha\left(x_1-\frac{E_1}{k}\right)
\right]
\\
&\times e^{ik_2x_2}
e^{ik_3x_3}
e^{-iEt/\hbar},
\end{aligned}
}
$$

donde

$$
E=
E_1+
\frac{\hbar^2(k_2^2+k_3^2)}{2m}.
$$

### Interpretación física

El movimiento en la dirección $x_1$ está sometido a un potencial lineal. Por eso aparecen funciones de Airy.

En las direcciones $x_2$ y $x_3$ no existe potencial. El movimiento es libre y se describe mediante ondas planas.

El problema tridimensional queda separado en:

- Un problema unidimensional con potencial lineal.
- Dos problemas unidimensionales de partícula libre.

El espectro de energía es continuo y la energía total es la suma de las contribuciones de cada dirección.

---

# IX. RESUMEN GENERAL DE LA LISTA

## 1. Representaciones de operadores

La regla fundamental es

$$
\boxed{
\begin{aligned}
\text{Representación de coordenadas:}\qquad
&\hat x=x,
&
\hat p=-i\hbar\partial_x,
\\[2mm]
\text{Representación de momento:}\qquad
&\hat x=i\hbar\partial_p,
&
\hat p=p.
\end{aligned}
}
$$

En tres dimensiones se reemplazan las derivadas ordinarias por los gradientes correspondientes.

## 2. Partícula libre

El hamiltoniano es

$$
\hat H=\frac{\hat p^2}{2m}.
$$

Las soluciones de energía positiva en coordenadas son

$$
\psi_E(x)=Ae^{ikx}+Be^{-ikx}.
$$

Los momentos correspondientes son

$$
p=\pm\sqrt{2mE}.
$$

## 3. Paquete gaussiano

Para el paquete estudiado:

$$
\Psi(k)
=
\left(\frac{d^2}{\pi}\right)^{1/4}
e^{-d^2(k-k_0)^2/2}.
$$

Su transformada es

$$
\psi(x)
=
\left(\frac1{\pi d^2}\right)^{1/4}
e^{-x^2/(2d^2)}e^{ik_0x}.
$$

Las incertidumbres estadísticas son

$$
\boxed{
\Delta x=\frac d{\sqrt2},
\qquad
\Delta p=\frac{\hbar}{\sqrt2d}.
}
$$

Por tanto:

$$
\boxed{
\Delta x\Delta p=\frac{\hbar}{2}.
}
$$

## 4. Pozo infinito unidimensional

Las funciones propias son

$$
\psi_n(x)
=
\sqrt{\frac2a}
\sin\left[
\frac{n\pi}{a}
\left(x+\frac a2\right)
\right].
$$

Las energías son

$$
\boxed{
E_n=\frac{\hbar^2\pi^2n^2}{2ma^2}.
}
$$

## 5. Barreras y pozos finitos

En los potenciales finitos se exige continuidad de la función y de su primera derivada:

$$
\psi_I=\psi_{II},
\qquad
\psi_I'=\psi_{II}'.
$$

La reflexión y la transmisión satisfacen

$$
R+T=1.
$$

Para una barrera rectangular con $E<V_0$:

$$
T=
\frac1{
1+
\frac{V_0^2}{4E(V_0-E)}
\sinh^2(\kappa L)
}.
$$

Para $E>V_0$:

$$
T=
\frac1{
1+
\frac{V_0^2}{4E(E-V_0)}
\sin^2(qL)
}.
$$

## 6. Potencial delta

La función de onda es continua:

$$
\psi(0^+)=\psi(0^-).
$$

La derivada presenta un salto:

$$
\boxed{
\psi'(0^+)-\psi'(0^-)
=
\frac{2mc}{\hbar^2}\psi(0).
}
$$

Para $c<0$ existe un estado ligado:

$$
\psi_0(x)=\sqrt{\kappa}e^{-\kappa|x|},
$$

$$
\kappa=\frac{m|c|}{\hbar^2},
$$

$$
\boxed{
E_0=-\frac{mc^2}{2\hbar^2}.
}
$$

## 7. Potencial lineal

Para

$$
V(x)=Kx,
$$

las soluciones generalizadas de energía son funciones de Airy:

$$
\boxed{
\psi_E(x)
=
\frac{a}{\sqrt K}
Ai\left[
a\left(x-\frac EK\right)
\right],
}
$$

donde

$$
a=\left(\frac{2mK}{\hbar^2}\right)^{1/3}.
$$

## 8. Cajas bidimensionales y tridimensionales

La idea central es la separación de variables.

En dos dimensiones:

$$
E_{n_1,n_2}
=
\frac{\hbar^2\pi^2}{2ma^2}
(n_1^2+n_2^2).
$$

En tres dimensiones, para una caja con semilados $a,b,c$:

$$
E_{n_1,n_2,n_3}
=
\frac{\hbar^2\pi^2}{8m}
\left(
\frac{n_1^2}{a^2}
+
\frac{n_2^2}{b^2}
+
\frac{n_3^2}{c^2}
\right).
$$

La degeneración está determinada por la simetría de la caja y por la posibilidad de que distintos conjuntos de números cuánticos produzcan la misma energía.

---

# X. OBSERVACIONES SOBRE EL ENUNCIADO Y ERRORES QUE DEBEN EVITARSE

1. **Ejercicio 4: continuidad de la derivada.** Para un pozo estrictamente infinito, la función de onda debe anularse en las paredes. No debe imponerse continuidad de la primera derivada entre la región interior y las regiones de potencial infinito. Esa condición corresponde a potenciales finitos y regulares.

2. **Ejercicio 3: definición de incertidumbre.** La semianchura de una gaussiana a $1/e$ no coincide con su desviación estándar. Por eso el producto obtenido con la definición geométrica del enunciado es $\hbar$, mientras que el producto de incertidumbres estadísticas es $\hbar/2$.

3. **Ejercicios 5 y 7: coeficientes de transmisión.** Cuando el número de onda incidente es diferente del transmitido, no siempre se cumple $T=|t|^2$. La expresión general debe incluir el cociente de velocidades:

$$
T=\frac{k_{\mathrm{transmitido}}}
{k_{\mathrm{incidente}}}|t|^2.
$$

4. **Ejercicio 8: potencial delta.** La derivada de la función de onda no es continua en el origen. La condición correcta es la relación de salto obtenida al integrar la ecuación de Schrödinger alrededor de la singularidad.

5. **Ejercicios 9 y 12: potencial lineal.** Las funciones de Airy son estados propios generalizados del espectro continuo. No deben tratarse como funciones normalizadas ordinariamente mediante una integral igual a uno.

6. **Ejercicios 10 y 11: degeneración.** La degeneración no depende solamente de que existan varios números cuánticos, sino de que distintas combinaciones produzcan exactamente la misma energía. La simetría geométrica explica muchas de esas coincidencias.

La conexión conceptual de toda la lista es que los problemas multidimensionales separables se construyen a partir de problemas unidimensionales, mientras que las transformadas de Fourier permiten describir un mismo estado cuántico en los espacios de coordenadas y momento.