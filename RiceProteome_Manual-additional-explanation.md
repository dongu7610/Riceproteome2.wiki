# Additional explanation of RiceProteomeDB
## 1. User's manual
To help utilize the RiceProteomeDB web application, a comprehensive user manual is provided within **User’s_manual.pdf** at https://github.com/dongu7610/Riceproteome/  
This manual offers guidelines for researchers on how to use the web application upon their initial access.


## 2. Sample information
The Sample used in this manual is sourced from the data in the paper https://doi.org/10.1016/j.jprot.2018.04.015.  
The sample used the Leaves tissue and employed a Label-free approach.  

At https://github.com/dongu7610/Riceproteome, a brief guide is provided on how to use RiceproteomeDB and details on how to publicly release the code using docker-compose, as well as instructions for installing and using the environment on a local computer.  

At that location, **1. proteinGroups_2018Y_Rice leaves (MSP1)_Label-free.txt** is the sample covered in the manual.  
Additionally, there are several more samples available, and their descriptions and sources can be found in the **Sampleinformation.xlsx** file.

## 3. Required column
In the case of MaxQuant.


'Protein IDs','Majority protein IDs','Fasta headers','Number of proteins','Peptides','Unique peptides','Sequence coverage [%]','Mol. weight [kDa]',	'Q-value'	,'Score','Reverse' ,'Potential contaminant','id','Evidence IDs'


In the case of Fragpipe(LFQ).



'Protein','Protein ID','Entry Name','Gene','Protein Length','Coverage','Description'
