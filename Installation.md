# Installation of Python 3 and required packages

To install python 3 and all the required python packages, we recommend you download and install the Anaconda python distribution (https://www.anaconda.com/download).

Once Anaconda-Python 3 is installed, launch the anaconda-navigator and make sure the following packages are installed:
- numpy (required, array calculations)
- scipy (required, numerical methods for scientific calculations)

Other packages which are not strictly required but highly recommended for better performance or extended capabilities are:
- matplotlib (for simple plotting)
- vtk (for 3d visualization)
- pip (to help install additional python packages that might not be directly available in the anaconda distribution)
- mpmath (for calculations with high precision, e.g. inverse laplace transform)

Additional packages that might not be directly available in the anaconda distribution but could be installed by running "pip install package_name" on the anaconda-prompt (replace 'package_name' by the desired package name):
- pyamg (AMG preconditioners and solvers)
- mpi4py (for parallelization)
- petsc (optimized solver packages)
- petsc4py (python bindings to PETSc)

# Installation of pychan3d

With the required python packages installed, download the pychan3d archive and unpack it to a folder of your choice. Make sure the main pychan3d folder is on your PYTHONPATH. The procedure to set up your PYTHONPATH depends on your operating system. You should now be able to run the example scripts and import pychan3d in your python scripts.