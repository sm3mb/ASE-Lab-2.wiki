This lab is to make a single page application using bootstrap to show the weather details for a given city name, state name.

[Youtube video](https://youtu.be/Agp2i691mpc)

To get the weather details we used the following Apis 
1. http://api.openweathermap.org/data/2.5/weather?q=Kansas,MO&APPID=f6ccf06846f34432b0fcdd57ec7ae65a
2. http://api.openweathermap.org/data/2.5/forecast?q=London,uk&APPID=f6ccf06846f34432b0fcdd57ec7ae65a 

Working:
* In UI there will be 2 input fields City, State name and a Get Weather details button. 
![](https://github.com/sm3mb/ASE-Lab-2/blob/master/screenshots/UI.png)
* City name is the mandatory field. If we click Get Weather details button without entering the city name alert will be displayed with message “City name should not be empty!”.
![](https://github.com/sm3mb/ASE-Lab-2/blob/master/screenshots/City%20Alert.png)
* If we enter wrong city/state name or invalid name on checking the Api response status code. If the response code is 404 then we are displaying alert message “Please check city/state name!!!”.
![](https://github.com/sm3mb/ASE-Lab-2/blob/master/screenshots/Invalid%20Alert.png)
* On getting the success response ie. the response code is 200 then we are displaying the current forecast and hourly fore cast details.
![](https://github.com/sm3mb/ASE-Lab-2/blob/master/screenshots/Result.png)
