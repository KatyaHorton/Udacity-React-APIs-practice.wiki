## Geocoding: 
 
take and address - get the lat lng

## Reversed Geocoding: 

take a lat lng  - get the address from it.


# Use Geocoding to get a lat lng from an address.


- start with same name space 

**http://maps.googleapis.com/maps/api/**

- specify service 

[**geocode/**]()

- specify output format 

[**json?**]()

- input parameters, required parameters: 

[**address=....&key=...** ]()

- input parameters, optional parameters:

* component restrictions 
* limit results to a city or country
* tell that certain region is better than others 

----------------
## Sections of the output of the request:

### 1.  Status of a request

- ```status: 'OK'``` - request was successful (1 or more results)
- ```status: 'invalid request``` 
- ```status: 'unknown error'``` - error on the server  

### 2. Address component section

- street 
- town etc

### 3. Formatted address

### 4. Geometry 

- lat lng of the actual location
- other important info

### 5. Place ID

- Unique identifier for ANY PLACE!



