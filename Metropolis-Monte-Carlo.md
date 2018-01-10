### Theory
A Monte-Carlo (MC) algorithms are using random numbers. One of the most famous examples for a MC-simulation is the calculation of π, which you can find on the internet. 

The goal of theoretical investigations using MC simulations of thermic systems is to calculate the expectation value of the energy and other thermodynamically quantities depending on temperature.
In order to calculate this numerically, all possible states in a Boltzmann distribution have to be taken into account and the expectation value of your observable A is *⟨A⟩ = ∑ A<sub>n</sub> e<sup>-βE<sub>n</sub>*, where *E<sub>n</sub>* is the energy of state *X<sub>n</sub>*, *A<sub>n</sub>* the value of *A* in state *X<sub>n</sub>* and *β=1/k<sub>B</sub>T*. This needs an enormous calculation effort. 

The idea of MC simulations is to take only into account the states with the highest probability and have the highest contribution to the expectation value. But of course in doing so, one takes into account a certain uncertainty. 
At low temperature, the system stays most of the time in states of low energy. To consider this fact, the states are chosen with the Boltzmann probability *p<sub>n</sub> = 1/Z e<sup>−βEn</sup>*. If you have chosen your *N* states *X<sub>i</sub>* like that (how to do it, see below), and calculate the value *A<sub>i</sub>* of your observable in this state, you can calculate the estimated value with: *A<sub>i</sub> = ∑<sub>i</sub> A<sub>i</sub>*.

To handle the problem of the choice of the Boltzmann distributed stated *X<sub>i</sub>*, we use the Markov-process. Here, we generate a chain of states, where the transition from one state *X<sub>i</sub>* to the state *X<sub>i+1</sub>* occurs with a certain transition probability *p(X<sub>i</sub>|X<sub>i+1</sub>)*. The repetition of this Markov processes one gets the states *X<sub>i</sub>*. The transition probability is not depending on other (former) states and does not change with time. *p(X<sub>i</sub>|X<sub>I+1</sub>)* has to fulfil the criteria of ergodicity, which makes sure, that every state can be reached by a chain of states. This is necessary to get the correct Boltzmann probabilities. 
  
The Metropolis in configuration space enables the system to reach the next local energy minimum and a sampling of states in this minimum with a Boltzmann distribution. Here, the temperature is constant. 
The starting point of a MC simulation is a starting configuration of a spin structure, which can be random of given as the structure in Fig. (a). This state *X<sub>i</sub>* has the energy *E<sub>i</sub>*. In order to sample a chain of states, one choses a random spin, which is the one with the blue cone in Fig. (a). A new random orientation of the spin is then chosen (Fig. (b)) and exchanged with the transition probability *p<sub>relax</sub> = (X<sub>i</sub>|X<sub>I+i</sub>)*. This gives the new state *X<sub>i+1</sub>* as seen in Fig. (c) with an energy *E<sub>i+1</sub>*. The probability *p<sub>relax</sub> = (X<sub>i</sub>|X<sub>i+1</sub>)*, that the spin is exchanged is given by *p<sub>relax</sub> =(X<sub>i</sub>|X<sub>i+1</sub>) = min(1,exp(−β∆E))*, with *∆E = E<sub>i+1</sub>- E<sub>i</sub>*. This means 
*p<sub>relax</sub> = (X<sub>i</sub>|X<sub>i+1</sub>) =1* if ∆E ≤ 0 and the energy of the new state *X<sub>i+1</sub>* is lower, and *p<sub>relax</sub>(X<sub>i</sub>|X<sub>i+1</sub>) = e<sup>−β∆E</sup>* if ∆E > 0 and the energy of the new state *X<sub>i+1</sub>* is higher. The random orientation in Fig.(b) is chosen in a solid angle (blue shaded area in Fig. (a)) which yield an average exchange of the spin with a probability of 50%.

![](https://www.sinova-group.physik.uni-mainz.de/files/2018/01/Bildschirmfoto-2018-01-10-um-11.49.19.png)

### Practice

In practice, we distinguish between three different MC-steps.
First, we relax the system to the next local energy minimum (relaxation steps).
Then we sample our states (average steps), these are the *X<sub>i</sub>* states from above.
In between the average steps, we do autocorrelation steps. 
At the end, we average over the average steps.
![](https://www.sinova-group.physik.uni-mainz.de/files/2018/01/Bildschirmfoto-2018-01-10-um-11.44.33.png)

### Literature for reading

* G. T. u. N. M. Newman, Mark EJ und Barkema. *Monte Carlo methods in statistical physics*, volume **13**. Clarendon Press Oxford, (1999).
* Metropolis, A. Rosenbluth, Marshall Rosenbluth, A. Teller und Edward Teller: *Equation of state calculation by fast computing machines**. In: Journal of Chemical Physics. Band 21, 1953, S. 1087–1092
* T. Müller-Gronbach, E. Novak, and K. Ritter. *Monte Carlo-Algorithmen*. Springer- Verlag, (2012).