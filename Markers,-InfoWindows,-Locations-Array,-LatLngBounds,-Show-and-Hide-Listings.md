##  Marker

Point the location using lat-long coordinates: 

1. Create lat-long variable (lat-long literal object): 

```Javascript
var voikovskaya = {lat: 55.8190, lng: 37.4987};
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
- add listener to the marker telling when and where to open InfoWindow (in our case we ad a ```click``` event on the ```marker```)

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


## Display multiple locations (markers):

1. In the initialise function -  create an array of objects with some props: 

```Javascript
function initMap() {
...
 var locations = [
  {title: 'Trafalgar Tavern', location: {lat: 51.4846, lng: -0.0043}, image: "trafalgar.jpg"},
  {title: 'Cutty Sark Station', location: {lat: 51.4817, lng: -0.0085}, image: "Kots.jpg"},
  {title: 'Gipsy Moth', location: {lat: 51.4832, lng: -0.0085}, image: "Kots.jpg"},
  {title: 'Mogul', location: {lat: 51.4810, lng: -0.0093}, image: "mogul.jpg"},
  {title: 'Cutty Sark pub', location: {lat: 51.4864, lng: 0.0004}, image: "cuttySark.jpg"},
  {title: 'The Sail Loft', location: {lat: 51.4830, lng: -0.0115}, image: "sailLoft.jpg"},
  {title: 'Greenwich Tavern', location: {lat: 51.4798, lng: -0.0071}, image: "greenwichTavern.jpg"},
  {title: 'Champagne and Fromage', location: {lat: 51.4820, lng: -0.0093}, image: "Champagne.jpg"}
 ];
}	
```

Recommended to use [**Data Layer**](https://developers.google.com/maps/documentation/javascript/datalayer)

2. Add a blank ```markers``` array globally:

```Javascript
var markers = [];
```

3. Loop through ```locations``` to create one ```marker``` per location:

```Javascript
for (var i = 0; i < locations.length; i++) {
// Get the position from the location array.
  var position = locations[i].location;
  var title = locations[i].title;
  var image = locations[i].image;
// Create a marker per location, and put into markers array.
  var marker = new google.maps.Marker({
   map: map,
   position: position,
   title: title,
   animation: google.maps.Animation.DROP,
   id: i,
   image: image			  
});
// Push the marker to our array of markers.
  markers.push(marker);
// Create an onclick event to open an infowindow at each marker.
  marker.addListener('click', function() {
  populateInfoWindow(this, largeInfowindow);
});   
}
```

4. Create an infoWindow object: 

```Javascript
var largeInfowindow = new google.maps.InfoWindow();
```

5.  Create a separate function, passing in a ```marker```, which was clicked, and ```largeInfowindow``` we have created in the initialised function: 

Function does: 

- set the content of the infowindow to the marker's title and image
- open infowindow on that  marker

```Javascript
      function populateInfoWindow(marker, infowindow) {
// Check to make sure the infowindow is not already opened on this marker.
        if (infowindow.marker != marker) {
          infowindow.marker = marker;
          infowindow.setContent('<div>' + marker.title + '</div><img src=' + marker.image + '>');
          infowindow.open(map, marker);
// Make sure the marker property is cleared if the infowindow is closed.
          infowindow.addListener('closeclick',function(){
            infowindow.setMarker = null;		
          });
        }
      }
```

6. Adjust the map if any listings are outside of the zoom:

1) Create a new ```LatLongBounds``` instance, which captures the southwest and northeast corners of the view port:
 
```Javascript
var bounds = new google.maps.LatLngBounds();
```

2) We extend the instance for every marker that we make:

```Javascript
bounds.extend(marker.position);
```

2) We tell the map to extend it's bounds:

```Javascript
map.fitBounds(bounds);
```


## Show and hide listings: 

1. Add buttons (and a bit of HTML and CSS): 

```HTML
	<div class='container'>
			<div class='options-box'>
				<h1>Find a place to eat in Greenwich</h1>
				<div>
					<input id='show-listings' type='button' value='Show listings'>
					<input id='hide-listings' type='button' value='Hide listings'>	
				</div>
			</div>
			<div id='map'></div>
		</div>
```

2. Add evenListener to each button to make certain functions happen when buttons are clicked: 

```Javascript
		document.getElementById('show-listings').addEventListener('click', showListings);
		document.getElementById('hide-listings').addEventListener('click', hideListings);
```

3. Create ```showListings``` function: 

1) Do not set (remove from previous code) map parameter for the marker (map: map), it will be set will be set in the addListings function

2) Same with fitBounds

```Javascript
	showListings = () => {
			var bounds = new google.maps.LatLngBounds();
			markers.map(marker => {
				marker.setMap(map);
				bounds.extend(marker.position);
			})
			map.fitBounds(bounds);
		};
```


4. Add ```hideListenings``` function:

```Javascript
	hideListings = ()  => {
			markers.map(marker => {
				marker.setMap(null);
			})
		} 
```