The ONIOM QM/MM studies are one of the most used approaches to study the catalytic mechanism of enzymes. Usually, these studies start with a previous minimization and/or Molecular Dynamics (MD) simulation using AMBER. Therefore, this tutorial details all the steps required to build a QM/MM model to study the catalytic mechanism of an enzyme, starting from an MD simulation or geometry minimization.

# Tutorial
## 1. Use an MD simulation frame or minimization to prepare an initial model
Firstly, you have to choose a frame from your MD simulation or directly from the output of your minimization. Since either MD simulation and minimization are commonly carried out after a solvation process (where a water box is added), the first step consists into a selection of the atoms that will be included in the QM/MM model.

