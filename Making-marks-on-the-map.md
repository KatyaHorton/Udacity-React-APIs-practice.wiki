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


