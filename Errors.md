
These messages are written in the `status` key of your location.plist to which is stored inside of your [[CacheDir|Preferences#supported-keys]].  

| Error message  |  Meaning |
|---|---|
| Your OS is not supported at this time  | Your OS is either too old or possibly too new for this script. |
| No wireless interface found | Without a wireless interface we cannot find geodata. |
| Unsuccessful: Unable to locate  | CoreLocation was unable to locate your Mac. <br> _Apple Error Code: 3_ |
| Unsuccessful: Denied  | CoreLocation was denied access to location service. <br> _Apple Error Code: 2_  |
| Unsuccessful: Restricted  | CoreLocation obtained restricted access to location services. <br> _Apple Error Code: 1_  |
| Unsuccessful: Not Determined | CoreLocation could not determine a geolocation. <br> _Apple Error Code: 0_ |
| Unsuccessful: Location Services Disabled | Location Services is disabled. This is often due to your AirPort card being turned off. However, other circumstances can provide this error. | 
| Unsuccessful: Google lookup request failed | A download error occurred while doing the Google API lookup.  |
| Wireless interface is turned off | The AirPort card was disabled so we stopped the run as the lookup would have failed. |
| Error obtaining a location. LS was unresponsive or a lookup timeout occurred. | General Error. Location services failed to find a location for one or more reasons. |