
# Website Navigation v3 Changes

For Phases 2 and 3 of this site's construction, changes were made to accommodate using the Leaflet map API to display the fishing spot location data. More options were made available to facilitate navigation between different model instance pages.

## Pages

### Fishing Spots Page ([coddle.cloud/spots](https://coddle.cloud/spots))

Originally, the Fishing Spots page, which listed all the location data, and the Fishing Spot page were separate pages. Now, in v3, both pages have been wrapped into a single page using the Leaflet map API.

https://github.com/user-attachments/assets/80b41ffd-a162-4f05-b07b-9c7b83ebd96d

The map displays markers for each fishing spot, with detailed information delivered to the user on a marker click via a pop-up and a carousel displayed below the map. The pop-up includes the spot's location name and body of water name, city, state, and coordinates. At the same time, the carousel lists the fish species you can find at that location. If the user clicks on one of these fish, it takes them to that Fish's page.

### Fish Species Page ([coddle.cloud/fish-species](https://coddle.cloud/fish-species))

#### v2

For v2, more fish species data would need to be displayed on the site. To make this happen, the Fish Species page was paginated. Pagination controls are located below the results to view more pages of results.

https://github.com/user-attachments/assets/b6830c4c-b963-4631-870c-03cb4b964c77

### v3

An addition to the user interface is the Tag component. These components can be found on the Fish Species page, Fish instance pages, and Lure instance pages.

https://github.com/user-attachments/assets/da346610-1397-4234-b45d-c6abf9df6c62

They not only beautify the whitespace, but also add an extra functionality on the instance pages. With v3, filtering was added to the Fish Species and Lures pages. If you click on a Tag component on an instance page, it will navigate to the model pages with that tag's contents added to the search params and filter tool.

Another addition to the Fish instance pages is a carousel displaying the recommended lure types when trying to catch that fish.

https://github.com/user-attachments/assets/366f5a99-acec-4f20-b79f-d5ef6b613f75

### Lure Page ([coddle.cloud/lures](https://coddle.cloud/lures))

#### v2

Alongside the Fish Species page, pagination is also available for browsing lure options on the Lures page.

https://github.com/user-attachments/assets/76b59b2f-792a-4e15-bd47-ebc29172cda7

### Footer

The Footer now includes links to the model pages as well.
