This tool searches through the input workspaces that you select and generates a list of all the table items it finds.  For all the Grid Garage results tables it also reports on the data and time they were generated. This tool can be useful for generating a chronological list of all the GIS operations undertaken using the Grid Garage tools, which is sometimes referred to as ‘lineage’ in dataset metadata statements.

### User Inputs
***

**Workspaces:** You can navigate to and add one or more workspaces, i.e. folders or geodatabases, to search for tables.

**Output Workspace:** This is the location for the Grid Garage results table containing the list of geodata processed by the tool as well as the comparison results. If the tool encounters any errors when processing the input geodata then a second results table will be generated, with a ‘_FAIL’ suffix, listing the input geodata that failed and any ESRI error messages. 

If you have set the ArcGIS ‘Workspace' parameter in the _Geoprocessing > Environment_ Settings then this path will be used as the default. You can use this default path or click the folder button to select a new output location which can be a folder or File Geodatabase. If you specify a folder then the Results Table will be written to a comma-delimited (CSV) text file, if you specify a File Geodatabase it will be written as a Geodatabase Table.

**Result Table Name:** You can choose to use the default table name or specify a different name for the Grid Garage results table. The Grid Garage results table reports on a range of different properties for each of the geodata items in the 'Table for Geodata' input table. See the Grid Garage User Manual for a description of all the properties reported on. 

If the tool encounters any errors when processing any of the geodata then a second results table will be generated, with a ‘_FAIL’ suffix, listing the input geodata that failed and any ESRI error messages. If you choose a folder for the Output Workspace then the result table will be written to a comma-delimited (CSV) text file which will not allow you to select rows for processing when using the table as input for other Grid Garage Tools.

<u>Result Table file name:</u>  The default name will always take the form of ‘ListWorkspaceTablesGeodataTool_date_time’, where ‘date’ and ‘time’ are the date and time that the tool was run.
