_API strings_ are used to identify values or functions within KSP, such as v.altitude which is mapped to the altitude of the vessel you are currently flying. The API strings which are currently supported can be discovered by reading the [DataLinkHandlers](https://github.com/richardbunt/Telemachus/blob/master/Telemachus/src/DataLinkHandlers.cs) source file. In time this page will be expanded to include a more human readable form of the API strings. 

###p.paused
 
Returns an integer indicating the state of the game

* 0 - KSP is in the flight scene and not paused
* 1 - KSP is paused
* 2 - Out of power
* 3 - Antenna is off
* 4 - Antenna not found