**Spatial Decision Support Systems - Group 7**

Neeraj Sirdeshmukh,
Cheng-Kai Wang,
Niek Bebelaar


_**User Concept**_

**Select one of the scenarios**

We chose the urban planning scenario. 

**Select one user group**

The user group is the group of urban planners that work at the municipality office in Rotterdam. These are the people that will be using our SDSS tool to aid in their decision making and in their daily duties and responsibilities. 

**Define one application/activity**

Our goal is to build a Spatial Decision Support System that will aid municipality planners in Rotterdam in determining where to build a new public transport stop within the city. This could be a bus, train, or tram stop. We will look at a variety of factors, such as distance and time to existing transport stops, population density, land use, cost (based on all these factors), current modal share and other factors to generate an output raster or vector layer that displays the most suitable areas for constructing the new public transport node. 

**Develop a use case, tell a story for the actor**

Kees Stam is an urban planner who works at the Gemeente office in Rotterdam. He has been working there for a couple of years now. He drives to his workplace every day. Over the course of the past couple of years, he has witnessed the immense congestion on the roads due to the rapid increase in vehicles in the city. He notices after every couple of months, it takes him longer and longer to reach his office in the morning and come back to his home in the evening, especially during the rush hour. He seeks to understand and analyze the current traffic patterns within the city, and discuss these with his colleagues at the meeting he has with his team today. Kees finds out at the meeting that the city of Rotterdam has enough of a budget to initiate a project to construct a new public transport stop in the city. One of the main goals of such a project is to increase the percentage of people with access to public transport, and decrease the dependence on the car as a means of transportation. 

Moreover, he decides to use our SDSS tool to aid in this effort. The tool creates a map in which for every neighborhood in Rotterdam several important factors with regard to public transport are calculated. These factors are the current land use, the population density, the distance to existing transport nodes, the cost of the construction, and the current modal share, of each neighborhood. To create this map, Kees also has the ability to select the importance of each factor. When Kees is satisfied with the settings, the map is loaded and can be saved as a scenario. Kees has the ability to create more scenarios, as much as he wants! The next step for Kees is to add public transit stops to the saved scenarios. He selects a certain scenario, chooses which kind of stop he wants to add (a bus stop, subway stop, tram stop, or train stop) and then he zooms in on the map and clicks on a location where he wants to add that stop. Maybe the neighborhood Ommoord, where he lives, might need an extra bus stop? Or the business area Rivium, close to the Van Brienenoordbrug, might need an extra tram stop? Or in the business area Spaanse Polder, in the north of the city, an extra bus stop. Kees can select them, one by one, or all together, and can save it as a new scenario. By clicking on each neighborhood the values for the factors are shown. When Kees is satisfied with the scenarios he created, the next step is to make a report. Kees can choose which scenarios he wants to discuss with his fellow colleagues. Then he can select which factors are important to incorporate in the report. Maybe Kees wants to have the initial scenario, together with three new scenarios, and then select for these three scenarios how many people now are covered by public transport, the new modal share in a neighborhood, the accessibility of public transit in the neighborhood, and/or how many public transport stops there are added. Kees can choose the factors he wants to include in the statistics of the final report. For every chosen scenario, the final report shows two maps: one map of the initial scenario and one map of the computed scenario, with a value for the 'PublicTransitSuitabilityFactor' per neighborhoord. The PTSF is calculated 'under the hood' and gives Kees a quick insight in the effects of the chosen scenario. The final report also shows the statistics. 

After using the SDSS tool, Kees informs his colleagues and gets a lot of appreciation for his invaluable insight and input during the meeting. At the end of the long workday, Kees goes home with a peace of mind. 

**Make diagrams of the user tasks flow**

https://github.com/NiekB4/GEO1005-Group7/blob/master/Schermafbeelding%202016-11-28%20om%2020.43.09.png?raw=true



<a href='https://postimg.org/image/3wcof3zqb/' target='_blank'><img src='https://s21.postimg.org/gazgffr8n/Schermafbeelding_2016_11_28_om_20_43_09.png' border='0' alt='Schermafbeelding 2016-11-28 om 20.43.09'/><br /><a target='_blank' href='https://postimage.org/'>photo uploader</a><br /><br />

**Mockup of GUI in QT Designer**

<a href='https://postimg.org/image/slpw6t6oz/' target='_blank'><img src='https://s21.postimg.org/457qcc5yf/Schermafbeelding_2016_11_28_om_20_49_32.png' border='0' alt='Schermafbeelding 2016-11-28 om 20.49.32'/><br /><a target='_blank' href='https://postimage.org/'>image upload</a><br /><br />

**Data model**

A figure of the datamodel for this project, created with UML.

<a href='https://postimg.org/image/4okmx748j/' target='_blank'><img src='https://s13.postimg.org/ntnw6yiwn/UML_SDSS.jpg' border='0' alt='UML_SDSS'/><br /><a target='_blank' href='https://postimage.org/'>online photo sharing</a><br /><br />