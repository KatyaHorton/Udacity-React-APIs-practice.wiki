## Point the location using lat-long coordinates: 
1. Create lat-long variable (lat-long literal object): 

```Javascript
var Moscow = {lat: 55.8190, lng: 37.4987};
```

2. Make it appear using  **marker** icon.

Markers can be constructed: 

1) in the initialised function
2) upon action (like clicking a button).

Create a new marker instance using ```Google.maps.marker``` object

```Javascript
var marker = new google.maps.Marker({
 position: voikovskaya,
 map: map,
 title:'First Marker'
});
```


## Info windows

Create a new info window instance 

- using ```google.maps.InfoWindows```
- add content 
- add listener to the marker telling when and where to open InfoWindow

```Javascript
var infowindow = new google.maps.InfoWindow({
  content: '<div>Kots live here</div>'
}); 			  
marker.addListener('click', function(){
  infowindow.open(map, marker);
  });
```
In the ```.open(map, marker)``` we pass in:

- ```map``` which we want to open
- ```marker``` where to anchor it (if we don't pass in marker, we would need to give the infowindow the ```position``` property where it should open)