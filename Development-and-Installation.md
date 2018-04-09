Development and Installation
****************************

Download
========
Download or clone the GitHub repository `<https://github.com/davidnbresch/climada_python.git>`_.
To clone it, you might want to use the `GitHub Desktop <https://desktop.github.com>`_ or the command line with the provided URL::

  git clone https://github.com/davidnbresch/climada_python.git

Developers with Unix
====================

.. _ref_anaconda:

Install environment with Anaconda
---------------------------------
1. **Anaconda**: Download or update to the latest version of `Anaconda <https://www.anaconda.com/>`_. Execute it.

2. **Install dependencies**: In the *Environments* section, use the *Import* box to create a new virtual environment from a yml file. A dialogue box will ask you for the location of the file. Provide first the path of climada's :file:`environment.yml`. The default name of the environment, *climada_env*, appears. Click the *Import* button to start the installation.

  The installation of the packages will take some minutes. No dialogue box should appear in the meantime. If an error happens, try to solve it looking into the details description.

3. **Test installation**: Before leaving the *Environments* section of Anaconda, make sure that the climada environment, *climada_env* is selected. Go to the *Home* section of Anaconda and launch Spyder. Open the file containing all the unit tests, :file:`unit_tests.py` in :file:`climada_python` folder. If the installation has been successful, an OK will appear at the end of the execution.

Install environment with Miniconda
----------------------------------
1. **Miniconda**: Download or update to the latest version of `Miniconda <https://conda.io/miniconda.html>`_.

2. **Install dependencies**: Create the virtual environment *climada_env* with climada's dependencies::

    conda env create -f environment.yml --name climada_env

3. **Test installation**: Activate the environment, execute the unit tests and deactivate the environment when finished using climada::

    source activate climada_env
    python3 unit_tests.py
    source deactivate

Install environment with Pip
----------------------------

.. _ref_pre_req:

Pre-requisites
++++++++++++++

Following libraries need to be installed:

* GEOS >= 3.5.0

* PROJ4 = 4.9.3

* python = 3.6

Install environment
+++++++++++++++++++
