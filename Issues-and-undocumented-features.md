If a processing action fails the tool will generate a _Fail Table_ which has the same name as the Results Table with a ‘_FAIL’ suffix. The Fail Results Table will list the geodata items that failed and the ArcGIS error message to help you diagnose the problem.  

You can then use the Fail Table as input into other Grid Garage tools to diagnose the problem or try a different approach to processing the geodata.

_Figure X. Fail table generated when the ‘Geodata > Copy’ tool could not copy some of the input geodata items_
![Fail table generated when the ‘Geodata > Copy’ tool could not copy some of the input geodata items](https://github.com/NSW-OEH-EMS-KST/grid-garage-3/blob/master/img/ggf6.png)

We have also found that sometimes when a tool crashes or causes fatal errors one solution is to create a new ArcMap project (mxd) and try the operation again. Or just close ArcGIS down and re-open the project before trying again.

To help us diagnose and fix any bugs could you please send the ‘gg3.log’ file, the location of which is reported in the ‘Results’ window (see Figure below). You can access the Results window by selecting the ‘Geoprocessing > Results’ menu item in ArcMap.

![Grid Garage debug file location](https://github.com/NSW-OEH-EMS-KST/grid-garage/blob/master/img/GG_DebugFile.JPG)

**_Location of the debug file is reported in the Results window._**

If you are still having problems running the tools please report the issue on the [Grid Garage GitHub Issues page](https://github.com/NSW-OEH-EMS-KST/grid-garage/issues), note that you will need to [create a GitHub account](https://github.com/join) to do this, or alternatively [email Tom Barrett](mailto:tom.barrett@environment.nsw.gov.au?subject=Grid_Garage_problem).

_**[[>>> NEXT PAGE >>>|Using Grid Garage tools in ArcGIS ModelBuilder]]**_