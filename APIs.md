## External APIs

### Zomato APi

- The primary API used to support Dinr is the Zomato API which gives access to restaurant information.
- API calls are made to /location_details which gets a number of restaurants for a given location.
- This request provides information about a restaurant including it's name, location, price level, reviews, and photos.

### Bing Maps API

- The Bing Maps API is another API which is utilised in this project in order to calculate distance.
- The Distance Matrix request is used to calculate the driving distance between the host user's current location and the restaurants specified. 