# Excitation input
For the time-dependent simulations it is possible to define a time-dependent change of order-parameters independent of the actual iteration.
This functionality called excitations is described on this page.
An example use-case would be the evolution of a magnetic texture when exposed to an electromagnetic wave.

The input setup consists of 3 parts, `excitation_shape_r` which allows to shape the excitation in real space, `excitation_shape_t` which allows to shape the excitation in time, and `excitations` which combines an excitation_shape_r and excitation_shape_t together with an order parameter identifier to finally specify the entire excitation.

## Real-space shape options
All real-space shape options are inserted using the `excitation_shape_r`-keyword, followed by lines which each define all parameters of an option.
The first entry is an identifier string, used to specify to shape later. The second entry is also a character which defines the type of excitation real-space shapes as described in the following. Afterwards, the input line requires type-specific input as defined with the following descriptions of the options.

### plane
The option `plane` allows to define the excitation everywhere in real-space, thus no additional parameters are necessary.

    excitation_shape_r
    name_r plane

defines a identifier called `norm1` which can be use to put the excitation everywhere.

### square
The option `square` allows to define the excitation within a certain square. It requires 4 real parameters as following:

    excitation_shape_r
    name_r square 10.0d0 20.d0 0.0d0 5.0d0

where the first 3 real-parameters are the center position in real-space (10,20,0) and the final entry gives half the side length. Hence, only sites within (10±5,20±5,0±5) are modified.

### cylinder
The option `cylinder` allows to define the excitation within a certain sphere. It requires 4 real parameters as following:

    excitation_shape_r
    name_r cylinder 10.0d0 20.d0 0.0d0 5.0d0

where the first 3 real-parameters are the center position in real-space (10,20,0) and the final entry gives the radius (5).

### gaussian

The option `gaussian` allows to define a gaussian-shaped excitation. It requires 4 real parameters as following:

    excitation_shape_r
    name_r gaussian 10.0d0 20.d0 0.0d0 5.0d0


where the first 3 real-parameters are the center position in real-space r₀=(10,20,0) and the final entry is the standard deviation σ=5. The equation does not use the normal normalization, the equations is:

n=e^(- (r-r₀)²/σ²)


## Time shape options
All time-space shape options are inserted using the `excitation_shape_t`-keyword, followed by lines which each define all parameters of an option.
The first entry is an identifier string, used to identify to shape later. The second entry is also a character which defines the type of excitation time-space shapes as described in the following. Afterwards, the input line requires type-specific input as defined with the following descriptions of the options.

### heaviside


