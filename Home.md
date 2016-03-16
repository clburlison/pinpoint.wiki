
## Introduction 
pinpoint is a project for finding your Mac. Once a location has been found this data is written to disk in a plist format for easy parsing. Although this project is still in the infant stage of its life most features have already made their way into this project:

* Geocoding lookup to locate your Mac
* Reverse Geocoding (address lookup) via Google's Geocoding API 
* The ability to enable your AirPort adapter if it is turned off
* Random delay built into the LaunchDaemon so machines don't all checkin a specific times
* Logging for troubleshooting purposes

This script requires a wireless adapter to obtain location data. On older Macs that did not ship with a wireless adapter this script will exit without enabling Location Services or authorizing Python for lookups. Your Mac does not need to be connected to an active SSID for location data to be found just enabled.

## Technologies Used

### CoreLocation
> The Core Location framework lets you determine the current location or heading associated with a device. The framework uses the available hardware to determine the user’s position and heading. You use the classes and protocols in this framework to configure and schedule the delivery of location and heading events. You can also use it to define geographic regions and monitor when the user crosses the boundaries of those regions. In iOS, you can also define a region around a Bluetooth beacon.
> 
> -- [CoreLocation Dev Docs](https://developer.apple.com/library/mac/documentation/CoreLocation/Reference/CoreLocation_Framework/)


> Your approximate location is determined using information from local Wi-Fi networks, and is collected by Location Services in a manner that doesn’t personally identify you.
>
> -- https://support.apple.com/en-us/HT204690


### Google Geocoding API
We are using Google's Geocoding API for reverse address lookup. This API comes with the following limits: 

* 2,500 free requests per day
* 10 requests per second

Additional information can be found: https://developers.google.com/maps/documentation/geocoding/usage-limits