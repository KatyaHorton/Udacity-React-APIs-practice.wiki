## STYLISH Google Maps

- [Style your maps](https://snazzymaps.com/)
- [Creating a styled map type](https://developers.google.com/maps/documentation/javascript/styling#creating_a_styledmaptype)
- [ Styling your Map](https://developers.google.com/maps/documentation/javascript/styling)


## Applying styles to the map: 

### 2 concepts to apply styles: 

**1)** Map ```features``` are geographic elements which can be targeted on the map 

- land features
- roads
- bodies of water
- points of interest and all the labels associated with them 

**2)** ```Elements``` - are what about that **feature** you want to change (geometry, label, label outline )

**3)** ```Stylers``` - color and visibility properties for, that can be applied to that ```features```

Map **features + elements + styles** => style arrat


1. Create a ```styles``` array in the initialise function: 

```Javascript
var styles = [
 {
  featureType: 'water',
  stylers: [
   { color: 'red' }
  ]
 },{
 featureType: 'road.highway', 
 elementTyoe: 'geometry.stroke',
 stylers: [
  { color: 'red'},
  { lightness: - 40 }				  ]
 },{
 featureType: 'administrative', 
 elementTyoe: 'lables.text.fill', 
 stylers: [
  { color: 'orange' }
 ]
} 
]
```

2. Set the styles property in the ```map``` object equal to ```styles```: 

```Javascript
map = new google.maps.Map(document.getElementById('map'), {
 ...
 styles: styles,
 mapTypeControl: false
}
```

**```mapTypeControl```** 

- ```mapTypeControl``` parameter allows user to change the map type to roads, satellite etc.
- to disable ```mapTypeControl``` - set it to false

3. Style markers: 

1) Create a function to take in a colour and crreate a marker icon object: 

This function takes in a COLOR, and then creates a new marker icon of that color. 
The icon will be 21 px wide by 34 high, have an origin of 0, 0 and be anchored at 10, 34.

```Javascript
makeMarkerIcon = () => {
 var markerImage = new google.map.markerImage(
    'http://chart.googleapis.com/chart?chst=d_map_spin&chld=1.15|0|'+ markerColor +
    '|40|_|%E2%80%A2',
    new google.maps.Size(21, 34),
    new google.maps.Point(0, 0),
    new google.maps.Point(10, 34),
    new google.maps.Size(21,34));
    return markerImage;
 )
} 
```

2) Create 2 new markers icons: 

```Javascript
var defaultIcon =  makeMarkerIcon('0091ff')
var highlitedIcon = makeMarkerIcon('ffff24') 
```
3) In a loop where we create markers set an ```icon``` of an each market to ```defaultIcon```:

```Javascript
var marker = new google.maps.Marker({
 ...
 icon: defaultIcon
})
```

4) Add two event listeners for marker for ```mouseover``` and ```mouseout``` events: 

```Javascript
marker.addListener('mouseover', function() {
 this.setIcon('highlitedIcon')
})

marker.addListener('mouseout', function() {
 this.setIcon('defaultIcon')
})
```

## Custom map types

[Custom map types](https://developers.google.com/maps/documentation/javascript/styling#creating_a_styledmaptype)