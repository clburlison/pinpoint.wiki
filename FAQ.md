## Table of Contents
1. [[ How can I remove pinpoint? | FAQ#how-can-i-remove-pinpoint ]]
1. [[ How can I reset Location Services? | FAQ##how-can-i-reset-location-services ]]

#### How can I remove pinpoint?
```bash
sudo rm -rf /Library/Application\ Support/pinpoint/
sudo rm -f /Library/LaunchDaemons/com.clburlison.pinpoint.plist
sudo rm -f /Library/Preferences/com.clburlison.pinpoint.plist
```

#### How can I reset Location Services?
If location services becomes broken or unstable due to manually playing with `/var/db/locationd/clients.plist` you can reset the service with the following script. [reset_location_services.py](https://github.com/clburlison/scripts/blob/master/clburlison_scripts/reset_location_services/reset_location_services.py)  

_Note_: this is not needed for normal pinpoint operations. However for development/testing purposes this process is useful.  
