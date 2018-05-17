# TEXT NOT READY!

# Introduction

In order to describe the time dependent behaviour of magnetic moments in an effective field, we use the magnetization dynamics. 

The dynamics of the magnetic moments is described with the Landau-Lifschitz (LL) or Landau-Lifschitz-Gilbert (LLG) equation, which are classical equations of motion based on a quantum mechanical spin system. The two equations differ in the describtion of the damping.

# Magnetic moment in an effective field
First, we will derive the classical LL(G) equation based on a quantum spin system for a magnetic moment **M** in an effective field **H**<sub>*i*,eff</sub>, first without, then with damping. After we will show how thermal noise is included, then, a electric current is also considered within the spin transfer torque model.

## Without damping
The quantum mechanical equation of motion of the expectation value &#60;**S**&#62; of for a single spin **S** is given by 

*i&hbar;* d/d*t* &lt;**S**&gt;(*t*) = <[**S**,*&Hcirc;*(**S**,*t*)]>, 

where *&Hcirc;*(**S**,*t*) is the Hamilton operator.

We now apply the following aspects:
-	For isotropic Hamiltonian holds: <[**S**,*&Hcirc;*]> = -*i&hbar;* <**S** &times;*&part; &Hcirc;/&part;* **S**>
-	Transition from quantum mechanical to classical equation of motion via Ehrenfest theorem: **s** = <**S**> and *&Hcirc;* = <*H*>
-	Spin **s** and normalized magnetic moment **m**<sub>*i*</sub> = **&mu;**<sub>*i*</sub> */&mu;*<sub>*s*</sub> (**&mu;**<sub>*i*</sub>: magnetic moment, *&mu;*<sub>*s*</sub>: absolute value of **&mu;**<sub>*i*</sub>) are connected via the gyromaganetic ratio: **s**<sub>*i*</sub> = - **M**<sub>*i*</sub>/*&gamma;* = - *&mu;*<sub>*s*</sub>**m**<sub>*i*</sub>/*&gamma;* (here, *&gamma;* is the absolute value of the gyromagnetic ratio)
-	For the effective magnetic field holds:**H**<sub>*i*,eff</sub>  = -(*&part;H* / *&part;* **m**<sub>*i*</sub>)

This yields the LL equation without damping:

*&part;* **m**<sub>*i*</sub> / *&part;t* = -*&gamma;*/*&mu;*<sub>*s*</sub> **m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub>  

So the magnetic moment **m**<sub>*i*</sub> precesses around the effective field **H**<sub>*i*,eff</sub> without changing its length. 

## With damping
### LL equation
The undamped LL equation can be extended by a phenomenological damping term which yiels the LL equation: 

*&part;* **m**<sub>*i*</sub> / *&part;t* = -*&gamma;*/*&mu;*<sub>*s*</sub> **m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub> - &alpha;<sub>LL</sub>/*&mu;*<sub>*s*</sub> **m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub>)

The first term on the right side is the precession term (blue arrow in the following figure) the second term is the damping term (red arrow in the following figure) of the magnetic moments into the direction of the effective field. 

<img src="https://www.sinova-group.physik.uni-mainz.de/files/2018/05/Bildschirmfoto-2018-05-09-um-16.56.17.png" width="350">


For very large damping terms &alpha;<sub>LL</sub>, the LL equation yield wrong results.
Therefore, the LLG equation with another damping term can be used. 

### LLG equation
In order to avoid the wrong results for &alpha;<sub>LL</sub> &rarr; &infin;, the following Gilbert equation was proposed:

*&part;* **m**<sub>*i*</sub> / *&part;t* = -*&gamma;*/*&mu;*<sub>*s*</sub> **m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub> + &alpha;(**m**<sub>*i*</sub> &times; *&part;* **m**<sub>*i*</sub> / *&part;t*) ,

where &alpha; is the Gilbert damping constant. The damping term is here dependent on the derivation of the magnetic moment with time (*&part;* **m**<sub>*i*</sub> / *&part;t*). 

It can be shown, that this equation can be transformed into a LL like form, which is then called the LLG equation: 

*&part;* **m**<sub>*i*</sub> / *&part;t* = - <sup>&gamma;</sup>/<sub>(1+&alpha;<sup>2</sup>)*&mu;*<sub>*s*</sub></sub> **m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub> - <sup>&gamma;&alpha;</sup>/<sub>(1+&alpha;<sup>2</sup>)</sub> **m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub>)

The difference between the LL and LLG equation is small for &alpha;<<1.

In the case of the LLG equation, the damping also influences the precession. 

For small damping &alpha;<sup>2</sup> is negligible, and with &alpha;<sub>LL</sub> = &gamma;&alpha; the LL and LLG are the same. 

In the following, we will show, how the Gilbert equation is transformed to the LLG equation. 

### Transformation of Gilbert equation to LLG equation

We start from Gilbert equation. Each side of the LLG must be multiplied by **m**<sub>*i*</sub> &times;. This gives:

**m**<sub>*i*</sub> &times; *&part;* **m**<sub>*i*</sub> / *&part;t* = - *&gamma;*/*&mu;*<sub>*s*</sub> **m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub>) + &alpha;**m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; *&part;* **m**<sub>*i*</sub> / *&part;t*), 

This (**m**<sub>*i*</sub> &times; *&part;* **m**<sub>*i*</sub> / *&part;t* ) can now be replaced in the Gilbert equation and all parts with a time derivative can be put on one side. 

*&part;* **m**<sub>*i*</sub> / *&part;t* - &alpha;<sup>*2*</sup>**m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; *&part;* **m**<sub>*i*</sub> / *&part;t*)= - &gamma;/*&mu;*<sub>*s*</sub> (**m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub>) - &gamma;&alpha;/*&mu;*<sub>*s*</sub>**m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub>)

With the Leibniz rule for double cross product, **m**<sub>*i*</sub><sup>*2*</sup> = 1 and **m**<sub>*i*</sub> &times; *&part;* **m**<sub>*i*</sub> / *&part;t* = 0 we yield the LLG equation.

## Thermal excitations

To include the temperature, an effective noise **&zeta;**<sub>*i*</sub> is included to the effective field **H**<sub>*i*,eff</sub>. 
It follows the stochastic LLG equation:

*&part;* **m**<sub>*i*</sub> / *&part;t* = - <sup>&gamma;</sup>/<sub>(1+&alpha;<sup>2</sup>)*&mu;*<sub>*s*</sub></sub> **m**<sub>*i*</sub> &times; [**H**<sub>*i*,eff</sub>+**&zeta;**<sub>*i*</sub>] - <sup>&gamma;&alpha;</sup>/<sub>(1+&alpha;<sup>2</sup>)</sub> **m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; [**H**<sub>*i*,eff</sub>+**&zeta;**<sub>*i*</sub>])

The noise is a white noise with:
<**&zeta;**<sub>*i*</sub>> = 0.

## With electric current

When an eclectic current is applied to the magnetic system, the spins of the charge carriers interact with the local magnetization.  Due to the conservation of angular momentum. This yield the spin transfer torque effect. A current can be used for example to move domain walls. 

To include the effect of an electric current to the dynamic of an magnetic moment in an effective field, the LL, Gilbert and LLG equations can be extended with two terms, describing the adiabatic and non-adiabatic spin transfer torque effects. 

### Adiabatic spin torque effect

The adiabatic spin torque effect describes the spin polarised current parallel to the change of the magnetization in a domain wall (for example both along the x-direction).

We assume in this adiabatic assumption, that the spins of the spin current are always along the local magnetization. As the local magnetization is changing along x, the x-component of the spin current density *j<sub>x</sub>* is also changing in space. Due to the conservation of angular momentum, the local magnetization exerts a torque.

With the effective spin current *u<sub>x</sub> = j<sub>x</sub> / M<sub>s</sub>*, the change of magnetization with time is for the general case (any direction of spin current)

&part;**m**/&part;*t*  = - (**u** &bull; **&nabla;**)**S**

### Non-adiabatic spin torque effect

The non-adiabatic spin transfer torque term describes the contributions of the spin transfer torque effect of the electron spins which are not parallel to the change of the magnetization in a domain wall. Its contribution to the LL equation is

&part;**m**/&part;*t*  = *&beta;* **S** &times; (**u** &bull; **&nabla;**)**S** ,

where *&beta;* is a non-adiabatic factor. 

### Equations of motion

With the adiabatic and non-adiabatic term all spin orbit torque effects can be described. 

The equations of motion which describe the dynamics of a magnetic moment in an effective field are now:

LL equation:

*&part;* **m**<sub>*i*</sub> / *&part;t* = - *&gamma;*/*&mu;*<sub>*s*</sub> **m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub> - &alpha;<sub>LL</sub>/*&mu;*<sub>*s*</sub> **m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub>) - (**u** &bull; **&nabla;**)**S** + *&beta;*<sub>LL</sub> **S** &times; (**u** &bull; **&nabla;**)**S**

Gilbert equation:

*&part;* **m**<sub>*i*</sub> / *&part;t* = - *&gamma;*/*&mu;*<sub>*s*</sub> **m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub> + &alpha;(**m**<sub>*i*</sub> &times; *&part;* **m**<sub>*i*</sub> / *&part;t*) - (**u** &bull; **&nabla;**)**S** + *&beta;* **S** &times; (**u** &bull; **&nabla;**)**S** ,

LLG equation:

*&part;* **m**<sub>*i*</sub> / *&part;t* = - <sup>&gamma;</sup>/<sub>(1+&alpha;<sup>2</sup>)*&mu;*<sub>*s*</sub></sub> **m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub> - <sup>&gamma;&alpha;</sup>/<sub>(1+&alpha;<sup>2</sup>)</sub> **m**<sub>*i*</sub> &times; (**m**<sub>*i*</sub> &times; **H**<sub>*i*,eff</sub>) - <sup>(1+&beta;&alpha;)</sup>/<sub>(1+&alpha;<sup>2</sup>)</sub> (**u** &bull; **&nabla;**)**S** + <sup>(&alpha;-&beta;)</sup>/<sub>(1+&alpha;<sup>2</sup>)</sub> **S** &times; (**u** &bull; **&nabla;**)**S** 

<!--

This is another way of writing the LL(G) equation, with other definitions of the prefactors. 

## How to convert from LL to LLG

To convert the LL to the LLG, we start from the LLG. Each side of the LLG must be multiplied by *M &times;*. This gives:

*&hbar; (M &times; dM/dt)= M &times; (M &times; B) + &alpha; M &times; (M &times; dM/dt)*

This equation can be replaced in the LLG equation

*&hbar; dM/dt = (M &times; B) + &alpha; / &hbar; (M &times; (M &times; B) + &alpha; M &times; (M &times; dM/dt))*

Ce qui conduit à

*(&hbar;^2 + &alpha;^2) dM/dt= &hbar; (M &times; B) + &alpha; (M &times; (M &times; B)

# From the Landau Lifschitz (LL) to the Landau Lifschitz Gilbert (LLG) equation

In the classical approximation of the magnetization, the dynamics of magnetic moments is governed by the Landau Lifschitz equation:

*&hbar; dM/dt= (M &times; B) + &alpha; M &times; (M &times; B)*

where *&alpha;* is the damping. The LL equation is easy to code and it is desirable to code things that way.

In order to correct the dynamics for high values of the damping, the LLG equation is used:

*&hbar; dM/dt= (M &times; B) + &alpha; (M &times; dM/dt)*

Usually, the LL equation is extended by the temperature or by the torque and has to be rewritten as LLG.-->


# Numerical integration methods

The equations of motions are differential equations of the form: 

*d*/*dt* *x*(*t*) = *f*(*x*(*t*),*t*) ,

where *x* is the unknown factor which can be a scalar or vectorial function. Such a differential equation can be displayed in the integral representation:

*x*(*t*) = *x*<sub>0</sub> + &int;<sub>*t*<sub>0</sub></sub><sup>t</sup> *f*(*x*(*t*'),*t*')*dt*' .

This differential equation can be solved (integrated) numerically.

To integrate the differential equation numerically, the time interval *T* = [*t*<sub>0</sub>,*t*] has to be discretized to *T* = {*t*<sub>0</sub>,*t*<sub>1</sub>,...,*t*<sub>N</sub>} with the time steps &Delta;*t* = *t*<sub>*i*+1</sub>,*t*<sub>*i*</sub>.

In the following, different procedures to solve this equations are explained, where all of them only include the previous point *x*<sub>*i*</sub>.
They all follow the approximation instruction: 

*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> &Phi;

where &Phi; is the increment function. This instruction can be subdivided into:

** Explicit one step process:**<br>
*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> &Phi;(*x*<sub>*i*</sub>,*t*<sub>*i*</sub>) , 

where &Phi;(*x*<sub>*i*</sub>,*t*<sub>*i*</sub>) depends only on *x*<sub>*i*</sub> and *t*<sub>*i*</sub>.

** Implicit one step process:**<br>
*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> &Phi;(*x*<sub>*i*</sub>,*x*<sub>*i*+1</sub>,*t*<sub>*i*</sub>) , 

where &Phi;(*x*<sub>*i*</sub>,*t*<sub>*i*</sub>) depends on *x*<sub>*i*</sub>, *t*<sub>*i*</sub> and also on the next (unknown) element *x*<sub>*i*+1</sub>. Such implicit methods have to be solved for *x*<sub>*i*+1</sub> before it can be calculated.

** More step process:**<br>
*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> &Phi;(*x*<sub>*0*</sub>,*x*<sub>*1*</sub>,...,*x*<sub>*i*</sub>,*x*<sub>*i*+1</sub>,*t*<sub>*i*</sub>) , 

where &Phi;(*x*<sub>*i*</sub>,*t*<sub>*i*</sub>) depends on *x*<sub>*i*</sub>, *t*<sub>*i*</sub>, the next (unknown) element *x*<sub>*i*+1</sub> and previous elements *x*<sub>*0*</sub>,*x*<sub>*1*</sub>,... .


## Euler method

The simplest method to integrate a differential equation is the Euler method. Here, the slope f(*x*<sub>*i*</sub>) at position *x*<sub>*i*</sub>, which is given by the differential equation
is taken into account. <br>
The explizit Euler method with &Phi;(*x*<sub>*i*</sub>,*t*<sub>*i*</sub>) = f(*x*<sub>*i*</sub>) is: 

*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> f(*x*<sub>*i*</sub>) .

The problem of explizit one step processes is, that these methods can show an instability. Another possibility is the implicit Euler method with &Phi;(*x*<sub>*i*</sub>,*t*<sub>*i*</sub>) = f(*x*<sub>*i*+1</sub>), which yield

*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> f(*x*<sub>*i*+1</sub>) .

A sketch of the two methods is shown in the following graph. On the left, the explicit Euler method, and on the right, the implicit Euler method is shown. 

<img src="https://www.sinova-group.physik.uni-mainz.de/files/2018/05/Bildschirmfoto-2018-05-16-um-13.50.25.png" width="700">


## Midpoint method

In the midpoint method the explicit and implicit Euler methods are combined. <br>
With &Phi; = (f(*x*<sub>*i*</sub>) + f(*x*<sub>*i*+1</sub>))/2 this yields

*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> (f(*x*<sub>*i*+1</sub>) + f(*x*<sub>*i*+1</sub>))/2

so a average slope is calculated and taken into account. A sketch can be seen in the following graph.

<img src="https://www.sinova-group.physik.uni-mainz.de/files/2018/05/Bildschirmfoto-2018-05-16-um-14.26.21.png" width="450">


## Heun method

In this method is similar to the midpoint method, but *x*<sub>*i*+1</sub> is first calculated with the explicit Euler method (*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> f(*x*<sub>*i*</sub>)), so &Phi; = (f(*x*<sub>*i*</sub>) + f(*x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> f(*x*<sub>*i*</sub>)))/2. With this, the Heun method is a explicit one step method with the calculation specification:

*x*<sub>*i*+1</sub> = *x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> (f(*x*<sub>*i*</sub>) + f(*x*<sub>*i*</sub> + &Delta;*t*<sub>*i*</sub> f(*x*<sub>*i*</sub>)))/2

A sketch can be seen in the following graph.

<img src="https://www.sinova-group.physik.uni-mainz.de/files/2018/05/Bildschirmfoto-2018-05-16-um-14.42.36.png" width="450">


## Semi-implicit method B (SIB)
This method after Mentik et al. (2010) was proposed to solve the LL equation.

In the SIB method, two steps are made, a predicator step (first rough estimation of the integration) and a corrector step, which includes the predicator step.

In the predictor step, the midpoint method is applied, but the implicit calculation of the effective field is replaced by an explicit one 

**H**<sub>*j*,eff</sub> ((X<sub>*j*</sub>+ X<sub>*j*+1</sub>)/2) ->**H**<sub>*j*,eff</sub> (X<sub>*j*</sub>)

where different magnetic moments are now indicated by *j*. 

In the corrector step, again the midpoint method is applied and but now, the effective field is calculated from the starting point and the predictor point.

**H**<sub>*j*,eff</sub> ((X<sub>*j*</sub>+ X<sub>*j*+1</sub>)/2) ->**H**<sub>*j*,eff</sub> ((X<sub>*j*</sub>+ X<sub>predictor</sub>)/2

A sketch of the predictor (left) and corrector (right) step is shown in the figure below. 

<img src="https://www.sinova-group.physik.uni-mainz.de/files/2018/05/Bildschirmfoto-2018-05-16-um-15.22.19.png" width="700">

# Further reading: 

* C. Schieback, PhD thesis (2010)
* S. von Malottki, Master’s thesis (2016)
* Mentink et al., Journal of Physics: Condensed Matter **22**, 17(2010)