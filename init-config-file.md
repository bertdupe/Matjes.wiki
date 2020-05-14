file that tells what the initial configuration should be
* `configuration_magnetic` spiral      (configuration initiale de l'ordre magnétique) spiral, skyrmion
# spin spiral
Le moment magnétique à la position r est donnée par la formule M(r)=Rq.cos(q.r)+Iq.sin(q.r)
* `qvec_magnetic` 0.00 0.00 0.0      q vector of the spin spiral
* `Rq_magnetic` 0.0 0.0 1.0       Rq vector of the spin spiral
* `Iq_magnetic` 1.0 0.0 0.0       Iq vector of the spin spiral

# creating a skyrmion

to create a skyrmion-like texture, you need to enter several parameters to describe the background, chirality, the helicity...
The background is defined as the coefficient given in the spin spiral part of the input.

## Spin spiral

The general formula for creating a spin spiral is
<a href="http://mathurl.com/render.cgi?%5Czeta%28s%29%20%3D%20%5Csum_%7Bn%3D1%7D%5E%5Cinfty%20%5Cfrac%7B1%7D%7Bn%5Es%7D%0A%5Cnocache"></a>
The general formula is

[fspiral]: https://chart.apis.google.com/chart?cht=tx&chl={\bold{M}(\bold{r})=\bold{R_q} \cos(\bold{qr}) + \bold{I_q} \sin(\bold{qr}) }