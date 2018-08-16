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

1) will take nearby street view location: 

```Javascript
function getStreetView(data, status){
 if (status == google.maps.StreetViewStatus.OK){
  var nearStreetViewLocation = data.location.latLng;
  var heading = google.maps.geometry.spherical.computeheading(nearStreetViewLocation, marker.position);
  infowindow.setContent('<div>' + marker.title + '</div><div id='pano'></div>');
  var panoramaOptions = {
   position: nearStreetViewLocation,
   pov: {
    heading: heading;
    pitch: 30
   }
  };
  var panorama = new google.maps.StreetViewPanorama(
    document.getElementById('pano), panoramaOptions);
 } else {
     infowindow.setContent('<div>' + marker.title + '</div>No street view found </div>');
 }
}
```

**4.**

```Javascript
```

**5.** 

```Javascript
```

**6.**

```Javascript
```

**7.**

```Javascript
```

**8.**

```Javascript
```

 