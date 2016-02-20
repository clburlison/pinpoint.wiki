_Details on pinpoint's preferences._

### Introduction
Pinpoint stores its configuration info in the "com.clburlison.pinpoint" preferences domain. By default, this info is stored in /Library/Preferences/com.clburlison.pinpoint.plist, but you can also use MCX, configuration profiles, or /private/var/root/Library/Preferences/com.clburlison.pinpoint.plist, or a combination of these locations with the normal defaults precedence:

- MCX/Configuration profiles
- /private/var/root/Library/Preferences/com.clburlison.pinpoint.plist
- /Library/Preferences/com.clburlison.pinpoint.plist

### Details

Here's a sample /Library/Preferences/com.clburlison.pinpoint.plist:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>AddressLookup</key>
	<true/>
	<key>CacheDir</key>
	<string>/Library/Application Support/pinpoint</string>
	<key>CheckWaitTime</key>
	<integer>1800</integer>
	<key>EnableWireless</key>
	<false/>
</dict>
</plist>

```

#### Supported com.clburlison.pinpoint Keys

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| AddressLookup | boolean | True | With this enabled pinpoint will do a reverse geolocation lookup to get an estimated address from for your mac. For additional privacy this can be disabled. | 
| CacheDir | string | /Library/Application Support/pinpoint | The directory that pinpoint uses to store output data |
| CheckWaitTime | integer | 1800 | The time in seconds, before another lookup will take place. The LaunchDaemon will run every 10 minutes, as such with the default of 1800 it will before 30 minutes before another lookup takes place. | 
| EnableWireless | boolean | False | With this enabled pinpoint will enable airport adapters if they are turned off prior to a lookup. pinpoint will leave the adapter turned on at the end of the run. |
