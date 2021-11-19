file that tells what the initial configuration should be
* `configuration_magnetic` spiral      (configuration initiale de l'ordre magnétique) spiral, skyrmion
# spin spiral
Le moment magnétique à la position r est donnée par la formule M(r)=Rq.cos(q.r)+Iq.sin(q.r)
* `qvec_magnetic` 0.00 0.00 0.0      q vector of the spin spiral
* `Rq_magnetic` 0.0 0.0 1.0       Rq vector of the spin spiral
* `Iq_magnetic` 1.0 0.0 0.0       Iq vector of the spin spiral

# creating a skyrmionic texture

to create a skyrmion-like texture, you need to enter several parameters to describe the background, chirality, the helicity...
The background is defined as the coefficient given in the spin spiral part of the input.

## Spin spiral

The general formula for creating a spin spiral is
![](https://ibb.co/hmv9rgF)

## Skyrmion
The creation of a skyrmion is the default case

Q=-2
starx_magnetic -2
stary_magnetic -2

Q=-1
starx_magnetic -1
stary_magnetic -1