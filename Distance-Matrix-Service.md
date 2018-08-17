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