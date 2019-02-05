# Objective : To create a single page application using bootstrap framework 1)Which gives weather for a specific city 2) Also gives hourly data of weather for the next 8 hours.
***

# Submitted By 
## 1)Vamsi Draksharam : Class ID -9

## 2)Goutham Gandreddi : Class ID -11

***

### Weather Application
1. Created a Single Page Weather Application using using Angular-6,Bootstrap,HTML,CSS.Where we provided the **'User'** two text-boxes; one for entering **"City Name"** & another for entering the **"State Name"** . We have also provided a **"Search button"** , so that if the user clicks it, the weather forecast is displayed.

#IMG 1

2.The User can enter the desired City & State name and click on the search button to get the weather forecast like;Location ,temperature in both (F/C) ,Wind speed , wind direction and humidity.

* Below is the URL formed when the user entered Miami as city & Florida as state .
> http://api.wunderground.com/api/4bbbc25f4f5946dd/conditions/hourly/q/FL/Miami.json

*Below is the screenshot for the above URL with Miami city

#IMG 2

3.We have also gathered the Hourly weather information in the city user requested and generated a table with the below columns. **(Hour - Weekday - Condition - Temperature - Feels Like - Wind Speed - Direction - Wind direction - Degrees - Humidity)**

#IMG 3


***

### Validations for negative scenarios : 
 We have also provided certain cases where, if the user enters unusual data, 

* " No Cities match your search query ", is displayed, if there are no such cities & state.

* "We could observe a mismatch in city & state , kindly verify if the State has corresponding city or not", is displayed , if the entered city is not in the requested state.