# Street view imagery

### Street view panorama: 

- **heading** - point of view (east or west)
- **pitch** - down or up on the building

To define dynamically heading and pitch for each of points: 

**1.** In ```populateInfoWindow``` function create:

1)  a new ```streetViewService``` object:

- gets the panorama image based on the closest location to the marker
- finds out which wayto point camera (heading and pitch)

2) ``` var radius```  - in case there is no street view imagery at the exact location

```Javascript
function populateInfoWindow (marker, infowindow) {
 if (infowindow.marker != marker) {
     infowindow.marker = marker;
     infowindow.setContent(
       ....
     });
//gets the panorama image based on the closest location to the marker
  var streetViewService = new google.maps.StreetViewService();
//radius the street View image will be looked within
  var radius = 50;
}

```

**2.**  Use ```streetViewService.getPanoramaByLocation``` function, passing in: 

1) position of the marker

2) radius

3) call ```getStreetView()``` (which will be defined in the code above)

```Javascript
streetViewService.getPanoramaByLocation(marker.position, radius, getStreetView);
```

**3.** ```getStreetView``` function: 


```Javascript
function getStreetView(data, status) {
				if (status == google.maps.StreetViewStatus.OK) {
					var nearStreetViewLocation = data.location.latLng;
					
//compute a heading based on the location of the street View and location of our marker		
//geometry libraray loads whebn the API is loaded by using libraries=geometry 			
					var heading = google.maps.geometry.spherical.computeHeading(
					nearStreetViewLocation, marker.position);	
					infowindow.setContent('<div>' + marker.title + '</div><div id="pano"></div>');
//set Our panorama options 
					var panoramaOptions = {
//position will be nearest street view we just located						
						position: nearStreetViewLocation,
//Point Of View - heading we just located and pitch 30 (looking just above the building)	
						pov: {
							heading: heading, 
							pitch: 30
						} 
					};

//creates panorama object and put it inside the info window with ID of pano
					var panorama = new google.maps.StreetViewPanorama(
					document.getElementById('pano'), panoramaOptions);
					
				} else {
					infowindow.setContent( '<div>' + marker.title + '</div><img src=' + marker.image + '>')
				}
			}

//use streetViewService to get closest image
//within 50 meters radius 			
			streetViewService.getPanoramaByLocation(marker.position, radius, getStreetView);
			infowindow.open(map, marker);
			  
        } 
      };
```


**4.** CSS! 

```CSS
      #pano {
        width: 200px;
        height: 200px;
      }

```
### Notes: 

- you can use Street View Imagery and embed it in your site or app just like an image

- you can use street view functionality without a map


# Static maps 

The Maps Static API lets you embed a Google Maps image on your web page without requiring JavaScript or any dynamic page loading.

[Map Static API Service](https://developers.google.com/maps/documentation/maps-static/intro)


