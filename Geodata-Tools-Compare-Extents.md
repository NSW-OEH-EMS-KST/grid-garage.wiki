This tool compares the extent of each of the geodata items listed in the input table with the extent of a specified geodata item or area of interest (aoi). In the output table the tool reports on the following:
    1. contains aoi (the aoi is completely within the intput geodata)
    2. within aoi (the input geodata is completely within the aoi)
    3. disjoint aoi (there is no overlap between the input geodata and the aoi)
    4. overlaps aoi (the input geodata overlaps the aoi)
    5. equals aoi (the extent of the input geodata is exactly the same as the aoi)
    6. touches aoi (the input geodata and the aoi share one boundary)
Note that this tool compares the extent, or the bounding rectangle, of the two geodata items, not their actual geometry.