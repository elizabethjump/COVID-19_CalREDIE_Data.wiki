If you plan to use the outputs to create dashboards or other visualizations, we've found that it's smoothest to overwrite the "main" file each day and to also write an archived file each day. By overwriting the "main" file, you never need to update the file path - you can just point it to the "main" file and it will refresh after you've run the script.

The CalREDIE_case_cleaning_file is written this way. It writes each data frame twice: first to the "main" file path and second to the archive file, which includes a date and timestamp for the time the file is written. Ex:

