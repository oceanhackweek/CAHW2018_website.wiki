# Cabled Array Hack Week Project Ideas


* Create a tool which goes through the hydrophone data in OOI and clusters them in to categories based on their spectrogram signals. Find a way to visualize the results efficiently to identify clusters of ‘noise’,’marine mammal calls’, ‘earthquakes’, ‘human noises’.

* Create a tool to simultaneously visualize observations from sonar and hydrophone in the form of energy (with arbitrarily scaled units!)

* Watch the story of the water column unfold in real time. Plot multiple profiler datasets together on a time vs depth plot. Color points by value. Update continuously as new data comes in.

### Create 3D visualization of diffuse fluid plume being measured by 3D thermistor array. 
  * Rob notes a fun idea; it may be outside scope but just for the sake of sharing
    * This is something I’d do if I stumbled upon a little extra time
    * Select a temperature T on which to base an isotherm
    * Select a delta-temperature epsilon ‘margin of error’
    * At each time step interpolate the thermistor array to fine grid
    * e.g. 100 x 100 x 100
    * I loathe krigging so I’d probably make up some ad hoc scheme
    * Select out and record each grid point within epsilon of T
    * To csv file write as xyz-time-temp row
    * It would be fun to do 2 of these at the same time
    * The data capacity of WWT is 5 million data points for the time series
    * It would also be fun to interpolate between isotherms in time
    * Once you have all the rows written you care to see: Look at it
    * ...and of course loop it in time
    * It occurs to me a cold boundary would be helpful

### Instrument discovery, data grab, intercomparison

* Five data resources: 
  * CA-FK-M2M is Cabled Array M2M data access per Friedrich Knuth
  * GLODAP is a NOAA resource: Global ocean volumetric time series 
  * CMR: MSLA is a NASA resource, really OSU, mean sea level anomaly
  * CMR: MODIS CHL-A is a NASA resource, surface chlorophyll
  * ECCO2: JPL-curated global volumetric currents
  * ARGO: Drifter array
* How would one go about finding that these things exist?
  * With applicability to other such resources
* How would one connect with and query the respective archives?
  *Emphasis on automated mechanisms
  * Excoriations for systems that do not support automation
* Now I have the data… how do I examine it?
* Now I know how the data works… How do I intercompare?
* Now that I know how to intercompare… what are some interesting questions? 
