## This repository contains these scripts:

### Script to create case counts from CalREDIE data

**CalREDIE_case_cleaning_file**

        To use this file, you need to update your R library, your working 
        directory and the file paths for the files you want to use. This 
        file takes CalREDIE outputs, uses the functions above to clean those 
        files and returns a data set with one status per CalREDIE IncidentID. 
        The file is written to incorporate Verily data, if you want to. 

### Script to clean Verily data

**verily_lab_data_cleaning_file**

        You only need to use this file if you have Verily data. 
        To use this file, you need to update your R library, your working 
        directory and the file path where your Verily data is stored. It 
        contains a script to reformat the Verily data and to check addresses 
        to make sure they're correct for your county. If you have Verily data, 
        run this before you run the CalREDIE_case_cleaning_file

### Functions to clean the ELR and Disease exports from the DDP

**CalREDIE_elr_cleaning_function**

        You just need to load this file, only edit if you want to look for 
        different keywords. This file contains a function that re-formats 
        certain ELR fields and uses the Results and Resulted Organism fields 
        to categorize labs as Positive, Negative, Unknown or Invalid/Pending. 
        It also filters out serology ELRs.

**CalREDIE_disease_group_cleaning_function** 

        You just need to load this file. This file contains a function that 
        re-formats certain fields in the Disease Group file. It also filters 
        out serology and contact disease types. 


