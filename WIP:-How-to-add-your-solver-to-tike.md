Looking to integrate your tomography and/or pytchography solver into `tike`? Just follow these steps:

1. Create a Python interface for your solver with the prescribed signature.
2. Publish a python package which wraps your solver.
3. Create a pull request to `tike` which adds your solver to the list of solvers

# Creating the prescribed interface
`tike` prescribes a particular interface that must be followed in order to share information between tomography and ptychography solvers. The following information is collected and available for the solver.

```python
def tike.ptycho.reconstruct(
    data,  # detector intensities
    probe,  # the complex illumination function
    v,  # the vertical probe position (min corner)
    h,  # the horizontal probe position (min corner)
    psi,  # the object transmission function
    psi_corner,  # the min corner of psi
    **kwargs  # custom optional parameters
)
    your_solver(...)
    return new_psi


def tike.tomo.reconstruct(
    obj,  # initial object grid guess
    theta,  # view angle
    line_integrals,  # radon transform of object grid
    **kwargs  # custom optional parameters
)
    your_solver(...)
    return new_obj
```

More information about data types and shapes are available in the source.

## Regularization for ADMM

[ADMM requires special regularization to solve the combined pytho-tomography problem. Write a blurb here about parameters that need to be added for the regularization term.]

# Publish a python package that exposes your solver
We want you to publish your own python package, so that we aren't responsible for maintaining code that we didn't write. In this model, your solver is an optional plugin which the end user doesn't need to download if they don't want to use it. If you want help figuring out how to publish and distribute a python package please ask!

# Creating a pull request to add your solver to `tike`

In order to integrate your solver with `tike`, you need to add it to our codebase as an available solver. This is done by giving it a unique name and adding it to the list of solvers in `tomo.reconstruct` or `ptycho.reconstruct`.