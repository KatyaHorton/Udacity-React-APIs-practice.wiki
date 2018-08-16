# Drawing Library, POLYGON

**1.** Load the drawing library in the libraries parameter ```libraries=places,geometry,drawing```: 

```Javascript
<script async defer
 src="https://maps.googleapis.com/maps/api/js?libraries=places,geometry,drawing&keyAIzaSyC-qQFJpin2n9dhMsENQ0n6P34eZkix0h8=&v=3&callback=initMap">
</script>
```

**2.** Tell the map that we are actually going to draw on it.

In the initialised function create new object based on ```google.maps.drawing.DrawingManager({...})```:

- specifies multiple drawing modes 
- position of the controls on the map

First, we are just init the map on the drawing manager (so essentially we are initialising, but we aren't going to have it appear right away).

Tell it our default ```drawingMode``` and our only ```drawingMode``` - ```POLYGON```

Other drawingModes: 

- rectangle
- circle
- polyline
- marker

```Javascript
var drawingManager = new google.maps.drawing.DrawingManager({
//telling it our default ```drawingMode```
 drawingMode: google.maps.drawing.OverlayType.POLYGON,
 drawingControl: true,
 drawingControlOptions: {
   position: google.maps.ControlPosition.TOP_LEFT,
//and our only ```drawingMode``` - ```POLYGON```
   drawingModels: [
    google.maps.drawing.OverlayType.POLYGON
   ]
 }
}) 

```

**3.** Create a button to toggle ON/OFF the drawing tools + CSS:

```HTML
<span class="text"> Draw a shape to search within it for homes!</span>
<input id="toggle-drawing"  type="button" value="Drawing Tools">
```

```CSS
 #toggle-drawing {
        width: 27%;
        position: relative;
        margin-left: 10px;
      }
```

**4.**  Create ```toggleDrawing``` function, which will check the ```map``` property on the ```drawingManager```:

```Javascript
      function toggleDrawing(drawingManager) {
        if (drawingManager.map) {
          drawingManager.setMap(null);
          // In case the user drew anything, get rid of the polygon
          if (polygon !== null) {
            polygon.setMap(null);
          }
        } else {
          drawingManager.setMap(map);
        }
      }
```

Pass in ```drawingManager```, that we created in the initialised function.

```Javascript
 toggleDrawing(drawingManager);
```

Add event listener: button clicked - drawing tools appear/hidden (toggle). 

```Javascript

document.getElementById('toggle-drawing').addEventListener('click', function() {
          toggleDrawing(drawingManager);
        });
```

**5.** Add event listener, if polygon is drawn on the map, we capture those points and use them.

1) Add global polygon variable

```Javascript
var polygon = null;
```

2) Add event listener, when polygon is complete: 

- iterate through our markers array 

- show all of the markers within the shape

- hide all of the markers out of the shape

3) To limit users using just one ```polygon``` at a time, check if our ```polygon``` already has a value, if it does, we will hide it of the map.

4) When polygon is completed we switch the pointer back to normal (so users can click on the markers after they see them).

5) Capture the overlay, which was drawn, and assign it to our ```polygon``` variable.

6) We want the ```polygon``` to be editable, so we set ```polygon.setEditable(true);

(we could make it draggable as well).

7) Finally, call search with polygon function (which we will create below).

8) Make sure search ir re-done, when the polygon is edited, so we add more event listeners on the```polygon``` itself, checking for changes and re-executing the search. 


```Javascript
        drawingManager.addListener('overlaycomplete', function(event) {
// First, check if there is an existing polygon.
// If there is, get rid of it and remove the markers
          if (polygon) {
            polygon.setMap(null);
            hideListings(markers);
          }
// Switching the drawing mode to the HAND (i.e., no longer drawing).
          drawingManager.setDrawingMode(null);
// Creating a new editable polygon from the overlay.
          polygon = event.overlay;
          polygon.setEditable(true);
// Searching within the polygon.
          searchWithinPolygon();
// Make sure the search is re-done if the poly is changed.
          polygon.getPath().addListener('set_at', searchWithinPolygon);
          polygon.getPath().addListener('insert_at', searchWithinPolygon);
        });
      }
} 
```

**6.**  Create ```searchWithinPolygon();``` function: 

Uses ```polygon``` drawn by user and our markers position (and more geometry library functionality to check to see if the polygon contains the marker):

- if it **does** - set the ```map``` property of that ```marker``` to **```map```**
-  if it **does not** - set the ```map``` property of that ```marker``` to **```null```**

```Javascript

// This function hides all markers outside the polygon,
// and shows only the ones within it. This is so that the
// user can specify an exact area of search.
      function searchWithinPolygon() {
        for (var i = 0; i < markers.length; i++) {
          if (google.maps.geometry.poly.containsLocation(markers[i].position, polygon)) {
            markers[i].setMap(map);
          } else {
            markers[i].setMap(null);
          }
        }
```
 
**7.** Add to '''toggleDrawing``` function: 

When the user is done drawing and turns off the drawing tools we assume they do not want to see the polygon they've drawn, so we: 

- remove overlay
- keep the markers appeared

```Javascript
// In case the user drew anything, get rid of the polygon
          if (polygon !== null) {
            polygon.setMap(null);
          }
```
