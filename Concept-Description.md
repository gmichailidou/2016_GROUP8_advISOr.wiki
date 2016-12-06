# TRANSPORTATION FOR ALL
 
## USER AND NEED

The present SDSS is created to support a Public Transport Operator that owns buses, trams and metros to apply an EU Policy which targets to reduce cars use in the cities. Particularly, the aim of the application is to help the user to decide how its services can be improved to motivate people use more often the public transport. The decision taken by the user is a result of a targeted process since the developments are related with the most critical parameter, which is the cost.

![Image0](https://github.com/gmichailidou/GEO1005-1/blob/master/support/image%202.jpg)

## GENERAL USER REQUIREMENTS

Mainly the target of the public transport operator is to improve its provisions in such a way that the cost and the quality of the services are the optimal. This can be achieved by solving the problem from different aspects, thus the requirements of the stakeholder are defined thoroughly: 
* _Provide services to isolated areas_ contributing with this way to the development of such areas, to the mitigation of urbanization and to the decrease of cars use. This, implies conversion of the existing road network with an optimal solution, which is needed to be a combination of a low cost and high quality construction.
* _Improve its services for highly density areas_ especially for the routes that lead to the city centres, areas with facilities (hospitals, schools, universities, governmental organizations, working places, supermarkets), attractions and entertainment places (archaeological places, football fields). 
* _Improve the journey quality_ by transferring as much passengers as possible in each transportation mode. The overload of the mode can cause annoyance to the passengers, which can possibly lead to a rare use of the public transport. 
* _Decrease the waiting time of the passengers_ by ensuring that the provided network is integrated. As a result, the buses will be able to quickly connect the surrounding areas to a nearby station, which in turn offers access to trains.
* _Motivate citizens to travel with public transport during night time_ in order to contribute to the elimination of car accidents after the consumption of alcohol. 
* _Provide optimal alternative solutions in cases of network maintenance/damages etc._



## THE APPLICATION AND ITS PARAMETERS

The Transportation For All (TFA) application is designed to offer a solution for the isolated areas - or better - for the areas that do not have a good connection with the existing public transport network. The idea behind the app is that tools, referring to the contributing parameters, are given to the user to provide him with the capability to end up in different scenarios and choose the most appropriate for each case. These parameters are the density of population, the travel distance of an inhabited area from the nearest mode/s, the age of the people, the existing itineraries, the “important” destinations and the specific period of time during a day chosen for analysis.


## HOW?

## Step 1: Detection of isolated areas

Firstly, the user has to define the areas that are not (well) connected to the current public network for a specific time period. To achieve that, he has to define a radius from each station/node of the selected mode/s to check whether and which areas are not covered by the network. In particular:

a.	The user can select mode/s to filter the analysis based on what mode he believes is most suitable/easy/feasible to improve in the observed area. This is something that the user defines based on the visualised information, i.e. the background map, the existing network and the surroundings, the basic rules for the implementation of a specific mode network and his empirical knowledge. 

b.	The user has to choose for which day and for which time period of a day (by giving the desired start and end time) he wants to make the analysis. As a result, only the available itineraries and their stops will be visualised in the map. 

c.	Afterwards the user has to classify the population according to the inhabitants’ age. The following step is to extract and visualize statistics about the age group which represents the majority in each neighbourhood.

d.	Subsequently, the user needs to define an offset distance from each neighbourhood to find out if there are mode nodes in the “nearby” area to serve the inhabitants. The distance is based on the statistics extracted in the step (c) and can be between a range of 400 and 800m. This is necessary, since the age of the people is usually related to their physical skills. Therefore, it is assumed that a neighbourhood with mainly young people can a bit more far away from a node mode in comparison with a neighbourhood mainly with elderly people (more demanding facilities are required).

e.	As a result of the previous step, the user can see which settlements do not have easy access to the current public network, by processing the mode nodes/stops with the buffer distances. The neighbourhoods along with their offset distance in which no mode stops are included, can be defined as isolated areas. 

f.	In order to indicate in which of those isolated areas the public transport services need to be improved, the user needs to consider the total population of each isolated neighbourhood by defining a threshold. If the population of an isolated neighbourhood is very small, then there is no reason to improve the public transport network. 

## Step 2: Improvement of public transport provisions

Three possible methods to improve the public transport provisions are given: improving an existing itinerary (extra node for a mode), increasing the availability of specific itinerary/ies or creating a new itinerary. 

a.	Initially, the user should choose from which isolated area is going to start the analysis. One by one the isolated areas must be chosen and analysed in a different way since they arise from different contributing factors and thus require different solution.

b.	Then the user can require a proposed method to improve the network for the specific AOI. Therefore, the user needs to define the parameters that will help the plugin to process the data of the filtered isolated area. The different cases in which the AOI may be included, the parameters that the user should specify and the proposed by the system solution are given in the table below: 

![Proposed solutions] (https://github.com/gmichailidou/2016_GROUP8_TFA/blob/master/support/Proposed%20solutions.png)
 
For example: The case 2 occurs when there is an itinerary that passes from the observed area but is not available for the filtered day-time period and its route includes stops that are not useful to have for the specific period of time. In detail, it is assumed that the analysis is executed for after midnight cases and the existing itinerary has as destination a university and does not pass from the centre. 

For the parameter “destination/passes by” the user has to provide the coordinates of the desired destination.

c.	According to the proposed by the system solution the user has to “take action”!

* If the given solution is to “Make the itinerary available for the analysed time-slot” the literally that is the exactly what the user has to do.

* If the given solution is to “Create a new itinerary” then the user needs to use the related tools and give the coordinates of the starting, ending and intermediate points by clicking on the map.

* If the given solution is to “Insert a node in the isolated area and connect it with the station of the nearby (Itinerary extension)” then the user needs to provide the new node (or nodes) on the map and let the system create the extra route.

* If the given solution is to “Modify the current itinerary of the nearby area or Create new itinerary”, then the user needs to consider the extra time that will be added on the current route and if that will be effective or will cause annoyance to the passengers. Therefore the user must provide a tolerance for the permitted extra time that the route can have. In addition, the user needs to provide the extra node/s in the isolated area and the extra node/s that needed in order to include the desired location in the itinerary. If travel time increases less than the given tolerance then the itinerary will be modify, otherwise the user has to “Create a new itinerary” (see second option). 


![Image 1](https://github.com/gmichailidou/GEO1005-1/blob/master/support/20161201_194150.jpg)

## Storyboard

![](https://github.com/gmichailidou/2016_GROUP8_TFA/blob/master/support/story.jpg)