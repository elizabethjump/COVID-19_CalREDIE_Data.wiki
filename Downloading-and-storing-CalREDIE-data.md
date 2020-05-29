### Files to download

In order to run the CalREDIE scripts you'll need two files from the DDP. Go to the **Extracts** section, then to **System Tab Exports**:

1. Under the **Export all Disease Grouping Incidents** select **Create Extract**. Use these inputs:

        Date Type: Episode Date
        Start Date: 1/1/2020
        End Date: Today

2. Under the **System Lab Extract** select **Create Extract**. Use these inputs:

        Disease: ALL COVID
        Date Type: Episode Date
        Start Date: 1/1/2020
        End Date: Today

### Saving the files
We recommend setting up a folder to store the CalREDIE data outputs. We recommend you save each file twice: Once in the main folder and once in the archive. In the main folder, overwrite the file from the previous day. In the archive folder, save the file with the date at the end. The R scripts will point to the file in the main folder. Since you will always have the most current output there, you don't need to change the file path when you run the R script each time. Ex:

**CalREDIE_Folder:**

        DiseaseCountyDisGrpData.tsv
        SystemLabData.tsv      

**CalREDIE_Folder/Archive:**

        DiseaseCountyDisGrpData_20200527.tsv
        DiseaseCountyDisGrpData_20200528.tsv
        SystemLabData_20200527.tsv     
        SystemLabData_20200528.tsv     