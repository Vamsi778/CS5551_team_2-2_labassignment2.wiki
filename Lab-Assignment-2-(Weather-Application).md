# Objective : To create a single page application using bootstrap framework 1)Which gives weather for a specific city 2) Also gives hourly data of weather for the next 8 hours.
***

# Submitted By 
## 1)Vamsi Draksharam : Class ID -9 

## 2)Goutham Gandreddi : Class ID -11

***
### Contribution 
* Vamsi Draksharam - Created the AppComponent and the Weather Service and made the GET request to Weather API.
* Goutham Gandreddi - Extracting all the necessary hourly weather data returned from the JSON object and creating and displaying the view .

### Weather Application
1. Created a Single Page Weather Application using using Angular-6,Bootstrap,HTML,CSS.Where we provided the **'User'** two text-boxes; one for entering **"City Name"** & another for entering the **"State Name"** . We have also provided a **"Search button"** , so that if the user clicks it, the weather forecast is displayed.

![](https://github.com/Vamsi778/CS5551_team_2-2_labassignment2/blob/master/Screenshots/IMG%201.png)

2.The User can enter the desired City & State name and click on the search button to get the weather forecast like;Location ,temperature in both (F/C) ,Wind speed , wind direction and humidity.

* Below is the URL formed when the user entered Miami as city & Florida as state .
> http://api.wunderground.com/api/4bbbc25f4f5946dd/conditions/hourly/q/FL/Miami.json

*Below is the screenshot for the above URL with Miami city

![](https://github.com/Vamsi778/CS5551_team_2-2_labassignment2/blob/master/Screenshots/IMG%202.png)

3.We have also gathered the Hourly weather information in the city user requested and generated a table with the below columns. **(Hour - Weekday - Condition - Temperature - Feels Like - Wind Speed - Direction - Wind direction - Degrees - Humidity)**

![](https://github.com/Vamsi778/CS5551_team_2-2_labassignment2/blob/master/Screenshots/IMG%203.png)


***

### Validations for negative scenarios : 
 We have also provided certain cases where, if the user enters unusual data, 

* If there are no such cities & state" No Cities match your search query ", is displayed.

![](https://github.com/Vamsi778/CS5551_team_2-2_labassignment2/blob/master/Screenshots/Screen%20Shot%202019-02-04%20at%207.57.25%20PM.png)

* If the entered city is not in the requested state"We could observe a mismatch in city & state , kindly verify if the State has corresponding city or not", is displayed .

![](https://github.com/Vamsi778/CS5551_team_2-2_labassignment2/blob/master/Screenshots/Screen%20Shot%202019-02-04%20at%207.56.36%20PM.png)


***

### Code Snippets from **src** 

* Below is the snippet of `**app.component.ts**` file. 
The user entered data is taken and a **URL* is generated in - App Component-  and sent to a " service class " in order to make a HTTP GET request to the **"wunderground API"**.
![](https://github.com/Vamsi778/CS5551_team_2-2_labassignment2/blob/master/Screenshots/Screen%20Shot%202019-02-04%20at%208.20.21%20PM.png)


* Below is the snippet of the main service file **weather.service.ts** , which will make a request to the Wunderground API with a **GET request**  and return the JSON object and pass it back to the AppComponent.
![](https://github.com/Vamsi778/CS5551_team_2-2_labassignment2/blob/master/Screenshots/Screen%20Shot%202019-02-04%20at%208.20.29%20PM.png)

* This is the screenshot of the **app.component.html** .
![](https://github.com/Vamsi778/CS5551_team_2-2_labassignment2/blob/master/Screenshots/Screen%20Shot%202019-02-04%20at%208.20.48%20PM.png)