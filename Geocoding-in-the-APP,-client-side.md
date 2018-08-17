### Use geocoding client side, since we need user input.

## Indicate a location to base the search around: 

1. 
- enter a point of interest
- enter a neighbourhood
- enter an address 

2. 
- centre the map around the location
- zoom it around the location

---------------

1. Define an input in html: 

```CSS
      #zoom-to-area-text {
        position: relative;
        width: 70%;
      }
      #zoom-to-area {
        width: 24%;
      }
```

```HTML
<hr>
<div>
 <input id="zoom-to-area-text" type="text" placeholder="Enter your favorite area!">
 <input id="zoom-to-area" type="button" value="Zoom">
</div>
```

2. Create event listener in init function: 

- ```zoom-to-area``` clicked => ```zoomToArea()``` called;

```Javascript
document.getElementById('zoom-to-area').addEventListener('click', function() {
 zoomToArea();
});
```

3.  Create ```zoomToArea()``` function

Goal: 

- take user's address
- geocode it to get lat-lng
- centre the map on lat lng 
- zoom in

```Javascript
      // This function takes the input value in the find nearby area text input
      // locates it, and then zooms into that area. This is so that the user can
      // show all listings, then decide to focus on one area of the map.
      function zoomToArea() {
        // Initialize the geocoder.
        var geocoder = new google.maps.Geocoder();
        // Get the address or place that the user entered.
        var address = document.getElementById('zoom-to-area-text').value;
        // Make sure the address isn't blank.
        if (address == '') {
          window.alert('You must enter an area, or address.');
        } else {
          // Geocode the address/area entered to get the center. Then, center the map
          // on it and zoom in
          geocoder.geocode(
            { address: address,
              componentRestrictions: {locality: ' London '}
            }, function(results, status) {
              if (status == google.maps.GeocoderStatus.OK) {
                map.setCenter(results[0].geometry.location);
                map.setZoom(15);
              } else {
                window.alert('We could not find that location - try entering a more' +
                    ' specific place.');
              }
            });
        }
      }

```
