The ONIOM QM/MM studies are one of the most used approaches to study the catalytic mechanism of enzymes. Usually, these studies start with a previous minimization and/or Molecular Dynamics (MD) simulation using AMBER. Therefore, this tutorial details all the steps required to build a QM/MM model to study the catalytic mechanism of an enzyme, starting from an MD simulation or geometry minimization.

# Tutorial
## 1. Prepare the Structure
Firstly, you have to choose a frame from your MD simulation or directly from the output of your minimization. Since either MD simulation and minimization are commonly carried out after a solvation process (where a water box is added), the first step consists into a selection of the atoms that will be included in the QM/MM model.

Before you start, you need:
* The PRMTOP file that has the AMBER parameters. It should have the following aspect:

```
%VERSION  VERSION_STAMP = V0001.000  DATE = 11/29/16  09:25:09
%FLAG TITLE
%FORMAT(20a4)
default_name
%FLAG POINTERS
%FORMAT(10I8)
   91473      19   84975    6620   14547    8972   28434   22351       0       0
  175711   27053    6620    8972   22351      82     177      60      53       1
       0       0       0       0       0       0       0       1      58       0
       0
%FLAG ATOM_NAME
%FORMAT(20a4)
N   H1  H2  H3  CA  HA  CB  HB2 HB3 CG  HG  CD1 HD11HD12HD13CD2 HD21HD22HD23C
O   N   H   CA  HA  CB  HB2 HB3 CG  HG2 HG3 CD  HD2 HD3 CE  HE2 HE3 NZ  HZ1 HZ2

... continues ...

  8.50000000E-01  8.50000000E-01  8.50000000E-01  8.50000000E-01  8.50000000E-01
  8.50000000E-01  8.50000000E-01  8.50000000E-01
%FLAG IPOL
%FORMAT(1I8)
       0
```

* The file containing the coordinates. It could be a binary file (.nc) or (.inpcrd) for MD simulations or a .rst file for minimizations. The non-binary file must have this aspect:

```
defa
91473
  68.5970713  61.2255823  68.0732466  67.9643075  62.0175792  68.1281698
  69.5328773  61.5425293  68.3034392  68.3247789  60.5145952  68.7344072
  68.6014780  60.7031408  66.6844433  69.4250737  59.9981913  66.5702921

... continues ...

   8.8514692  17.9724976  10.6721640   9.6318807  17.3728253  10.6672001
   9.0233940  18.4345426  11.5343187
  97.4463330  95.4385400 117.0323600  90.0000000  90.0000000  90.0000000
```

Now, you have to open the structure in Visual Molecular Dynamics (VMD) software. In the following example, we opened a minimization file.
1. Open the PRMTOP file as "AMBER7 Parm" file type.

![](https://image.ibb.co/k8poCx/prmtop_load.png)

2. Load the .rst file as "AMBER7 Restart" file type.

![](https://image.ibb.co/cp9wXx/rst_load.png)

3. The all system should be loaded in the main window of the VMD.

![](https://i.imgur.com/loT4P8S.png)

### Choosing the atoms
Now, you have to choose which atoms will be included in the QM/MM model and save them as a new PDB file. In this example, we saved a model that contains the protein, the cofactor, and a 5 angstrom coat of water molecules surrounding the protein. This was easily done using the following VMD selection:

```
same residue as (all within 5 of protein)
```

![](https://i.imgur.com/TIqkXdD.png)

After this, save a new PDB file containing only the selected atoms (model.pdb).

![](https://i.imgur.com/BOiu3cy.png)

### Prepare a new PRMTOP and INPCRD file
Using the PDB file created in the previous step, you have to create a new PRMTOP and INPCRD file using the xleap or tleap from the AMBER package. 

In the xleap/tleap, you have to run the following commands:

```
source leaprc.ff99SB
source leaprc.gaff
loadamberparams ligand.frcmod
loadamberprep ligand.prepc
model = loadpdb model.pdb
saveamberparm model model.prmtop model.inpcrd
```
The third and fourth lines are only required if you have a ligand that was previously paramaterized.

This step will generate a "model.prmtop" and a "model.inpcrd" files that will be used by molUP to build the QM/MM model.


## 2. Prepare the QM/MM model
Here is the step you will use molUP to build the QM/MM model.
### 2.1. Load the "model.prmtop" and "model.inpcrd" files
Firstly, you have to load, in VMD, the two files generated in the previous step. Follow the same steps described at the beginning of this tutorial to load the PRMTOP and coordinates file in VMD.

### 2.2. Open molUP
molUP will automatically read all the information available for the structure you loaded. (It could take some minutes depending on the size of the molecular system). After that, you will be able to see all the information collected by molUP on its graphical interface.

![](https://i.imgur.com/5OfcpfK.png)

### 2.3. Assign ONIOM layers
Now, you are able to use molUP to assign different ONIOM layers (High, Medium or Low level) to the atoms of the model. 
We suggest to assign the Low-level layer to all system, and then choose the atoms to include the High-level layer. This task can be made using the atom's list provided by molUP or using VMD selections.

![](https://i.imgur.com/whFZh0y.png)   ![](https://i.imgur.com/0XiKcCb.png)

### 2.4. Freeze atoms
By default, molUP keep all atoms unfreeze but you can choose atoms to be fixed during the geometry optimizations. You can follow the same workflow of the ONIOM layers assignment to choose each atoms must be fixed.

![](https://i.imgur.com/dz5vEMM.png)

### 2.4. Prepare the input file
It is time to navigate to the "Input" tab of molUP and prepare the input file. 

* Give a name to your calculation in the "Title section"
* Setup the calculation's keywords
* Set the charge and spin multiplicity of each layer of your system. Tip: You could use the automatic charges calculator to fill these fields (click on the menu "Charge and Multiplicity" > "Calculate charges based on the available MM charges")
* Check if the connectivity is filled
* **Add your MM parameters** using the PRMTOP. Click on the menu "Other information (Parameters, Modredundant...)" > "Load parameters from a PRMTOP file" and choosing the PRMTOP file that contains the parameters (the same you use to load the structure in VMD).

![](https://i.imgur.com/sxM5YCT.png)

### 2.5 Save the file and launch the calculation using Gaussian

## 3. If you use molUP, please cite:
H. S. Fernandes, M. J. Ramos, N. M. F. S. A. Cerqueira J. Comput. Chem. 2018, DOI: [10.1002/jcc.25189](http://dx.doi.org/10.1002/jcc.25189)