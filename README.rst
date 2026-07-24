
.. _pylch-ex01-arrow:

Demo 1: Basic Lochi/CHEM Usage on Arrow with Fins
====================================================

This is a simple pyfun example that runs FUN3D on a fixed grid on an arrow
shape with four fins.

To get started, clone the repo and run a couple of commands.

    .. code-block:: console

        $ git clone https://github.com/nasa-ddalle/pylch01-arrow.git
        $ cd pylch01-bullet
        $ ./copy-files.py
        $ cd work/

This will copy all of the files into a newly created ``work/`` folder. Follow
the instructions below by entering that ``work/`` folder; the purpose is that
you can easily delete the ``work/`` folder and restart the tutorial at any
time.

The geometry used for this shape is a capped cylinder with four fins and 9216
faces and seven components.  The surface triangulation, ``arrow.tri```, is
shown below.

    .. figure:: arrow01.png
        :width: 4in
        
        Simple bullet shape triangulation with four fins
        
The files in this folder are listed below with a short description.  In this
case, the run matrix is defined within the ``pyLCH.json`` file.

    * ``pyLCH.json``: Master input control file for CAPE
    * ``matrix.csv``: Run matrix conditions
    * ``chem.vars``: Template Chem "``.vars``" input file
    * ``arrow-far.vog``: Volume grid, Loci/CHEM format, also HDF5
    * ``arrow-far.mapbc``: Boundary conditions file
    * ``arrow-far.tri``: (Not used) Cart3D surface triangulation
    * ``arrow-far.xml``: (Not used) XML files used to define larger components
    
To get started, make sure that the ``$CAPE/bin`` folder is part of your
path and ``$PYCART`` is listed in the environment variable *PYTHONPATH*.  It is
a good idea to put these in your startup file or create a module.  For a BASH
environment, the following commands set up the environment for using pyCart
assuming that ``$HOME/cape`` is where CAPE was installed.

    .. code-block:: bash
    
        export PATH="$PATH:$HOME/cape/bin"
        export PYTHONPATH="$PYTHONPATH:$HOME/cape"
        
For a C-shell environment, use the following.

    .. code-block:: csh
    
        setenv PATH "$PATH:$HOME/cape/bin"
        setenv PYTHONPATH "$PYTHONPATH:$HOME/cape"
        
Assuming the present working directory is in this demo folder, i.e.
``$PYCART/examples/pycart/01_bullet``, a good first test command is the
following, which checks the status of each case in the matrix.

    .. code-block:: bash
    
        $ pylch -c
        Case Config/Run Directory  Status  Iterations  Que CPU Time 
        ---- --------------------- ------- ----------- --- --------
        0    arrow/m0.80a0.0b0.0   ---     /           .            
        1    arrow/m0.80a2.0b0.0   ---     /           .            
        2    arrow/m0.84a0.0b0.0   ---     /           .            
        3    arrow/m1.20a0.0b0.0   ---     /           .  

Here CAPE has read the default master file name, ``pyLCH.json`` and determined
that this is a setup with four cases.  The run matrix has at least three input
variables, which are Mach number, angle of attack, and sideslip, although the
user can't tell yet whether or not there are more input variables that don't
affect the parametric folder names.

As it turns out, this is a viscous example, so we should expect two additional
run matrix variables, which might be

* Reynolds number (per length) and temperature
* Density and temperature
* Dynamic pressure and temperature
* Static pressure and temperature

It is permitted in CAPE not to specify these inputs and just keep a constant
value inherited from the ``.vars`` template, but it would be unusual to have
varying Mach numbers and a constant freestream state. If we look at the final
section in ``pyLCH.json``, we see that Reynolds number and temperature are
indeed run matrix keys.

    .. code-block:: javascript
    
        // Run matrix description
        "RunMatrix": {
            // File and variable list
            "File": "matrix.csv",
            "Keys": [
                "mach", "alpha", "beta", "Re", "T", "config", "Label"
            ],
            // Modify one definition
            "Definitions": {
                "mach": {
                    "Format": "%.2f"
                },
                "Re": {
                    "Units": "1/in"
                },
                "T": {
                    "Units": "R"
                }
            },
            // Group settings
            "GroupMesh": false,
            // Label universal
            "config": "arrow"
        }
        
The second line, *Keys*, lists the five input variables we have discussed above
and two additional input variables used for bookkeeping.  Each of these
variables has a standard name, so pyFun provides a default definition and
interpretation.  However, it is possible to modify any aspect of a variable's
behavior in the *Definitions* section.

Here we have modified the *mach* definition so that pyFun explicitly includes
exactly two digits after the decimal place in the folder name (otherwise we may
have difficulty with the Mach 0.84 case).  There are many more capabilities of
this *Definitions* section.  Some of them are discussed in other examples, and
the complete guide can be found in :ref:`the "RunMatrix" section of the JSON
guide <cape-json-RunMatrix>`.

In addition, we have specified the Reynolds number and temperature to use
inches and Rankine, even though CHEM expects SI units; CAPE will automatically
convert them to the expected units when writing the final ``.vars`` files.

In this case, we have decided to specify the values of the variables with a run
matrix file.

.. code-block:: csv

    # mach, alpha, beta, Re, T, config, Label
      0.80, 0.0, 0.0, 1.0e3, 478.0, not_used, 
      0.80, 2.0, 0.0, 1.0e3, 478.0, not_used, 
      0.84, 0.0, 0.0, 1.0e3, 478.0, not_used, 
      1.20, 0.0, 0.0, 1.0e3, 478.0, not_used,

However we override the *config* column from ``matrix.csv`` by adding
``"config": "arrow"`` in the JSON file.

To actually run a case, specifically the first case, run the following command.
It will show some status updates as it runs, but this may take a respectable
amount of time (about 7.5 CPU hours) to demonstrate a semi-realistic case.  It
can be aborted with a ``Ctrl-C`` command if desired.

    .. code-block:: bash
    
        $ pylch -I 0
        Case Config/Run Directory  Status  Iterations  Que CPU Time 
        ---- --------------------- ------- ----------- --- --------
        0    arrow/m0.80a0.0b0.0   ---     /           .            
          Case name: 'arrow/m0.80a0.0b0.0' (index 0)
             Starting case 'arrow/m0.80a0.0b0.0'.
          > chem pylch
              (PWD = 'arrow/m0.80a0.0b0.0/')
              (STDOUT = 'chem.out')
              (STDERR = 'chem.err')
          > chem pylch 0
              (PWD = 'arrow/m0.80a0.0b0.0/')
              (STDOUT = 'chem.out')
              (STDERR = 'chem.err')

        
        Submitted or ran 1 job(s).
        
        ---=1, 

While this is running, we can open another window and navigate to the same
folder.  Then we can check the status using another ``pyfun -c`` call.

    .. code-block:: bash
    
        $ cape -c
        Case Config/Run Directory  Status  Iterations  Que CPU Time 
        ---- --------------------- ------- ----------- --- --------
        0    arrow/m0.80a0.0b0.0   RUN     57/1000     .        0.7 
        1    arrow/m0.80a2.0b0.0   ---     /           .            
        2    arrow/m0.84a0.0b0.0   ---     /           .            
        3    arrow/m1.20a0.0b0.0   ---     /           .            
        
        ---=3, RUN=1,

Once the case is complete (not fully necessary for this demo), the status will
change to the following.

    .. code-block:: bash
    
        $ pylch -c
        Case Config/Run Directory  Status  Iterations  Que CPU Time 
        ---- --------------------- ------- ----------- --- --------
        0    arrow/m0.80a0.0b0.0   DONE    1000/1000   .        7.5 
        1    arrow/m0.80a2.0b0.0   ---     /           .            
        2    arrow/m0.84a0.0b0.0   ---     /           .            
        3    arrow/m1.20a0.0b0.0   ---     /           .            
        
        ---=3, DONE=1, 

The ``arrow/m0.80a0.0b0.0`` folder itself contains the hallmark files of a
FUN3D run with a project prefix of ``arrow`` (which is set within
``pyFun.json`` or ``fun3d.nml``) with a few additional files used by pyFun to
keep track of status.
