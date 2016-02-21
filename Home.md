
## Introduction 
pinpoint is a project for enabling finding your Mac. Once a location has been found this data is written to disk in a plist format for easy parsing. Although this project is still in the infant stage of its life most features have already made their way into this project:

* Geocoding lookup to locate your Mac
* Reverse Geocoding (address lookup) via Google's Geocoding API 
* The ability to enable your AirPort adapter if it is turned off
* Random delay built into the LaunchDaemon so machines don't all checkin a specific times
* Logging for troubleshooting purposes

### CoreLocation
CoreLocation requires a wireless adapter to obtain lookup information. On older Macs that did not ship with a wireless adapter this script will exit without enabling Location Services or authorizing Python for lookups. If your Mac has the wireless card disabled there is a chance that this script will still obtain a location based off of CoreLocation's cached data. Your Mac does not need to be connected to an active SSID for location data to be found just enabled.

Of interest:
> Your approximate location is determined using information from local Wi-Fi networks, and is collected by Location Services in a manner that doesn’t personally identify you.
>
> -- https://support.apple.com/en-us/HT204690


### Google Geocoding API
We are using Google's Geocoding API for reverse address lookup. This API comes with the following limits: 

* 2,500 free requests per day
* 10 requests per second

Additional information can be found: https://developers.google.com/maps/documentation/geocoding/usage-limits