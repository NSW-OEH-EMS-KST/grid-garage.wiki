This tool allows you to build a new geodata input table by browsing to and manually selecting individual geodata items to include in the table. Use the folder icon to browse to the geodata you want to include in the new results table - which can then be used as an input table for any of the other Grid Garage Tools.  The tool will not search sub-folders like the _Geodata > Search_ tool does.

### User Inputs
***

**Select Geodata:** Use the folder icon to browse to the geodata you want to include in the new results table, which can then be used as an input table for any of the other Grid Garage Tools.

**Output Workspace:** This is the location for the Grid Garage results table that contains the list of geodata found in the locations you specified in ‘Workspaces to Search’.

If you have set the ArcGIS ‘Workspace' parameter in the _Geoprocessing > Environment_ Settings then this path will be used as the default. You can use this default path or click the folder button to select a new output location which can be a folder or File Geodatabase. If you specify a folder then the Results Table will be written to a comma-delimited (CSV) text file, if you specify a File Geodatabase it will be written as a Geodatabase Table.

If you choose a folder then the output table will be written to a CSV text file and will not allow you to select rows for processing when using the table as input for other Grid Garage Tools. Geodatabase Tables do allow you to select rows for processing by other Grid Garage Tools.

**Result Table Name:** You can choose to use the default table name or specify a different name for the Grid Garage results table. The Grid Garage results table contains the list of geodata found in the workspace(s) you have selected. If the tool encounters any errors when querying any of the geodata then a second results table will be generated, with a ‘_FAIL’ suffix, listing the input geodata that failed and any ESRI error messages. If you choose a folder for the Output Workspace then the result table will be written to a comma-delimited (CSV) text file which will not allow you to select rows for processing when using the table as input for other Grid Garage Tools.

<u>Result Table file name:</u>  The default name will always take the form of ‘SelectGeodataTool_date_time’, where ‘date’ and ‘time’ are the date and time that the tool was run.
