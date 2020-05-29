If you plan to use the outputs to create dashboards or other visualizations, we've found that it's smoothest to overwrite the "main" file each day and to also write an archived file each day. By overwriting the "main" file, you never need to update the file path - you can just point it to the "main" file and it will refresh after you've run the script. This is similar to the process used for [storing the CalREDIE outputs](https://github.com/elizabethjump/COVID-19_CalREDIE_Data/wiki/Downloading-and-storing-CalREDIE-data). 

The CalREDIE_case_cleaning_file is written this way. It writes each data frame twice: first to the "main" file path and second to the archive file, which includes a date and timestamp for the time the file is written. *Note: the files being written are summary tables, not line lists*. Ex:

**Data_Folder:**

        cases_by_date.csv
        lab_tt_result_stats.csv      

**Data_Folder/Archive:**

        cases_by_date_20200528_1719.csv
        cases_by_date_20200527_1745.csv
        lab_tt_result_stats_20200528_1719.csv 
        lab_tt_result_stats_20200527_1745.csv    