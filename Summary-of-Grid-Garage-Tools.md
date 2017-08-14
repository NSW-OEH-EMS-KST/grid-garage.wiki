### [[Feature Tools|Feature Tools]]
1. The _[[Feature > Clip|Feature Tools Feature Clip]]_ tool cuts out a piece of one feature class using one or more of the features in another feature class as a cookie cutter. This is particularly useful for creating a new feature class, also referred to as study area or area of interest (AOI), which contains a geographic subset of another, larger feature class. For more detailed help see [ESRI Help for the ‘Clip (Analysis)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/analysis-toolbox/clip.htm).

2. The _[[Feature > Copy|Feature Tools Feature Copy]]_ tool copies features from the input feature class or layer to a new feature class. If the input is a layer which has a selection, only the selected features will be copied. If the input is a geodatabase feature class or shapefile, all features will be copied.  See [ESRI Help for the ‘Copy (Analysis)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/copy-features.htm).

3. The _[[Feature > Feature to Raster|Feature Tools Feature to Raster]]_ tool converts fields within vector feature classes into raster feature classes based on a list of fields stored in the Items table.  In addition to the ‘geodata’ field the each input data set must have a field that contains a list of fields, for each input feature class that you want converted into raster features.  The Grid Garage _Geodata > Describe_ tool can be used to generate a list of all the fields present in each input feature attribute table. For more detailed help see [ESRI Help for the ‘Feature to Raster (Conversion)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/conversion-toolbox/feature-to-raster.htm).

4. The _[[Feature > Polygon to Raster|Feature Tools Polygon to Raster]]_ tool converts fields within vector polygon feature classes into raster raster grids based on a list of fields stored in the input table.  In addition to the ‘geodata’ field the items table must have a field that contains a list of fields, for each input feature class that you want converted into raster features.  The Grid Garage _Geodata > Describe_ tool can be used to generate a list of all the fields present in each input feature attribute table.  With this tool you can also specify how polygons are converted to grid cells when there is more than one polygon feature within the grid cell. For more detailed help see [ESRI Help for the ‘Polygon to Raster (Conversion)'](http://desktop.arcgis.com/en/arcmap/latest/tools/conversion-toolbox/polygon-to-raster.htm).

### [[Geodata Tools|Geodata Tools]]
1. The _[[Geodata > Compare Extents|Geodata Tools Compare Extents]]_ tool compares the extent of each of the geodata items listed in the input table with the extent of a specified geodata item or area of interest (aoi). In the output table the tool reports on the following:
    1. contains aoi (the aoi is completely within the intput geodata)
    2. within aoi (the input geodata is completely within the aoi)
    3. disjoint aoi (there is no overlap between the input geodata and the aoi)
    4. overlaps aoi (the input geodata overlaps the aoi)
    5. equals aoi (the extent of the input geodata is exactly the same as the aoi)
    6. touches aoi (the input geodata and the aoi share one boundary)
Note that this tool compares the extent, or the bounding rectangle, of the two geodata items, not their actual geometry.

2. The _[[Geodata > Copy|Geodata Tools Copy]]_ tool copies geodata into a single workspace defined by the ‘Output Workspace’. The tool uses the standard ArcGIS ‘Copy’ tool from the Data Management Toolbox. For more detailed help see [ESRI Help for the ‘Copy’ tool in the Data Management Toolbox](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/copy.htm).

3. The _[[Geodata > Delete|Geodata Tools Delete]]_ tool permanently deletes listed geodata from the disk. The tool uses the standard ArcGIS ‘Delete (Data Management)’ tool. For more detailed help see [ESRI Help for the ‘Delete (Data Management)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/delete.htm).

4. The _[[Geodata > Describe|Geodata Tools Describe]]_ tool inspects all input geodata and reports on the geodata properties such as geodata type, extent, projection, gird cell size, etc.. For a full description of these parameters see the Grid Garage User Manual and [ESRI Help for reporting on dataset properties](http://desktop.arcgis.com/en/arcmap/latest/analyze/arcpy-functions/dataset-properties.htm). 

5. The _[[Geodata > Display|Geodata Tools Display]]_ tool will load all the geodata, listed in the input table selected in 'Table for Geodata', into your ArcMap display frame. 

6. The _[[Geodata > Generate Names|Geodata Tools Generate Names]]_ tool provides a first stage in safely renaming datasets according to a set pattern. The tool generates candidate names for geodata listed in the items table, which can then be applied using the _Geodata > Rename_ tool.

7. The _[[Geodata > List Workspace Tables|Geodata Tools List Workspace Tables]]_ tool searches through the input workspaces that you select and generates a list of all the table items it finds.  For all the Grid Garage results tables it also reports on the data and time they were generated. This tool can be useful for generating a chronological list of all the GIS operations undertaken using the Grid Garage tools, which is sometimes referred to as ‘lineage’ in dataset metadata statements.

8. The _[[Geodata > Rename|Geodata Tools Rename]]_ tool renames the input geodata by applying the new file names (to the original geodata) generated by the _Geodata > Generate Names_ tool. 

9. The _[[Geodata > Search|Geodata Tools Search]]_ tool returns a table listing all the geodata found in the given workspace(s) in a ‘results table’ illustrated in the example below. The results table stores the path to each of the geodata items in the ‘geodata’ field. This table can then be used as an input into any of the other Grid Garage batching tools. If you want to restrict the processing to only selected rows (geodata items) then you need to ensure the ‘Output Workspace’ is a ‘file geodatabase’, or GDB. If you choose a folder for the Output Workspace then the output table will be written to a comma-delimited (CSV) text file which will not allow you to select rows for processing when using the table as input for Grid Garage tools.

10. The _[[Geodata > Select|Geodata Tools Select]]_ tool allows you to build a new geodata input table by browsing to and manually selecting individual geodata items to include in the table. The tool will not search sub-folders like the _Geodata > Search_ tool does.

### [[Metadata Tools|Metadata Tools]]

1. The _[[Metadata > Create Tips Table|Metadata Tools Create Tips]]_ tool is a custom tool used to generate a table that contains all the fields you want to be included in the MCAS-S TIP file. This is the first step in generating the TIP metadata files for all the rasters in your MCAS-S datapack (stack of aligned rasters).

2. The _[[Metadata > Export Metadata|Metadata Tools Export Metadata]]_ tool is used to export GIS metadata to an XML and HTML file format. For more detailed information see the [ESRI Help documentation for this tool]( http://desktop.arcgis.com/en/arcmap/Latest/tools/conversion-toolbox/export-metadata.htm).  If geodata only has metadata in ArcGIS, i.e. not on an online metadata portal, then you can use this tool to generate a HTML metadata file which you can link to using the MCAS-S TIP file.

3. The _[[Metadata > Export tips|Metadata Tools Export tips]]_ tool is used to generate the MCAS-S TIP text files once you have finished building the ‘Tips Table’ using the _[[Metadata > Create Tips Table|Metadata-Tools-Create Tips]]_ tool.

4. The _[[Metadata > Import Tip Files to Table|Metadata Tools Import Tip Files to Table]]_ tool allows you generate a ‘Tips Table’ from existing MCAS-S TIP files.  You can then modify the Tips Table by updating field values and/or adding new fields, and then export out (generate new) MCAS-S TIP files using the _[[Metadata > Export Tips|Metadata Tools Export Tips]]_ tool.

### [[Raster Tools|Raster Tools]]
1. The _[[Raster > Aggregate|Raster Tools Aggregate]]_ tool is used to generate reduced-resolution versions of rasters, that is, from small to larger pixels. Each output cell contains the Sum, Minimum, Maximum, Mean, or Median of the input cells that are encompassed by the extent of that cell. The tool uses the standard ArcGIS ‘Aggregate (Spatial Analysis)’ tool. For more detailed help see [ESRI Help for the ‘Aggregate (Spatial Analyst)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/spatial-analyst-toolbox/aggregate.htm).

2. The _[[Raster > Band Properties|Raster Tools Band Properties]]_ tool inspects all input rasters and reports on the  properties for each of the raster bands such as: gird cell size, minimum, maximum, data type etc.. For a full description of these parameters see the Grid Garage User Manual and [ESRI Help for reporting on dataset properties](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/raster-dataset-properties.htm). 

3. The _[[Raster > Block Statistics|Raster Tools Block Statistics]]_ tool Partitions the input into non-overlapping blocks and calculates the statistic of the values within each block. The value is assigned to all of the cells in each block in the output. This is illustrated in Figure 13 below. If the data type of the input raster is floating point then only a subset of the statistics will be available (MEAN, MAXIMUM, MINIMUM, RANGE, STD and SUM. For more detailed help see [ESRI Help for the ‘Block Statistics (Spatial Analyst)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/spatial-analyst-toolbox/block-statistics.htm).

4. The _[[Raster > Build Attribute Table|Raster Tools Build Attribute Table]]_ tool builds the raster attribute table (RAT) for raster feature classes that do not have one. The tool uses the standard ArcGIS ‘Build Raster Attribute Table (Data Management)’ tool. For more detailed help see [ESRI Help for the ‘Build Raster Attribute Table’ Tool in the Data Management Toolbox](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/build-raster-attribute-table.htm).

5. The _[[Raster > Calculate Statistics|Raster Tools Calculate Statistics]]_ tool calculates statistics for raster geodata which allows ArcMap to properly stretch and symbolize raster geodata for display. The tool uses the standard ArcGIS ‘Calculate Statistics (Raster)’ tool. For more detailed help see [ESRI Help for the ‘Calculate Statistics’ in the Raster Toolbox](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/calculate-statistics.htm).

6. The _[[Raster > Clip|Raster Tools Clip]]_ tool clips out a subset of a larger raster geodata based on either a bounding extent or a polygon feature. The tool uses the standard ArcGIS ‘Clip (Raster)’ tool. For more detailed help see [ESRI Help for the ‘Clip (Raster)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/clip.htm).

7. The _[[Raster > Copy|Raster Tools Copy]]_ tool copies raster geodata to a new location.  It also allows you to change some of the format/attributes of the raster geodata when copying. For more detailed help see [ESRI Help for the ‘Copy Raster (Data Management)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/copy-raster.htm).

8. The _[[Raster > Lookup by Table|Raster Tools Lookup by Table]]_ tool creates multiple rasters by looking up values found in another field in the table of the input raster. For more detailed help see [ESRI Help for the ‘Lookup (Raster)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/3d-analyst-toolbox/lookup.htm).

9. The _[[Raster > Reclass by Table|Raster Tools Reclass by Table]]_ tool Reclassifies (or changes) the values of the input cells of a raster using a remap table.The tool uses the standard ArcGIS ‘Reclass by Table (Spatial Analyst)’ tool. For more detailed help see [ESRI Help for the ‘Reclass by Table (Spatial Analyst)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/spatial-analyst-toolbox/reclass-by-table.htm).

10. The _[[Raster > Reproject|Raster Tools Reproject]]_ tool reprojects raster geodata from one projection to another. The tool uses the standard ArcGIS ‘Project Rasters (Data Management)’ tool. For more detailed help see [ESRI Help for the ‘Project Rasters (Data Management)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/project-raster.htm).

11. The _[[Raster > Resample|Raster Tools Resample]]_ tool alters the raster geodata by changing the cell size and resampling method. The tool uses the standard ArcGIS Resample (Data Management) tool. For more detailed help see [ESRI Help for the ‘Resample (Data Management)’ tool](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/resample.htm).

12. The _[[Raster > Set NoData Value|Raster Tools Set NoData Value]]_ tool replaces all ‘NoData’ pixels with a user-defined value. The tool uses the standard ArcGIS ‘Copy (Data Management)’ tool. For more detailed help see [ESRI Help for the ‘Change NoData cells to a value’](http://desktop.arcgis.com/en/arcmap/latest/tools/spatial-analyst-toolbox/h-changing-nodata-cells-to-a-value.htm).

13. The _[[Raster > Set Value to Null|Raster Tools Set Value to Null]]_ tool replaces a user defined value to Null or ‘NoData’.  The tool uses the standard ArcGIS ‘Copy Raster (Data Management)’ tool. For more detailed help see [ESRI Help for the ‘Setting Values to NoData with Set Null’](http://desktop.arcgis.com/en/arcmap/latest/tools/spatial-analyst-toolbox/setting-cell-values-to-nodata-with-setnull.htm).

14. The _[[Raster > Transform|Raster Tools Transform]]_ tool applies simple transformations to the raster geodata values. Options include: Standardise, Stretch, Normalise, Log, Square root and Invert.

15. The _[[Raster > Tweak Values|Raster Tools Tweak Values]]_ tool is used to tweak, or change, raster values. The changes can be restricted to a smaller range of values by applying a floor and ceiling, be scaled, translated and also converted to integer data type.  The changes to the pixel values are undertaken in the order they’re presented in the tool, ie. 1) Rescaling between a floor and ceiling, 2) Scale Factor, 3) Constant Shift and 4) Integerise. 

16. The _[[Raster > Values at Points|Raster Tools Values at Points]]_ tool reports on the values of pixels under each point in the Feature Dataset for each raster grid in the ‘Table of Rasters’ table. The values are written to the output results table. For more detailed [ESRI Help see 'Extract Values To Table'](http://desktop.arcgis.com/en/arcmap/latest/tools/geostatistical-analyst-toolbox/extract-values-to-table.htm).

_**[[>>> NEXT PAGE >>>|Technical documentation for Grid Garage tools]]**_

