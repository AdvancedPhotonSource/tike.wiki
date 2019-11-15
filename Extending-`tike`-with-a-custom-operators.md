The modular design of `tike` makes it easy to swap out the core operators for a different implementation. These core operators include the forward and adjoint tomography and ptychography operations. Want to use core operators based on your own implementation? Just follow these steps:

1. Create a Python interface for your core operators matching the `TomoCore` and `PtychoCore` classes.
2. Use Python entry points to announce your operators using the `tike.PtychoBackend` and `tike.TomoBackend` keys  

# Creating the prescribed interface
`tike` prescribes a particular interface that must be followed in order for the solvers to use them. This allows us to swap out implementations of the core operators without changing higher level algorithms.

More information about data types and shapes are available in the source.

# Python entry points

In order to hook your core operators into tike, your package should announce that it has an entry point of the `tike.TomoBackend` or `tike.PtychoBackend`. This can be done by adding an the entry_point keyword in setup.py. 

```python
    entry_points={
        'tike.PtychoBackend': [
            'numpyfft = tike.ptycho._core.numpy:PtychoNumPyFFT',
        ],
```
