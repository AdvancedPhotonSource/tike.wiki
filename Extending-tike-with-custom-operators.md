The modular design of `tike` makes it easy to swap out the Operators for a different implementation. These operators include the forward and adjoint tomography, alignment, and ptychography operations. Want to use core operators based on your own implementation? Just follow these steps:

1. Create a Python interface for your operators matching the `Tomo` and `Ptycho` Operators.

