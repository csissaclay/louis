---
jupytext:
  formats: ipynb,md:myst
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.14.5
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
---

Merci de **ne pas modifier** le nom de ce notebook (même pour y inclure son nom).

Quelques conseils:
- pour exécutez une cellule, cliquez sur le bouton *Exécuter* ci-dessus ou tapez **Shift+Enter**
- si l'exécution d'une cellule prend trop de temps, sélectionner dans le menu ci-dessus *Noyau/Interrompre*
- en cas de très gros plantage *Noyau/Redémarrer*
- **sauvegardez régulièrement vos réponses** en cliquant sur l'icone disquette ci-dessus à gauche, ou *Fichier/Créer une nouvelle sauvegarde*

----------------------------------------------------------------------------

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "fdbd3991f43dc0a92505b6060aff87d3", "grade": false, "grade_id": "cell-70f1876e7889984b", "locked": true, "schema_version": 3, "solution": false, "task": false}}

# **Séance 12 : Révisions**

La séance 12 est une séance de révisions. Vous pouvez prendre le temps de finir les TD précédents, poser vos questions à vos enseignants. 

Les corrections des TD précédents sont sur le site web de l'UE : https://methnum.gitlab.dsi.universite-paris-saclay.fr/L1/

Les trois exercices suivants formaient l'examen de méthodes numériques de l'an dernier, qui durait 3h avec accès à internet. Ils abordent l'essentiel des notions abordées pendant l'année.

## MethNum/L1 : Examen - 10 mai 2023

*La durée de l'examen est de **3 heures***

### RÈGLES :
- Les exercices sont indépendants. N’oubliez pas de mettre un titre à vos graphiques et de nommer les axes. 
- **Ne changez PAS** le nom de ce fichier, même pour mettre votre nom.
- L'accès à Internet et aux documents du cours est autorisé (notamment ici https://methnum.gitlab.dsi.universite-paris-saclay.fr/L1/)
- Toute ouverture d'une fenêtre contenant une messagerie quelconque (Gmail, Discord, etc) entraînera l'édition d'un PV de fraude immédiatement.
- Vous devez répondre aux questions dans les cellules prédisposées, en remplaçant les lignes :


```python 
#VOTRE REPONSE ICI
``` 
ou 

```python 
#VOTRE CODE ICI
``` 

par vos réponses ou vos codes.

- **Pour soumettre votre examen, taper dans un terminal :**
```
methnum submit L1/Examen1 TONGROUPE
```

**Il est possible de taper cette commande à tout moment pendant l'examen pour sauvegarder régulièrement le travail effectué.**

### Important 

Afin de détecter tout bug qui pourrait se glisser dans votre Notebook ou encore pour s'assurer que la bonne version de votre Notebook soit soumise, il faut faire les vérifications suivantes avant de soumettre votre Notebook :
- cliquer sur le menu "Kernel", puis sur "Restart & Run All". Cela redémarrera le Notebook et exécutera toutes les cellules dans l'ordre, exactement comme lors de la correction.
- faire "Ctrl + S" pour enclencher une sauvegarde manuelle de votre Noteboook.
- faire la commande "submit" dans le terminal, comme d'habitude.

Il est conseillé de faire cela au moins à la fin de chaque exercice. Il est très fortement conseillé de le faire vers la fin de l'examen, suffisament en avance avant la fin du temps imparti afin d'avoir le temps de résoudre d'éventuels bugs.


### BARÈME :
**Le sujet contient 100 points. Il faut avoir 80 points pour avoir la note maximale de 20/20.** Les points sont répartis ainsi:
- *Exo 1 :* Suite récurrente =  30 points
- *Exo 2 :* Approximation par polynôme trigonométrique = 37 points
- *Exo 3 :* Diffusion de rayons lumineux = 31 points
- 2 points pour la qualité globale du code.

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "12e2e2e3da4847624b8cbbfde3dd046d", "grade": false, "grade_id": "cell-e677eb5813b2aab1", "locked": true, "schema_version": 3, "solution": false, "task": false}}

Pour commencer, exécutez cette cellule pour charger les libraires standard.

```{code-cell} ipython3
---
deletable: false
editable: false
nbgrader:
  cell_type: code
  checksum: 6d57911051753d3f10e8b561e25fbc16
  grade: false
  grade_id: cell-0ac6916fedae800d
  locked: true
  schema_version: 3
  solution: false
  task: false
---
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import trapz, quad
from scipy.optimize import curve_fit
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "afb530a13e9ca81e0b4eb1efa127da12", "grade": false, "grade_id": "cell-ddbdc09fe789ff29", "locked": true, "schema_version": 3, "solution": false, "task": false}}

# **Exercice 1 : Étude d'une suite récurrente**

Nous allons étudier la suite $(u_n)_{n\in\mathbb{N}}$, définie par récurrence de la manière suivante :
$$u_0 = x_{\rm init}$$
$$u_{n+1} = h(u_n)$$
avec la fonction polynômiale $h$ définie, pour $\beta = \dfrac 23$ comme
$$h(x) = \beta \,x\, \left(x^2 -1\right)$$

+++ {"deletable": false, "editable": false, "jp-MarkdownHeadingCollapsed": true, "nbgrader": {"cell_type": "markdown", "checksum": "225642f5b1825b07b2202c3dfd2c1c4c", "grade": false, "grade_id": "cell-c5a57b198dd4259e", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

1. Écrire une fonction `HH(x)` qui calcule $h$ au point $x$

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 9078f466ca867d07d1c7c9a0ae54bb34
  grade: false
  grade_id: cell-3dab6f6a59ac758d
  locked: false
  schema_version: 3
  solution: true
  task: false
---
def HH(x) :
    b = 2/3
    return b*x*(x**2-1)
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "c4c4fbc6dbcace1cf4f71090437f9c75", "grade": false, "grade_id": "cell-7aa6ce2671682476", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

2. Vérifier en affichant les valeurs que l'on trouve bien 
- `HH(0.) = 0`
- `HH(-1) = 0`
- `HH(+1) = 0`
- `HH(0.25)` $\approx -0.15625$

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 6012ef8bcec06c572be77708e84a321b
  grade: false
  grade_id: cell-9c74334b14637955
  locked: false
  schema_version: 3
  solution: true
  task: false
---
print("HH(0) =", HH(0),"\nHH(-1) =", HH(-1),"\nHH(1) =", HH(1), "\nHH(0.25) =", HH(1/4))
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "44237bf1f59c820fb2d6fa9763686c5d", "grade": false, "grade_id": "cell-f9e7c9d3e74caa0f", "locked": true, "points": 3, "schema_version": 3, "solution": false, "task": true}}

3. Tracer la fonction $h(x)$ pour $x$ entre $-1.5$ et $+1.5$.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: d84ac465de0e48a0d38bb82365ee5ba3
  grade: false
  grade_id: cell-3bedb31ab894d681
  locked: false
  schema_version: 3
  solution: true
  task: false
---
import matplotlib.pyplot as plt
 
xmin = -1.5 
xmax = 1.5 
npoints = 50
step_size = (xmax-xmin)/npoints
x_list= []
y_list = []
for i in range(npoints) :
    x = xmin + i * step_size
    x_list.append(x)
    y_list.append(HH(x))
 
fig = plt.figure()
plt.plot(x_list,y_list,color='g')
plt.title('h(x)')
plt.xlabel('x')
plt.ylabel('y')
plt.show()
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "7a2c0e29c9c2ba55ecfb73cbe880a3d8", "grade": false, "grade_id": "cell-5fded8394cb1a907", "locked": true, "points": 5, "schema_version": 3, "solution": false, "task": true}}

4. Nous allons calculer les différentes valeurs de la suite. Pour cela, 
- nous considérerons $x_{\rm init} = 0.5$
- nous calculerons les différentes valeurs de $u_n$ pour $n$ allant de `0` à `Niter=100`
- nous stockerons les valeurs de la suite dans un tableau numpy nommé `SUITE` de taille `Niter + 1`

Ainsi, `SUITE[0]` contiendra la valeur `xinit` et `SUITE[n+1]` contiendra la valeur de $u_{n+1}$ calculée comme étant $h(u_n)$ pour $n$ allant de 0 à `Niter-1` inclus.

Écrire un code Python calculant les différentes valeurs de $u_n$. Nous vous proposons un début de code que vous êtes libres d'adapter à votre guise.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 259d92cfba13b07019ebbde02601eea7
  grade: false
  grade_id: cell-25dc0bf35df9d0b5
  locked: false
  schema_version: 3
  solution: true
  task: false
---
import numpy as np

# initialisation des paramètres
xinit = 0.5
Niter = 100
SUITE = np.zeros(Niter)

SUITE[0] = xinit

# calcul des valeurs de u_n
for n in range(Niter):
    
    h = HH(HH(1))
    SUITE[n] = HH(HH(n-1))  

print(h)

# À bosser avec Julien
#Ici, j'essaye de remplir un tableau de 100 cases avec les valeurs 100 premières valeurs de (u-n) défini au tout début de cet exercice. 
#Pour nous aider, le rédacteur a écrit le début du code pour cet exercice, allant de la ligne 1 à 11 dans cette cellule.
#Ce qui a déjà été fait :
    #La suite a été définie à la question 1.
    
#Ce qui je n'arrive pas à faire marcher :
    #Remplir le tableau avec les bonne valeurs.


#Peux-tu m'aider  à remplir le tableau des données ?
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "342433d1a7ae0d54bcffa7f4a95fbca2", "grade": false, "grade_id": "cell-534a40d20c83b662", "locked": true, "points": 3, "schema_version": 3, "solution": false, "task": true}}

5. Tracer les valeurs de la suite en fonction de l'indice $n$. Vers quelle valeur la suite converge-t-elle ?

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 2437abbdbecdc8fdf0b51d8351ebcc53
  grade: false
  grade_id: cell-5ba5559d171e4883
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "39083047ec84a0ca8aa945b9562d113a", "grade": false, "grade_id": "cell-f2919cb03b9a3456", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

6. Tracer les valeurs absolues (utiliser `np.abs`) de la suite en fonction de l'indice $n$, en considérant une échelle logarithmique sur l'axe des ordonnées.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 67cf6a4e650d928860e94c3cddf66ead
  grade: false
  grade_id: cell-65b0d1c5852f7a1d
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "45c1c56e7c633a61bc566246f27b0463", "grade": false, "grade_id": "cell-c8192d6dcd8dfc70", "locked": true, "points": 5, "schema_version": 3, "solution": false, "task": true}}

7. On veut montrer que la suite a un comportement exponentiel à savoir que $|u_n|$ décroît comme $C \mu^n$ avec un certain $\mu \in \, ]0,1[$. En d'autres termes, $\log(|u_n|)$ décroît comme $\log(C)-n\,\log(\mu)$.
- définir une fonction de la forme $A+x\,B$
- faire un ajustement des logarithmes des valeurs absolues de la suite $u_n$ (i.e. un ajustement de $\log(|u_n|)$) à l'aide de la fonction affine et en utilisant `curve_fit` (on rappelle que le logarithme peut être obtenu avec la fonction `np.log`)
- afficher les valeurs des paramètres $A$ et $B$ obtenues par ajustement.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 45e25798f3c5f116fa8e684844d6e6ba
  grade: false
  grade_id: cell-e16caf8dede8772b
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "27ff92adf9e8aaa20f765b54d718c608", "grade": false, "grade_id": "cell-3257084807340b0d", "locked": true, "points": 4, "schema_version": 3, "solution": false, "task": true}}

8. Tracer en fonction de $n$ les valeurs de $\log(|u_n|)$ ainsi que la courbe d'ajustement obtenue.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 1722e1990b763c3bb218d3237fe3ab11
  grade: false
  grade_id: cell-09f076fac293ace4
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "6180c475e2d61e57619f9d6cf53391c4", "grade": false, "grade_id": "cell-b0d47aaa5770d123", "locked": true, "points": 4, "schema_version": 3, "solution": false, "task": true}}

9. Comparer la valeur de `np.exp(B)` avec la valeur de $\beta$ qui définit $h$ et commenter la réponse.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 2275aa99a98f2e5858c0f21789f598f5
  grade: false
  grade_id: cell-c0ea3e26da3b324c
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "96aa1d8cfa47ccd9788e74ec28b3737b", "grade": false, "grade_id": "cell-a611dd674288b8a6", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

# **Exercice 2 : Approximations par polynômes trigonométriques**

On considère la fonction suivante, définie sur l'intervalle $[-\pi, + \pi]$ 
$$f(x) = \frac{\rm{sign\,}(x)}{\sqrt{x^2+1}}$$
où ${\rm sign}$ désigne la fonction signe qui vaut $+1$ si $x>0$, $-1$ si $x<0$ et $0$ si $x=0$.

1. Définir une fonction python `FF(x)` qui en argument entrée prend un réel $x$ et en sortie, rend la valeur de $f(x)$. Pour cela, on utilisera la fonction `np.sign`

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: cc5147e6c62ba64c6b6aba7497074984
  grade: false
  grade_id: cell-c0d29ae5107d8e1c
  locked: false
  schema_version: 3
  solution: true
  task: false
---
def FF(X) :
    return np.sign(X)/np.sqrt(X**2+1)
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "1942dbf2161d39a75d642478a69fb45d", "grade": false, "grade_id": "cell-e6d92ad817291fa8", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

2. Vérifier que l'on a bien
- `FF(0.)` $= 0$
- `FF(np.pi)` $\approx +0.303314$
- `FF(-np.pi)` $\approx -0.303314$

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 604f9f9396937da96a72a4623b8bf39f
  grade: false
  grade_id: cell-bc38c8aa99cae8dc
  locked: false
  schema_version: 3
  solution: true
  task: false
---
print("f(0) =",FF(0),"\nf(pi) =",FF(np.pi),"\nf(-pi)",FF(-np.pi))
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "b05fa7618c027a0ec0c8c1f7af406ae1", "grade": false, "grade_id": "cell-f674cd1abfeb0033", "locked": true, "points": 3, "schema_version": 3, "solution": false, "task": true}}

3. Tracer le graphe de $f(x)$, pour $x$ dans $[-\pi, +\pi]$.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 09a187237ff9fa9f23778d5870c6aca6
  grade: false
  grade_id: cell-5cf265ac57acada6
  locked: false
  schema_version: 3
  solution: true
  task: false
---
Xmin = -np.pi
Xmax = np.pi
npoints = 200
step_size = (Xmax-Xmin)/npoints
X_list= []
FF_list = []
for i in range(npoints) :
    X = Xmin + i * step_size
    X_list.append(X)
    FF_list.append(FF(X))

fig = plt.figure()
plt.plot(X_list,FF_list)
plt.grid(True)
plt.show()
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "f80056cef085e708b95b1aa1813b8821", "grade": false, "grade_id": "cell-cfa02b84af49a520", "locked": true, "points": 5, "schema_version": 3, "solution": false, "task": true}}

4. Nous définissons les coefficients $b_k$ réels suivants, définis pour $k$ entier naturel
$$b_k = \frac{1}{\pi}\int_{-\pi}^{+\pi} f(x) \sin(k x) \,{\rm d} x$$

Écrire une fonction python `coeff(k)` qui prend l'entier $k$ en argument d'entrée et rend en sortie la valeur du coefficient $b_k$. 

**Recommandations :**
- Pour cela, il est conseillé d'utiliser `trapz` plutôt que `quad`. En effet, il sera compliqué d'avoir un résultat précis avec `quad` lorsque $k$ deviendra grand (en fin d'exercice). 
- Pour $k$ donné, on discrétisera alors l'intervalle d'intégration $[-\pi, +\pi]$ en `100*k` sous-intervalles pour avoir un résultat précis. Pour le cas particulier `k=0`, on pourra soit retourner directement la valeur zéro, soit prendre simplement 100 sous-intervalles de discrétisation.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 5fca58d19f5ab419474e84df2bfdb92d
  grade: false
  grade_id: cell-24c1c59fa8e83b56
  locked: false
  schema_version: 3
  solution: true
  task: false
---
from scipy import integrate
from scipy.integrate import trapezoid as trapz


def coeff(k) :
    if k == 0 :
        return 0
    else : 
        X = np.linspace(-np.pi, np.pi, 100*k)
        return (1/np.pi)*(trapz(FF(X)*np.sin(k*X)))
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "7bf57d6884302269e0944ae3544afb36", "grade": false, "grade_id": "cell-9bf53c0176a5a4a4", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

5. Vérifier que l'on a
- `coeff(0)` $= 0.$
- `coeff(1)` $\approx 0.72887$
- `coeff(10)` $\approx 0.045085$

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: a3f2169150700d202cfd470b10183d12
  grade: false
  grade_id: cell-e58f2dad6533b207
  locked: false
  schema_version: 3
  solution: true
  task: false
---
print("coeff(0) =",coeff(0),"\ncoeff(1) =",coeff(1),"\ncoeff(10)",coeff(10))
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "498f54884f678d8f48c6d77b89d59465", "grade": false, "grade_id": "cell-14f09ad15a5477ba", "locked": true, "points": 3, "schema_version": 3, "solution": false, "task": true}}

6. On souhaite calculer les coefficients $b_k$ pour $k$ entre $0$ et `Kmax`
- Remplir un tableau `TABcoeff` contenant les `Kmax+1` valeurs de $b_k$.
On pourra choisir `Kmax`=10 dans un premier temps

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 786ea8ad434c7c9f08b91a044254e8e3
  grade: false
  grade_id: cell-e089424db683fa59
  locked: false
  schema_version: 3
  solution: true
  task: false
---
TABcoeff
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "b8ffb65c5bd10fef91203264a37fd60b", "grade": false, "grade_id": "cell-dda13941215496d3", "locked": true, "points": 5, "schema_version": 3, "solution": false, "task": true}}

On se donne un réel $x$ dans $[-\pi, +\pi]$. On définit maintenant la somme suivante
$$S(x) = \sum_{k=0}^{k=K_{\max}} b_k \,\sin(k\, x)$$

On rappelle que la valeur des $b_k$ est stockée dans le tableau `TABcoeff`.


7. Écrire une fonction `Serie(x, TABcoeff)` qui prend en argument un réel $x$ et le tableau `TABcoeff` et qui calcule la valeur de $S(x)$ définie juste au-dessus.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 3fd3943539deeda6713edf8cc42a637f
  grade: false
  grade_id: cell-60107cabb55211ca
  locked: false
  schema_version: 3
  solution: true
  task: false
---
def Serie(x, TABcoeff) :
    return 
for k in range(11) :
    
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "e614feae2f7a6a47b44842b7fc3562e1", "grade": false, "grade_id": "cell-7e363b41dc795c00", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

8. Vérifier que pour `Kmax = 10`, `x= 1.`, et après calcul de `TABcoeff` (cf. question 6.), on a 
- `serie(1., TABcoeff)` $\approx 0.75074$

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: d0d7a5dc8d2cbd6f991c0f9bb5909dc5
  grade: false
  grade_id: cell-9f34915afe59216b
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "3c69274720fbaf56ed0caf4039c8f630", "grade": false, "grade_id": "cell-98c7bee455cb0251", "locked": true, "points": 5, "schema_version": 3, "solution": false, "task": true}}

9. Pour `Kmax` donné, en ayant calculé `TABcoeff`, tracer sur $[-\pi, +\pi]$ le graphe de `serie(x, TABcoeff)` et le superposer à celui de $f(x)$.

On pourra commencer par `Kmax = 20` et pour les graphes, on prendra un nombre de points de l'ordre de `100*Kmax`

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: a6d34fb9d7f42d43633f307376548be2
  grade: false
  grade_id: cell-f7cef8001922cd57
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "facf96edd7acdf9218880b61361c9d14", "grade": false, "grade_id": "cell-a21c916c9653ed08", "locked": true, "points": 3, "schema_version": 3, "solution": false, "task": true}}

10. En zéro, $f$ est discontinue et l'on constate que la somme `serie(x, TABcoeff)` présente des oscillations marquées au voisinage de zéro. 

- Calculer le maximum de `serie(x, TABcoeff)` à partir des points que vous venez d'utiliser

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 6eb1bc04d76a165aac31f205bc2421f0
  grade: false
  grade_id: cell-60977fb2522c18c3
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "04d427cb2bbbc8bd32a23910da265095", "grade": false, "grade_id": "cell-98075ad07c7d9b16", "locked": true, "points": 5, "schema_version": 3, "solution": false, "task": true}}

11. Montrer numériquement que lorsque que `Kmax` devient grand (prendre par exemple `Kmax = 200`), le maximum de `serie(x, TABcoeff)` devient proche de la valeur $1.179...$

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 98106266867ba5e7253e83fc48fb6443
  grade: false
  grade_id: cell-8d53d9f01c559dbe
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "9524d461ec0d4881469eb7c5ddbfd265", "grade": false, "grade_id": "cell-5fbaf0426c22e8a4", "locked": true, "schema_version": 3, "solution": false, "task": false}}

# **Exercice 3 : Diffusion isotrope de la lumière**

Dans cet exercice, nous cherchons à simuler la propagation des photons (particules composant la lumière) à travers un milieu composé de particules. Le but est de trouver la distribution des angles $\theta_f$ entre la direction de chaque photon en entrée et sa direction en sortie du milieu. Sauf cas très particulier, il est nécéssaire d'utiliser une méthode se basant sur l'aléatoire pour étudier ce problème. C'est pourquoi nous utiliserons ici la méthode de Monte Carlo. 

Le milieu diffusif est compris entre deux plans parallèles de longueurs infinies qui sont perpendiculaires à la direction d'entrée des photons. Pour tous les photons nous considérerons que l'angle d'entrée du photons est $\theta_i=0\,{\rm rad}$, c'est à dire $\mu_i=\cos(\theta_i)=1$.

![schema](schema_exo_examen.png "schema")

Le milieu diffusif est caractérisé par son épaisseur optique, que l'on note $\tau_{\rm max}$. Cette quantité traduit la probabilité $b$ qu'un photon interagisse avec au moins une particule du milieu avant d'en sortir 
$$ b=1-{\rm exp}(-\tau_{\rm max})\,. $$

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "0c896e51da08d0c0ad76c28500a6d4ec", "grade": false, "grade_id": "cell-d30a216ff6d4b614", "locked": true, "points": 4, "schema_version": 3, "solution": false, "task": true}}

1. Définir une fonction `b(t_max)` qui calcule cette probabilité en fonction de $\tau_{\rm max}$. Puis, tracer cette fonction pour $\tau_{max}\in[0,10]$.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 71510e3215f7ec3eb8d2ba7bb96fd263
  grade: false
  grade_id: cell-ca357752443c4cb7
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "75f0ee8e2abd3a03c7a6e396c1e308d0", "grade": false, "grade_id": "cell-30399f879d972fe7", "locked": true, "schema_version": 3, "solution": false, "task": false}}

Si $\tau_{\rm max}$ est très petit devant 1, alors la majorité des photons que nous simulons traversent le milieu sans diffuser. Ces photons non diffusés ne nous intéressent pas et vont nous coûter des ressources de calcul inutilement. 
Une astuce pour ne traiter que des photons diffusés au moins une fois est d'utiliser une probabilité conditionnelle : la probabilité, pour un photon qui a diffusé au moins une fois entre $0$ et $\tau_{max}$, que la première diffusion ait eu lieu à la profondeur $\tau$ peut s'écrire:
$$ U(\tau) = \frac{1-{\rm exp}(-\tau)}{b}\,, $$
Cette probabilité a alors une distribution uniforme entre $0$ et $1$. On peut calculer la profondeur $\tau$ de l'interaction en fonction de $U(\tau)$, tirée au hasard entre $0$ et $1$:
$$\tau=-\ln(1-bU)\,.$$

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "8657eb1a5509a9ac0be6dc3c6ef59ea6", "grade": false, "grade_id": "cell-9a5f28c502a3480f", "locked": true, "points": 3, "schema_version": 3, "solution": false, "task": true}}

2. Écrire une fonction `source(t_max)` qui calcule $\tau$, avec $U$ qui sera un nombre tiré au hasard entre 0 et 1 à partir d'une loi uniforme.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 4ce0922fdd39879adac5c96965525c97
  grade: false
  grade_id: cell-d2d1145604fe46c3
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "c76debea18fa7fb759c79fad4d4d85ab", "grade": false, "grade_id": "cell-fd992291e0557ead", "locked": true, "schema_version": 3, "solution": false, "task": false}}

Si le photon n’est pas sorti, c’est-à-dire, si $\tau < t_{\max}$, après qu’il a diffusé une première fois, nous pouvons calculer le cosinus de l'angle de diffusion $\mu=\cos{\theta}\,.$ On considèrera $\mu$ comme une variable aléatoire de probabilité uniforme entre $-1$ et $1$.

Nous voulons aussi savoir si le photon va diffuser une seconde fois avant de sortir du milieu. De façon similaire à la question précédente, la probabilité qu'il y ait une nouvelle diffusion est $$U'=\exp(-s)\,,$$ où $s$ est la nouvelle distance de pénétration après la diffusion précédente. La distance de pénétration totale est donc $$\tau'=\tau + s\mu\,.$$

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "ef26689a336eba7f45f2bf5b422b71f1", "grade": false, "grade_id": "cell-a7b7fc5960b2624b", "locked": true, "points": 3, "schema_version": 3, "solution": false, "task": true}}

3. Écrire une fonction `new_diff(tau)` qui renvoie $\mu$ , cosinus de l'angle de la diffusion, et $\tau'$, profondeur à laquelle a lieu la diffusion suivante, où $U'$ est un nombre tiré au hasard entre 0 et 1 à partir d'une loi uniforme.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 0c1828b6a2626e731280cb3992c95dfc
  grade: false
  grade_id: cell-61703f0ef74bd26f
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "d90ba21ab5faaff95890e8e4f2e9df5a", "grade": false, "grade_id": "cell-f04a95a0cd8e783c", "locked": true, "schema_version": 3, "solution": false, "task": false}}

Après le premier calcul de $\tau$, et à chaque nouvelle valeur de $\tau'$ de la distance de
pénétration totale après une nouvelle diffusion, il suffit de la comparer avec $\tau_{\rm max}$ pour savoir si cette nouvelle diffusion a vraiment eu lieu ou si le photon est sorti avant : 
- Si $\tau'>\tau_{\max}$ ou $\tau'<0$, alors le photon est sorti du milieu. On enregistre le cosinus de l'angle de sortie du photon $\mu_f=\cos(\theta_f)$, qui est simplement la valeur de cette variable avant cette « non-diffusion ».
- Sinon, le photon est effectivement diffusé une fois de plus. Il faut donc calculer le cosinus du nouvel de angle diffusion $\mu'$ et recalculer une nouvelle valeur de la distance de pénétration totale $\tau'$, comme à la question précédente.
- Lors de la première étape, pour simuler l’entrée du photon dans le milieu on prendra $\mu_f=1$.

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "7687df76b286865886e43bb05022eb51", "grade": false, "grade_id": "cell-2f3626880e21126e", "locked": true, "points": 4, "schema_version": 3, "solution": false, "task": true}}

4. En utilisant les deux fonctions définies précédemment et la boucle appropriée, écrire une fonction `photon_path(t_max)` qui calcule la trajectoire du photon tant qu'il est dans le milieu et renvoie $\mu_f$.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 18b35663c2224ae3cccdda59161221db
  grade: false
  grade_id: cell-5af334db8b8b4ec2
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "17ed6bdc081ed0e1185ce439ca743954", "grade": false, "grade_id": "cell-33310c334978b46c", "locked": true, "schema_version": 3, "solution": false, "task": false}}

Nous savons maintenant simuler le parcours d'un photon dans le milieu. Comme nous cherchons la distribution des angles de sortie des photons, il nous faut simuler la diffusion d'un grand nombre de photons.

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "d3723be6a0b51264d656cc30aee44792", "grade": false, "grade_id": "cell-e430956496c5ea5d", "locked": true, "points": 5, "schema_version": 3, "solution": false, "task": true}}

5. En utilisant la fonction précédente, écrire un programme qui trace un histogramme des angles de diffusions $\theta_f$ pour chacune des valeurs de $\tau_{\rm max}$ dans $\{0.01,1,10\}$ en simulant la diffusion de $N_{\rm photon}=10^5$ photons. Commenter les figures obtenues.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: faeadaf74d16be4009974440802ad715
  grade: false
  grade_id: cell-19d7f9af7fd817e8
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "f2c7cb4feda4a2245aabb4dbb451259e", "grade": false, "grade_id": "cell-c98b03a037e89f54", "locked": true, "schema_version": 3, "solution": false, "task": false}}

Les histogrammes de la question précédente donnent déjà une bonne vision de la distribution des angles de diffusions $\theta_f$. Néanmoins, cette distribution est habituellement représentée par ce que l'on appelle une « fonction de phase », dont l'expression approximée est $$ P_{\theta}(\mu_f)\approx \frac{N_{\rm phase}}{2 N_{\rm photon}}\times N_k(\mu_f)\,,$$
où $N_{\rm phase}$ est le nombre d'éléments dans le tableau qui représente votre fonction de phase (que l'on nommera tableau de phase) et $N_k$ est une fonction comptant le nombre de photons dans chaque intervalle de $\mu_f$ d'angle $[-1+(k-1)\Delta\mu_f,-1+k\Delta\mu_f]$, où $\Delta\mu_f=2/N_{\rm phase}$ est le pas de discrétisation de $\mu_f$. $k$ correspond alors à un indice dans le tableau représentant la fonction $N_k$.

Comme $N_{\rm phase}$ et $N_{\rm photon}$ sont connus, il suffit donc de calculer le tableau représentant $N_k$. Pour cela, il faut d'abord déterminer à quel indice $k$ correspond le cosinus d'un angle de diffusion $\mu_f$. Nous utiliserons cette formule $$ k={\rm Floor}\left(\frac{\mu_f+1}{\Delta \mu_f}\right)+1\,.$$

$\rm Floor$ désigne la fonction partie entière, qui s'obtient avec `np.floor`

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "45be00d16402ce9bf4e144fefdb67d19", "grade": false, "grade_id": "cell-052d27cb5ed3502b", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

6. Écrire une fonction `index_phase(mu_f,delta_mu)` qui renvoie l'indice du « tableau de phase » correspondant à un angle $\mu$.

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 40dfcc0807478a8f84492c22f975e598
  grade: false
  grade_id: cell-a56ea670b25c5ea6
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "71887fcf86006409c42845bb44e9769f", "grade": false, "grade_id": "cell-6498b7259472e7d0", "locked": true, "schema_version": 3, "solution": false, "task": false}}

Maintenant qu'on a l'indice $k$ associé à l'angle de sortie $\mu_f$ d'un photon, il faut mettre à jour le nombre de photons dans la case d'indice $k$ du tableau représentant $N_k$.

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "bc95f549ca73958a8e082e2d2b0c9c5d", "grade": false, "grade_id": "cell-9870ef6e4aeae665", "locked": true, "points": 4, "schema_version": 3, "solution": false, "task": true}}

7. En utilisant la fonction précédente, écrire une fonction `update_Nk(Nk_tab,mu_f,delta_mu)` qui met à jour le nombre tableau associé à la fonction $N_k$, noté `Nk_tab`.

**Dans ce cas, nous vous fournissons une solution, mais l'enseignant qui l'a préparée n'a pas été assez prudent et les résultats peuvent être incorrects. Votre tâche consiste à corriger les erreurs et à vérifier la réponse.**

Copiez la solution fournie ci-dessous dans la cellule suivante et corrigez les erreurs repérées.

```python
def update_Nk(Nk_tab,mu_f,delta_mu):
   k=index_phase(mu,delta_mu)
   Nk_tab[k]+=1
   return k
```

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: a37e0087c52c07e76c04ee8ee6f26979
  grade: false
  grade_id: cell-ad7e1a9b79f04052
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "536327c5ce797108354e77bce6234bc4", "grade": false, "grade_id": "cell-e73fc8ef05a2e5c8", "locked": true, "points": 6, "schema_version": 3, "solution": false, "task": true}}

8. En utilisant les fonctions précédentes, écrire la fonction `phase(t_max,N_phase,N_photon)` qui calcule la fonction de phase. Tracer ensuite le diagramme polaire de la fonction de phase $P_{\theta}$ et son symétrique pour $\tau_{\rm max}\in\{0.01,1,10\}$ et $N_{\rm photon}=10^5$. Pour cela, on utiliseras la commande `plt.axes(projection='polar')`. Commenter les figures obtenues.

**Dans ce cas, nous vous fournissons une solution, mais l'enseignant qui l'a préparée n'a pas été assez prudent et les résultats peuvent être incorrects. Votre tâche consiste à corriger les erreurs et à vérifier la réponse.**

Copiez la solution fournie ci-dessous dans la cellule suivante et corrigez les erreurs repérées.

```python
N_phases=200
N_photon=100000

def phase(t_max,N_phase=N_phase,N_photon=N_photon):
    Nk_tab=np.zeros(N_phase)
    delta_mu=1/2*N_phase
    for i in range(N_photon):
        mu=photon_path(t_max)
        Nk_tab=update_Nk(Nk_tab,mu,delta_mu)
    return Nk_tab*N_photon/(2*N_phase)

theta_tab=np.arccos(np.linspace(-1,1,N_phase))
for t_max in [0.01,1,10]:
    plt.figure()
    plt.axes(projection='polar')
    plt.plot(theta_tab,phase(t_max),c='k')
    plt.plot(-theta_tab,phase(t_max),ls='--',c='k')
    plt.suptitle(r'$\tau_{\rm max}=$'+str(t_max))
```

```{code-cell} ipython3
---
deletable: false
nbgrader:
  cell_type: code
  checksum: 3655344d9e4e74c7bd70ef86139ef61d
  grade: false
  grade_id: cell-6f3d5274953dc2de
  locked: false
  schema_version: 3
  solution: true
  task: false
---
#LA REPONSE ICI
```

+++ {"deletable": false, "editable": false, "nbgrader": {"cell_type": "markdown", "checksum": "767f463e1af59557adba784b6bd0ad57", "grade": false, "grade_id": "cell-6a2f2f2eb50d8b9b", "locked": true, "points": 2, "schema_version": 3, "solution": false, "task": true}}

## **Qualité du code (2 points)**

- Le code est-il bien commenté ?
- Les variables ont des noms explicites et clairs ?
