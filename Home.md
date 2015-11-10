Here is a schematic to describe the configuration of the problem
![](https://github.com/simonlegrand/Reflector_1D_julia/blob/master/image/schema.png)

# Parameters
For instance, all the parameters have to be set directly in the reflector_1D_v0.1.jl file.
Their denomination is the following:
+ Nx : Number of samples of the source
+ source_box : Source support
+ Np : Number of samples of the target
+ target_plane_box : Target plane support
+ e_xi : Unit vector of the target plane
+ n_plan : Orthogonal vector of the target plane. Its norm is the distance from the reflector

# Run the program

Launch julia in your git repository and then type
``` sh
include("reflector_1D_v0.1.jl")
```
