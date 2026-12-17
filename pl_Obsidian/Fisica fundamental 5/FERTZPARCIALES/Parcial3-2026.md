
Explica los prerrequisitos, los conceptos usados (tanto en general como en particular), la razón de ser, etc; de los ejercicios. Luego resuelve paso a paso
## Ejercicio 1

### (a) Momento angular y energía cinética

  

**i.** De la ecuación (1):

$$

\hat H_0

=

-\frac{\hbar^2}{2\mu}\frac{1}{r^2}\frac{\partial}{\partial r}\left(r^2\frac{\partial}{\partial r}\right)

+

\frac{\hat L^2}{2\mu r^2}

-\frac{Ze^2}{4\pi\varepsilon_0 r}.

$$

Por tanto,

$$

T_r=-\frac{\hbar^2}{2\mu}\frac{1}{r^2}\frac{\partial}{\partial r}\left(r^2\frac{\partial}{\partial r}\right),

\qquad

T_{\rm ang}=\frac{\hat L^2}{2\mu r^2},

\qquad

V(r)=-\frac{Ze^2}{4\pi\varepsilon_0 r}.

$$

$\hat L^2$ interviene en la energía cinética porque describe la parte angular del movimiento relativo. Si

$$

\hat L^2|\ell m_\ell\rangle=\hbar^2\ell(\ell+1)|\ell m_\ell\rangle,

$$

entonces

$$

\frac{\hat L^2}{2\mu r^2}|\ell m_\ell\rangle

=

\frac{\hbar^2\ell(\ell+1)}{2\mu r^2}|\ell m_\ell\rangle.

$$

Para $\ell=0$: término angular nulo. Para $\ell=1$: término angular $\hbar^2/(\mu r^2)$.

  

**ii.** Para potencial central,

$$

[\hat H_0,\hat L^2]=0,\qquad

[\hat H_0,\hat L_z]=0,\qquad

[\hat L^2,\hat L_z]=0.

$$

Con espín $s=1/2$, el cCOC no perturbado es

$$

\{\hat H_0,\hat L^2,\hat L_z,\hat S^2,\hat S_z\}.

$$

Las ecuaciones de valores propios son las de (3):

$$

\hat H_0|n\ell m_\ell;sm_s\rangle=E_n|n\ell m_\ell;sm_s\rangle,

$$

$$

\hat L^2|n\ell m_\ell;sm_s\rangle=\hbar^2\ell(\ell+1)|n\ell m_\ell;sm_s\rangle,

$$

$$

\hat L_z|n\ell m_\ell;sm_s\rangle=\hbar m_\ell|n\ell m_\ell;sm_s\rangle,

$$

$$

\hat S^2|n\ell m_\ell;sm_s\rangle=\hbar^2s(s+1)|n\ell m_\ell;sm_s\rangle,

$$

$$

\hat S_z|n\ell m_\ell;sm_s\rangle=\hbar m_s|n\ell m_\ell;sm_s\rangle.

$$

Cada observable aporta: $\hat H_0$ da $n$ y la energía; $\hat L^2$ da $\ell$; $\hat L_z$ da $m_\ell$; $\hat S^2$ fija $s=1/2$; $\hat S_z$ da $m_s=\pm1/2$.

  

### (b) Jerarquía y degeneración

  

**i.** Para Coulomb no relativista,

$$

E_n=-\frac{\mu Z^2e^4}{2(4\pi\varepsilon_0)^2\hbar^2n^2}.

$$

Así, $n$ fija la energía no perturbada. Dentro de $n$, $\ell=0,\dots,n-1$ fija $\hat L^2$ y la energía cinética angular. Para cada $\ell$, $m_\ell=-\ell,\dots,\ell$ fija la proyección de $\hat L$ sobre $z$. Finalmente $m_s=\pm1/2$ fija la proyección del espín.

  

**ii.** Predicción: $g_{n=2}=2n^2=8$.

  

Para $n=2$:

$$

\ell=0:\ m_\ell=0,\ m_s=\pm1/2 \quad (2s,\ 2\ {\rm estados}),

$$

$$

\ell=1:\ m_\ell=-1,0,1,\ m_s=\pm1/2 \quad (2p,\ 6\ {\rm estados}).

$$

Total $2+6=8$. Los estados $2s$ son $|200\uparrow\rangle,|200\downarrow\rangle$; los $2p$ son los seis $|21m_\ell m_s\rangle$.

  

### (c) Representación esférica

  

**i.** Para $n=2$, las partes angulares son:

$$

\Psi_{200m_s}:\quad \frac{1}{\sqrt{4\pi}}\chi_{m_s},

$$

$$

\Psi_{210m_s}:\quad \sqrt{\frac{3}{4\pi}}\cos\theta\,\chi_{m_s},

$$

$$

\Psi_{211m_s}:\quad -\sqrt{\frac{3}{8\pi}}\sin\theta e^{i\phi}\,\chi_{m_s},

$$

$$

\Psi_{21,-1,m_s}:\quad +\sqrt{\frac{3}{8\pi}}\sin\theta e^{-i\phi}\,\chi_{m_s}.

$$

$\ell=0,m_\ell=0$ da una parte angular constante. $\ell=1$: $m_\ell=0$ da $\cos\theta$; $m_\ell=\pm1$ da $\sin\theta e^{\pm i\phi}$.

  

### (d) Acoplamiento espín-órbita

  

**i.** Con $\hat J=\hat L+\hat S$,

$$

\hat J^2=\hat L^2+\hat S^2+2\hat L\cdot\hat S,

$$

luego

$$

\hat L\cdot\hat S=\frac12(\hat J^2-\hat L^2-\hat S^2).

$$

La base no acoplada deja de ser conveniente porque $\hat H_{SO}=\xi(r)\hat L\cdot\hat S$ no conmuta con $\hat L_z$ ni con $\hat S_z$, pero sí con $\hat J^2$ y $\hat J_z$. Por eso se usa la base acoplada $|n\ell sjm_j\rangle$.

  

**ii.** cCOC:

$$

\{\hat H,\hat L^2,\hat S^2,\hat J^2,\hat J_z\}.

$$

Ecuaciones:

$$

\hat J^2|n\ell sjm_j\rangle=\hbar^2j(j+1)|n\ell sjm_j\rangle,

$$

$$

\hat J_z|n\ell sjm_j\rangle=\hbar m_j|n\ell sjm_j\rangle.

$$

$\hat J_z$ conmuta con $\hat H_{SO}$; $\hat L_z$ y $\hat S_z$ no conmutan con $\hat H_{SO}$ en general.

  

**iii.** Predicción: para $\ell=1,s=1/2$, $j=1/2,3/2$.

  

Cálculo:

$$

\Delta E_{n\ell j}

=

\frac{\xi_{n\ell}}{2}\left[j(j+1)-\ell(\ell+1)-s(s+1)\right].

$$

Para $j=1/2$:

$$

\Delta E_{2p_{1/2}}

=

\frac{\xi_{21}}{2}\left[\frac34-2-\frac34\right]

=

-\xi_{21}.

$$

Para $j=3/2$:

$$

\Delta E_{2p_{3/2}}

=

\frac{\xi_{21}}{2}\left[\frac{15}{4}-2-\frac34\right]

=

\frac{\xi_{21}}{2}.

$$

Separación:

$$

\Delta E_{2p_{3/2}}-\Delta E_{2p_{1/2}}

=

\frac32\xi_{21}.

$$

  

**iv.** Los seis estados $2p$ se reorganizan como

$$

2p_{1/2}:\ 2j+1=2,\qquad

2p_{3/2}:\ 2j+1=4.

$$

El acoplamiento espín-órbita separa los múltipletes $j=1/2$ y $j=3/2$. Dentro de cada múltiplete, los $m_j$ siguen degenerados en ausencia de campo externo por invariancia rotacional.

  

**v.** La transformación es

$$

|\ell sjm_j\rangle=\sum_{m_\ell,m_s}\langle \ell m_\ell,sm_s|jm_j\rangle|\ell m_\ell\rangle|sm_s\rangle.

$$

Para $\ell=1,s=1/2$:

$$

\left|1,\frac12;\frac32,\frac12\right\rangle

=

\sqrt{\frac23}|1,0\rangle|\uparrow\rangle

+

\sqrt{\frac13}|1,1\rangle|\downarrow\rangle,

$$

$$

\left|1,\frac12;\frac12,\frac12\right\rangle

=

-\sqrt{\frac13}|1,0\rangle|\uparrow\rangle

+

\sqrt{\frac23}|1,1\rangle|\downarrow\rangle.

$$

En coordenadas:

$$

\left|1,\frac12;\frac32,\frac12\right\rangle

\to

\sqrt{\frac23}Y_1^0\chi_{1/2}

+

\sqrt{\frac13}Y_1^1\chi_{-1/2},

$$

$$

\left|1,\frac12;\frac12,\frac12\right\rangle

\to

-\sqrt{\frac13}Y_1^0\chi_{1/2}

+

\sqrt{\frac23}Y_1^1\chi_{-1/2}.

$$

  

**vi.** Diagrama:

$$

n=2:\quad 2s\oplus 2p,\quad g=8

$$

(todos degenerados en $E_2$).

  

.......69+















































Solo con $\hat H_{SO}$:

$$

2s_{1/2}:\ g=2,\quad E=E_2,

$$

$$

2p_{1/2}:\ g=2,\quad E=E_2-\xi_{21},

$$

$$

2p_{3/2}:\ g=4,\quad E=E_2+\frac{\xi_{21}}{2}.

$$

La estructura fina completa incluye además corrección relativista cinética y término de Darwin. Entonces la energía depende de $n,j$: $2s_{1/2}$ y $2p_{1/2}$ quedan degenerados con $j=1/2$ ($g=4$); $2p_{3/2}$ queda separado ($g=4$). El espín-órbita por sí solo no explica toda la estructura fina.

  

---

  

## Ejercicio 2

  

### (a) Estado orbital y energía cinética angular

  

**i.** Para $n=1,\ell=0$:

$$

\psi_{100}(r,\theta,\phi)=R_{10}(r)Y_0^0(\theta,\phi),

\qquad

Y_0^0=\frac{1}{\sqrt{4\pi}}.

$$

Como

$$

\hat L^2Y_0^0=\hbar^2\ell(\ell+1)Y_0^0=0,

$$

entonces

$$

\frac{\hat L^2}{2\mu r^2}\psi_{100}=0.

$$

La energía cinética angular es nula. La energía cinética total no es cero porque queda la contribución radial $T_rR_{10}(r)\neq0$.

  

**ii.** Ecuaciones:

$$

\hat L^2|100\rangle=0,\qquad

\hat L_z|100\rangle=0.

$$

El estado $1s$ es esféricamente simétrico porque $Y_0^0$ es constante y $R_{10}$ sólo depende de $r$.

  

### (b) Estados hiperfinos

  

**i.** cCOC antes de hiperfina:

$$

\{\hat H_{fs},\hat L^2,\hat S^2,\hat J^2,\hat J_z,\hat I^2,\hat I_z\}.

$$

Estado:

$$

|n\ell sjm_j\rangle|Im_I\rangle.

$$

Para $j=I=1/2$, los cuatro estados no acoplados son

$$

|j=\tfrac12,m_j=\tfrac12\rangle|I=\tfrac12,m_I=\tfrac12\rangle,

$$

$$

|j=\tfrac12,m_j=\tfrac12\rangle|I=\tfrac12,m_I=-\tfrac12\rangle,

$$

$$

|j=\tfrac12,m_j=-\tfrac12\rangle|I=\tfrac12,m_I=\tfrac12\rangle,

$$

$$

|j=\tfrac12,m_j=-\tfrac12\rangle|I=\tfrac12,m_I=-\tfrac12\rangle.

$$

Son degenerados sin $\hat H_{hfs}$ porque $\hat H_{fs}$ no depende de $m_j$ ni de $m_I$.

  

**ii.** Con $\hat F=\hat J+\hat I$:

$$

F=|J-I|,|J-I|+1,\dots,J+I.

$$

Para $J=I=1/2$: $F=0,1$. Ecuaciones:

$$

\hat F^2|Fm_F\rangle=\hbar^2F(F+1)|Fm_F\rangle,

$$

$$

\hat F_z|Fm_F\rangle=\hbar m_F|Fm_F\rangle.

$$

  

**iii.** cCOC con hiperfina:

$$

\{\hat H,\hat L^2,\hat S^2,\hat J^2,\hat I^2,\hat F^2,\hat F_z\}.

$$

$\hat J_z$ y $\hat I_z$ no son individualmente adecuados porque

$$

[\hat J_z,\hat I\cdot\hat J]\neq0,\qquad

[\hat I_z,\hat I\cdot\hat J]\neq0.

$$

En cambio,

$$

\hat F_z=\hat J_z+\hat I_z

$$

sí conmuta con $\hat I\cdot\hat J$.

  

### (c) Separación hiperfina y degeneración

  

**i.** Usando

$$

\hat I\cdot\hat J=\frac12(\hat F^2-\hat I^2-\hat J^2),

$$

se obtiene

$$

\Delta E_F=\frac A2\left[F(F+1)-I(I+1)-J(J+1)\right].

$$

Para $I=J=1/2$:

$$

\Delta E_{F=1}=\frac A2\left[2-\frac34-\frac34\right]=\frac A4,

$$

$$

\Delta E_{F=0}=\frac A2\left[0-\frac34-\frac34\right]=-\frac{3A}{4}.

$$

Separación:

$$

\Delta E_{hfs}=E_{F=1}-E_{F=0}=A.

$$

  

**ii.** Degeneraciones:

$$

F=1:\ 2F+1=3,\qquad

F=0:\ 2F+1=1.

$$

La interacción hiperfina transforma los cuatro estados degenerados en un triplete $F=1$ y un singlete $F=0$. Los tres $m_F=-1,0,1$ del triplete siguen degenerados sin campo externo por invariancia rotacional.

  

### (d) Kets acoplados y funciones de onda

  

**i.** Estados acoplados:

$$

|1,1\rangle

=

\left|\frac12,\frac12\right\rangle_J

\left|\frac12,\frac12\right\rangle_I,

$$

$$

|1,0\rangle

=

\frac1{\sqrt2}\left[

\left|\frac12,\frac12\right\rangle_J

\left|\frac12,-\frac12\right\rangle_I

+

\left|\frac12,-\frac12\right\rangle_J

\left|\frac12,\frac12\right\rangle_I

\right],

$$

$$

|0,0\rangle

=

\frac1{\sqrt2}\left[

\left|\frac12,\frac12\right\rangle_J

\left|\frac12,-\frac12\right\rangle_I

-

\left|\frac12,-\frac12\right\rangle_J

\left|\frac12,\frac12\right\rangle_I

\right].

$$

Verificación: $|1,1\rangle$ tiene $m_F=1$, $F=1$; $|1,0\rangle$ tiene $m_F=0$, $F=1$; $|0,0\rangle$ tiene $m_F=0$, $F=0$. Son autoestados simultáneos de $\hat F^2$ y $\hat F_z$.

  

**ii.** Función completa:

$$

\Psi_{Fm_F}(r,\theta,\phi)=R_{10}(r)Y_0^0(\theta,\phi)|Fm_F\rangle.

$$

Todos los estados hiperfinos del $1s$ tienen la misma dependencia espacial porque $\hat H_{hfs}$ sólo involucra espines. Para un estado general:

$$

\Psi_{n\ell sjIFm_F}

=

R_{n\ell}(r)

\sum_{\substack{m_\ell,m_s\\m_j,m_I}}

\langle \ell m_\ell,sm_s|jm_j\rangle

\langle jm_j,Im_I|Fm_F\rangle

Y_\ell^{m_\ell}\chi_{m_s}\eta_{m_I}.

$$

Factores: $R_{n\ell}$: radial; $\langle \ell m_\ell,sm_s|jm_j\rangle$: acopla orbital y espín electrónico; $\langle jm_j,Im_I|Fm_F\rangle$: acopla $\hat J$ y $\hat I$; $Y_\ell^{m_\ell}$: angular orbital; $\chi_{m_s}$: espín electrónico; $\eta_{m_I}$: espín nuclear.

  

### (e) Jerarquía energética y cCOC

  

**i.** Jerarquía:

$$

n\to\ell\to j\to F\to m_F.

$$

  

| Escala                  | Acoplamiento u observable | Etiquetas relevantes    |
| ----------------------- | ------------------------- | ----------------------- |
| Coulombiana             | $\hat H_0$                | $n,\ell,m_\ell,m_s,m_I$ |
| Estructura fina         | $\hat L\cdot\hat S$       | $n,\ell,s,j,m_j,m_I$    |
| Estructura hiperfina    | $\hat I\cdot\hat J$       | $n,\ell,s,j,I,F,m_F$    |
| Campo magnético externo | Zeeman                    | separación de $m_F$     |

  

- Coulomb: $\hat H_0$ fija $n$; degeneración en $\ell$ y proyecciones. cCOC: $\{\hat H_0,\hat L^2,\hat L_z,\hat S^2,\hat S_z,\hat I^2,\hat I_z\}$; base no acoplada.

- Fina: $\hat L\cdot\hat S$ acopla $\hat L$ y $\hat S$; se usa $j$. cCOC: $\{\hat H,\hat L^2,\hat S^2,\hat J^2,\hat J_z,\hat I^2,\hat I_z\}$; base $|n\ell sjm_j\rangle|Im_I\rangle$. Permanece degeneración en $m_j,m_I$.

- Hiperfina: $\hat I\cdot\hat J$ acopla $\hat J$ y $\hat I$; se usa $F$. cCOC: $\{\hat H,\hat L^2,\hat S^2,\hat J^2,\hat I^2,\hat F^2,\hat F_z\}$; base $|n\ell s j I F m_F\rangle$. Permanece degeneración en $m_F$.

- Zeeman: campo externo rompe simetría rotacional y separa los $m_F$.

  

**ii.** Predicción: la frecuencia es del orden de $\mathrm{GHz}$, mucho menor que las separaciones electrónicas ($\sim\mathrm{eV}$) y de estructura fina ($\sim10^{-4}\,\mathrm{eV}$).

  

Cálculo:

$$

\lambda=21.1\,\mathrm{cm}=0.211\,\mathrm{m},

$$

$$

\nu=\frac c\lambda

=

\frac{2.9979\times10^8}{0.211}

\approx

1.42\times10^9\,\mathrm{Hz}

=

1.42\,\mathrm{GHz}.

$$

Energía:

$$

\Delta E=h\nu

\approx

6.626\times10^{-34}\cdot1.42\times10^9

\approx

9.4\times10^{-25}\,\mathrm{J}

\approx

5.9\times10^{-6}\,\mathrm{eV}.

$$

Por tanto,

$$

\Delta E_{hfs}\sim10^{-6}\,\mathrm{eV}

\ll

\Delta E_{\rm fina}\sim10^{-4}\,\mathrm{eV}

\ll

\Delta E_{\rm electrónica}\sim\mathrm{eV}.

$$

  

Relación entre ejercicios: el primero acopla $\hat L+\hat S\to\hat J$; el segundo repite la lógica acoplando $\hat J+\hat I\to\hat F$. En ambos casos se elige la base según el cCOC que conmuta con el Hamiltoniano perturbado.