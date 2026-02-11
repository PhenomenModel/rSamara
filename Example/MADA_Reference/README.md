# Reference simulation **DO NOT MODIFY** 

This is a simulation kept as a reference: , Madagascar data simulation done on May 2025.

These simulations (simulation_clean_Mada_May2025_MA_KR) were done on data from Madagascar on May 2025 by 3 different 
users on 3 different machines giving same simulation outputs.

Reproducibility was checked by a 4th user on a different machine with a different OS using source files in the `src` in this directory.

**Remarks:**

1st reproducibility failed due to parameter `param_varieties$hauncritstemelongation` that was not correctly set. 
Reproducibility succeed with `param_varieties$hauncritstemelongation = 20`.

Without going into detail, this parameter was hardcodded in the sources for the first simulations and is now an input.