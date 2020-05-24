# Intro
This is the original spec document that our instructor provided us for this project. Several reference videos and links are included. 

## Specifications

**Instructor's note**: This is a fast-paced research project. Requirements are somewhat in flux and may change based on research. 

**Macro-Level Explanation of Project**:

We are living in a pandemic! In this situation, global leaders look to scientists and medical professionals, and scientists look to models. There are several currently available, the most famous of these coming from:
* https://arstechnica.com/science/2020/03/new-model-examines-impact-of-different-methods-of-coronavirus-control/
 (Links to an external site.)
* https://www.imperial.ac.uk/mrc-global-infectious-disease-analysis/news--wuhan-coronavirus/
 (Links to an external site.)

More focused, and interactive sites are available:
 https://covidactnow.org/
 (Links to an external site.)
 
There are also up-to-date sources that rely on web-scraping to provide inputs, such as https://ncov2019.live
 (Links to an external site.)

These models and sources need confirmation. What do the models include? What do they leave out? What about shelter-in-place and other social-distancing measures? How about the availability of PPE and ventilators? How about overtaxed medical staff? When is it really safe to ease restrictions?  What about people who ignore restrictions?  And many more including population density, culturally-determined interaction frequency, so-called "super-spreaders" or asymptomatic carriers.
Here are two new frequently updated data sources:
* https://github.com/nytimes/covid-19-data?fbclid=IwAR04PZVuNI3_0kHKo51EzUhrH5x6w-7hYLBhffr-kUlaCJA0I0YEWmFi9fw
 (Links to an external site.)
 
* https://github.com/CSSEGISandData/COVID-19?fbclid=IwAR3v9w883RX0ym6CpbPqKxVC73Kz7sZc8Q4QTN0Qqq4NmFjSCT2-E5tevcw
 (Links to an external site.)

Testing capabilities for COVID-19 are lagging in some countries. Even with testing, we could just be seeing the tip-of-the-iceberg. Could a citizen science approach be a helpful addition (to self-report symptoms, for example)?
Possibly helpful links:
Intro video to the math behind the models
 (Links to an external site.)

Cool Visual Simulations
 
* https://youtu.be/k6nLfCbAzgo

Stackoverflow ODE's with SciPy
* https://stackoverflow.com/questions/16909779/any-way-to-solve-a-system-of-coupled-differential-equations-in-python


**Requirements**:

Create a website with a web-based decision-making model similar to that employed in https://covidactnow.org/
 (Links to an external site.)
 , but with some aspects of other models.
The site should have: 
* A clickable map
* It should have various model parameters that can be turned on or off
* It should have a description of the model currently employed (listing parameters currently active)
* It should utilize realtime data
* It should display results in tabular and graphical formats, that are easy to understand and useful for decision-making
* The model should:
* Be very similar to, or based on existing models (Dammit Jim! I'm a programmer, not an epidemiologist!)
* Incorporate different assumptions and scenarios. And be able to toggle these assumptions or scenarios on and off
* Have the ability to cross-verify at least one other model, such as the one in covidactnow.org

**Granular Requirements**:
* Responsive Website (works on desktop or mobile) with backing database
* Website accepts input data from one or more sources
* Website employs reasonably sophisticated pandemic model
* Page to select a world region from a map and display model results
* Results page including graphs and tabular data
* Must be easy to use and understand

**Stretch Requirements**:
* Include more regions of the world
* Include more model parameters
* Include a web page that allows self-reporting of symptoms. Common symptoms for moderate to severe cases of COVID-19 
* include fever and a dry cough. Later the self-reporting of symptoms could be updated with test verification, perhaps allowing some confirmation of the self-reporting method. The data from the self-reporting could be used to fine-tune the underlying model assumptions.
* Others tbd as the current situation changes!
 
**Skills**:
* Responsive Website development
* Database / algorithms / models
* Web Server / REST Server
* Deployment

**Possible Division of Labor**:
* Front end Development (app / website)
* Server / Backend / Model
* Database / Deployment / Testing
