Looking to integrate your tomography and/or pytchography solver into `tike`? Just follow these steps:

1. Create a Python interface for your solver with the prescribed signature.
2. Publish a python package which wraps your solver.
3. Create a pull request to `tike` which adds your solver to the list of solvers

# Creating the prescribed interface
`tike` prescribes a particular interface that must be followed in order to share information between tomography and ptychography solvers. The following information is collected and available for the solver.

## Ptychography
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
```
## Tomography
```python
def tike.tomo.reconstruct(
    obj,  # initial object grid guess
    theta,  # view angle
    line_integrals,  # radon transform of object grid
    **kwargs  # custom optional parameters
)
    your_solver(...)
    return new_obj
```

## Publish a python package that exposes your solver
We want you to publish your own python package, so that we aren't responsible for maintaining code that we didn't write. In this model, your solver is an optional plugins which the end user doesn't need to download if they don't want to use it.

If it is too difficult for developers to figure out how to publish and distribute their code, then we should consider integrating all solvers into the `tike` codebase.

## Creating a pull request to add your solver to `tike`

In order to integrate your solver with `tike`, you need to add it to our codebase as an available solver. This is done by giving it a unique name and adding it to the list of solvers in `tomo.reconstruct` or `ptycho.reconstruct`.