### Files to download

In order to run the CalREDIE scripts you'll need two files from the [DDP](https://calredie.cdph.ca.gov/CalREDIE_Export/login.aspx?ReturnUrl=%2fCalREDIE_Export%2fDefault.aspx). Go to the **Extracts** section, then to **System Tab Exports**:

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
We recommend setting up a folder to store the CalREDIE data outputs. Put the current output in the main folder and the save each day to the archive. By keeping the most current data in the main folder, you don't need to change the file path when you run the R script, since you'll overwrite the "current output" each day. Ex:

**CalREDIE_Folder:**

        DiseaseCountyDisGrpData.tsv
        SystemLabData.tsv      

**CalREDIE_Folder/Archive:**

        DiseaseCountyDisGrpData_20200527.tsv
        DiseaseCountyDisGrpData_20200528.tsv
        SystemLabData_20200527.tsv     
        SystemLabData_20200528.tsv     