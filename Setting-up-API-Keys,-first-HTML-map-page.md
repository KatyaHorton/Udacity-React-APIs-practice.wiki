## Setting up API Keys 

For setting up APU Keys for different types of Google Maps:
- go to [Google APIs Console](https://console.developers.google.com/apis/dashboard)
- sign in with your google account
- select project 
- create project 
- choose API 
- credentials 
- create credentials
- API Key 
- Browser Key
- name your API Key something descriptive
 

###  Get mapping! 

## Creating MAP HTML page 

Load the map into your site: 

1. Script line into HTML to load the API 
- that loads the JS definition, when the page starts loading in the browser
- we load JS here ASYNC, so the page will render when JS API loads
- ```callback=initMap```  callback function will execute when the API is downloading 
- if you are not immediately using APIs functionality you can put the same instructions inside a function and call it only when you plan to use it 
-loading it async -gives you more speed
-  ```/maps.googleapis.com/``` -main point where we load it from 
- ```v=3```- calling version 3 of the API 
-```key=MYAPIKEY``` paste the API Key you've generated 

(or client ID, if you are Maps Api Premium customer)

2. HTML element with an ID of ```map``` + CSS:

```HTML
<div id='map'></div>
```

```CSS
  #map {
   height: 100%;	
  }
```

3. Creating  new map instance with JavaScript: 
 - 1) where to load it i  HTML
 - 2) what part of the world to show
 - 3) in how much detail

```Javascript
var map;
function initMap() {		
//constructor creates a new map, only center and zoom are required 
  map = new google.maps.Map(document.getElementById('map'), { 
    center: {lat: 40.7413549, lnd: -73.9980244},
    zoom: 13				
            });
}
```


**Lat Long Literal** - Center is **latitude** and **longitude**

Zoom - up to 21.