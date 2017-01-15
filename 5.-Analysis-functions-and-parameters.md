On this page the attributes of the Public Transit Stop Calculator tool are discussed. How these attributes are calculated is also described. 

**Land use:** this data originates from the Dutch 'BBG_2012' dataset. The features are geometric objects which represent the land use at that location, like dwelling areas, enterprise areas, infrastructure areas, forest, etcetera. This dataset is modified: a couple of attributes are deleted from the original dataset but a new attribute is added, named 'CoverScore'. CoverScore is the attribute which will be calculated for each geometric feature each time, showing the 'need for a public transit stop' at that location based on the user preferences. <br>
<br>
**Population density:** this attribute is calculated from data originating from the Dutch CBS dataset of 2015. This dataset uses neighborhoods as spatial features. The number of inhabitants of a neighborhood is divided by the total area of that neighborhood. These values are calculated once and are not modified by the plugin anymore. <br>
<br>
**Public Transit Accessibility:** this attribute shows the accessibility of each neighborhood with public transportation. It does so by dividing the total area of a neighborhood by the surface area of public transportation stops of each modality in that neighborhood. The type of public transportation stop matters here, because people seem to be able to walk or bike a bigger distance for a train station than for a bus stop. That is because train stations have usually better and faster connections to places further away. The value is calculated by creating buffers around the stop, which the user can select based on his professional knowledge. The user can for example select a buffer with radius 600 meters for train stations, and 400 meter radius for the other three kind of stops. When the buffers are created, they are dissolved together. Thereafter the areas accessible with public transportation are intersected with the neighborhood areas. Then the area which is not accessible with public transport is divided by the total area of the neighborhood. See example below. 

![](https://raw.githubusercontent.com/NiekB4/2016_Group07_Transit-BuiltEnvironment/610809249d95f8a12f4fb4d636ec32459bdf1664/wiki_info/PTSC_example_accessibility_pct.png)

 The higher this score, the higher the need for an extra public transportation stop in the neighborhood. <br>
<br>
**Current modal share:** the attribute shows the modal share in each neighborhood. The data is given. <br>
<br>
**Public transport suitability score:** an aggregated score of the three previous scores. <br>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>