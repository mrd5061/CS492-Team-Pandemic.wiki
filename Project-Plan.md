**About**

This is an edited version of the project plan our team generated in response to the original specification document. The original document included diagrams that are documented elsewhere in the wiki.

# Introduction:

Our team will develop models and an interactive web interface similar to https://covidactnow.org/ which allows users to choose from multiple parameters in calculating the models. Our models will be based on publicly available data from multiple sources, which we will retrieve by web-scraping, and APIs, import this data to a database, calculate statistical models, and display the data and models in a tabular format and clickable, map-based format.
 
 
**User Perspective:**

Based on the requirements from the project spec, The website will feature a large, interactive choropleth world map like the one featured on https://covidactnow.org/ but expanded to the entire globe. 
Clicking on a state within the US,  will display different model parameters/data/graphs/tables specific to that region.
The user will be able to toggle different model parameters on and off via intuitive controls.
 
**Client:**

Our client is the instructor, Bill Pfeil. The client’s requirements are outlined in the project proposal and are open to change due to the current and changing situation of the COVID-19 pandemic.   
 
**Client Requirements (As of Submission):**

The site should have: 

* A clickable map
* It should have various model parameters that can be turned on or off
* It should have a description of the model currently employed (listing parameters currently active)
* It should utilize real-time data
* It should display results in tabular and graphical formats, that are easy to understand and useful for decision-making
* The model should:
* Be very similar to, or based on existing models. 
* Incorporate different assumptions and scenarios. And be able to toggle these assumptions or scenarios on and off
* Have the ability to cross-verify at least one other model, such as the one in covidactnow.org

Granular Requirements:

* Responsive Website (works on desktop or mobile) with backing database
* Website accepts input data from one or more sources
* Website is location-aware and can present local information
* Website employs reasonably sophisticated pandemic model
* Page to select a world region from a map and display model results
* Results page including graphs and tabular data
* Must be easy to use and understand
 
 
**Software Structure:**

As per the requirements, we will generate a responsive website with a backing database and server that is intuitive to use and presents data gathered from outside sources through APIs or web scraping in a clear, concise manner.
The website will present the current total of reported cases and deaths for the area as well as future projections for these statistics. 

We will use the following languages and Libraries in development: Html, Css, Javascript & React for building the user interface, Python & SQL for backend database tasks.

For web scraping tasks, we will use Python and Beautiful Soup to create JSON objects to structure data.
We will utilize Amazon AWS’s free tier products for the Cloud Server and PostgreSQL Database. 
The database will process .csv files from available data sources and utilize the JSON objects from our web scraper.
For each state, we will implement a data model, and display relevant collected data, about the number of confirmed cases and the number of deaths. We will implement the SEIR model. A user will be able to view each state, and by default, the model’s graph will display the state’s number of hospital beds per square mile overlaying the model’s graph, and allow users to adjust the transmission rate, and update the model’s graph, recalculated with the new transmission rate.
We will utilize the D3.js library for the visualization graphics and the interactive choropleth map.

**Stretch Goals**

* Include a Self Reporting Feature to allow users to report their symptoms and include this data in the model with US county level detail where applicable.
* Include more areas of the globe.
* Include user added multimedia content with a non-relational database.
* Include a simple simulation to show the impact of differing levels of social distancing
* We may also include other factors into our model, dependent on reliable sources of data. Some factors we may include are: 
   * citizens with pre-existing conditions (asthma, respiratory issues, cancer, etc.)
   * income
   * air pollution levels. 
   * As the COVID-19 situation is ongoing, other factors may become relevant and worth considering as well.

Tasks To Accomplish By Team Member:

Meghan
* Database development/management
* Deployment/Github Repo management
* Testing
* Final Report

Daniel
* Visualizations
* Front End Development 
* Mid Point Report
* Final Demo Video

Amanda
* Server
* Model
* Data scraping
* Backend Development
* Final Poster

