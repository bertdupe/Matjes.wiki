Matjes has been interfaced with Fortran 2003 libraries and uses the C_bindings with different external libraries such as FFTW3 and the Sparse matrix solvers.

# FFTW libraries

for explanations see:
For the explanations see the web page of the FFTW3 libraries and especially the page that describe exactly with FFTW compute:  
[FFTW3 howto](http://www.fftw.org/fftw3_doc/The-1d-Discrete-Fourier-Transform-_0028DFT_0029.html#The-1d-Discrete-Fourier-Transform-_0028DFT_0029)

The FFTW libraries are very useful to calculate convolution products of the type <br/> ![f1] <br/>
with the product of the Fourrier Transform ![f2].
For Fourier transform of the convolution products of the type ![f2] can be written <br/> ![f3] <br/>
This type of product appears all the time in the calculation of the correlations or the dipole dipole interaction.




[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\int{f(r-x)g(x)}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\mathcal{F}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl={\mathcal{F}(\int{f(r-x)g(x)})=\int{\mathcal{F}(f(r-x))\mathcal{F}(g(x)})}