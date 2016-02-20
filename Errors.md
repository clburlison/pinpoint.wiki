_Pinpoint's error messages._

##Errors 

These messages are written in the `status` key of your location.plist to which is stored inside of your [[CacheDir|Preferences#supported-keys]].  

| Error message  |  Meaning |
|---|---|
| Your OS is not supported at this time  | Your OS is either too old or possibly too new for this script. |
| Location Services was enabled. Please wait 30 seconds before doing a lookup | This status message should only be seen on the first run of this script. We need to wait 30 seconds before doing a lookup. |
| No wireless interface found | Without a wireless interface we cannot find geodata. |
| Unsuccessful: Unable to locate  | CoreLocation was unable to locate your Mac. <br> _Apple Error Code: 3_ |
| Unsuccessful: Denied  | CoreLocation was denied access to location service. <br> _Apple Error Code: 2_  |
| Unsuccessful: Restricted  | CoreLocation obtained restricted access to location services. <br> _Apple Error Code: 1_  |
| Unsuccessful: Not Determined | CoreLocation could not determine a geolocation. <br> _Apple Error Code: 0_ |
| Unsuccessful: Location Services Disabled | Location Services is disabled. This is often due to your AirPort card being turned off. | 
| Error obtaining a location. LS was unresponsive or a lookup timeout occurred. | General Error. Location services failed to find a location for one or more reasons. |