## Distance Matrix Service
## Distance Matrix API computes:  
- travel distance
- journey duration

###  Required parameters: 

- key
- origins (at least one)
- destinations (at least one)

### Request:

```https://maps.googleapis.com/maps/api/distancematrix/json?origins=New+York,+NY&destinations=London&key=AIzaSyC-qQFJpin2n9dhMsENQ0n6P34eZkix0h8```

### Output:
```
{
   "destination_addresses" : [ "London, UK" ],
   "origin_addresses" : [ "New York, NY, USA" ],
   "rows" : [
      {
         "elements" : [
            {
               "status" : "ZERO_RESULTS"
            }
         ]
      }
   ],
   "status" : "OK"
}
```

Defaults to driving.

## Distance Matrix API, comute, client side 

**1.** Add HTML and CSS:

- max duration 
- travel mode
- input for the address they are interested in
- placeholder
- go button

```HTML
				<hr>
				<div>
				  <span class="text"> Within </span>
				  <select id="max-duration">
					<option value="10">10 min</option>
					<option value="15">15 min</option>
					<option value="30">30 min</option>
					<option value="60">1 hour</option>
				  </select>
				  <select id="mode">
					<option value="DRIVING">drive</option>
					<option value="WALKING">walk</option>
					<option value="BICYCLING">bike</option>
					<option value="TRANSIT">transit ride</option>
				  </select>
				  <span class="text">of</span>
				  <input id="search-within-time-text" type="text" placeholder="Ex: Google Office NYC or 75 9th Ave, New York, NY">
				  <input id="search-within-time" type="button" value="Go">
				</div>				
					</div>
					<div id='map'></div>
				</div>

```

```CSS
      #search-within-time-text {
        width: 84%;
      }
```

**2.** Add event listener for the ```go``` button to call ```searchWithinTime()``` function:

```Javascript
        document.getElementById('search-within-time').addEventListener('click', function() {
          searchWithinTime();
        });
```

**3.** Create ```searchWithinTime()``` which will calculate: 
- distances 
- duration of travel 

between each of our markers and the location user have entered 


# continue at minute 1:10

```Javascript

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