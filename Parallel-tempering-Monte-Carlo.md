### Why do we need the Parallel Tempering Monte Carlo (PTMC)
Due to frustration of the magnetic interactions, the spin system can exhibit at finite temperature many metastable states, as for example skyrmions, antiskyrmions or higher order skyrmions. Especially in the region of the phase transition, the huge amount of metastable states creates a lot of local energy minima in the energy landscape (following figure). The [[Metropolis MC|Metropolis Monte Carlo]] algorithm can only overcome energy barriers which are smaller than *k<sub>B</sub>T* (dark green area in the figure) and the system can be trapped in a local energy minima during the whole simulation time. To sample a larger volume of the phase space (and sample much more different states) is needed to receive a good estimated value of the thermodynamic quantities. Therefore, a technique is needed, which can overcome energy barriers, exit metastable states and can reach the ground state of the system at least once during the simulation time. Such a technique is the PTMC.

<img src="https://www.sinova-group.physik.uni-mainz.de/files/2018/01/Bildschirmfoto-2018-01-22-um-10.06.29.png" width="250">

### Parallel-Tempering Monte-Carlo (PTMC)
The idea of the PTMC is to overcome energy barriers with thermal energy and so exit metastable states. During the simulation time, one spin structure is heated up and cooled down. The parallelism is refelected in the parallel simulation of different spin structures at different temperatures at the same time. 
The schematic procedure of the PTMC is shown in the following figure and explained in the following. 

<img src="https://www.sinova-group.physik.uni-mainz.de/files/2018/01/Bildschirmfoto-2018-01-22-um-10.08.46-1.png" width="450">

1. Create R identical spin structures, the so-called replicas. They are then distributed over the temperature range (T*<sub>1</sub>* - T*<sub>8</sub>* in the figure). 
2. Relax the Replicas with the [[Metropolis MC|Metropolis Monte Carlo]] algorithm into the next local energy minimum (MC-Relaxation). The system at temperature *T<sub>i</sub>* is then in state *X<sub>m</sub>* with the energy *E<sub>m</sub>*.
3. After relaxation, the spin structures of adjacent temperatures are swapped with a certain probability *p<sub>swap</sub>*, which depends on the Energy of the spin structures *E<sub>m,n</sub>* and the temperatures *T<sub>i,i+1</sub>* of the (beteilitgten) replicas (PTMC). Then *p<sub>swap</sub>* is: 
*p<sub>swap</sub>* = min(1, exp(∆*β*∆*E*)), 
which means, that on the one hand the replicas were always swapped, if the energy of the replica with higher temperature is lower (*p<sub>swap</sub>* = 1 if ∆*β*∆*E* ≥ 0. In that case, the replica at lower temperature is certainly in a local energy minimum and can so exit it. On the other hand, the replicas were swapped with a probability exp(∆*β*∆*E*), if energy of the replica with lower temperature is lower (∆*β*∆*E* < 0). Here, it is ∆*β* = 1/(*k<sub>B</sub>T<sub>i+1</sub>*) − 1/(*k<sub>B</sub>T<sub>i</sub>*) and ∆*E* = *E<sub>n</sub>* - *E<sub>m</sub>*. The higher the energy difference or temperature difference is, the lower the swapping probability is. 
4. After the swapping, the replicas are again relaxed with the [[Metropolis MC|Metropolis Monte Carlo]] algorithm (step 2) and swapped afterwards. These relaxation steps are the autocorrelation steps, since they ensure the decorrelation between the spin structures. 
5. During the simulation time, all relaxed energies *E<sub>m</sub>* (and other quantities), which occurred at a certain temperature are stored, at the end, the average value, and other thermodynamic quantities are calculated for this temperature. 

When choosing the temperature steps, it is important to choose enough steps to make sure, that the temperature difference is small enough to ensure a swapping of the replicas. When choosing too much temperature steps, it needs a long time for one replica, sample the whole temperature range. The highest temperature should be choosen large enough, that only one minimum of the free energy exists, because only then, the replica can completely forget the minimum, in which it was trapped. The lowest temperature can be chosen in the range of interest.

### Literature for reading:
* [R. H. Swendsen and J.-S. Wang. *Physical Review Letters* **57**, (1986).](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.57.2607)
* [K. Hukushima and K. Nemoto. *Journal of the Physical Society of Japan* **65**, (1996).](http://journals.jps.jp/doi/abs/10.1143/JPSJ.65.1604)  
* [Earl, David J and Deem, Michael W.. *Phys. Chem. Chem. Phys.* **7** (2005)](http://pubs.rsc.org/is/content/articlelanding/2005/cp/b509983h#!divAbstract)