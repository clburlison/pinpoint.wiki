## Introduction

pinpoint, as of [v0.0.5](https://github.com/clburlison/pinpoint/releases/tag/v0.0.5), supports running `preflight`  and `postflight` scripts. The `preflight` script will run prior to pinpoint doing the majority of it's lookup processing, however scenario do exist where your `preflight` script will _never_ run. While the `postflight` script will run after a lookup has been complete. These are completely optional.

### Details
Both `preflight` and `postflight` must live in the root of your `CacheDir` directory, default=`/Library/Application Support/pinpoint`.

A `preflight` script must be named "preflight" and have no extension. It must be marked as executable and be owned by `root`.

A `postflight` script must be named "postflight" and have no extension. It must be marked as executable and owned by `root`.

##### More facts:
* If either script has a return code other than 0 this will be logged to pinpoints standard logging.
* If either script takes longer than 10 seconds to complete pinpoint will kill the thread and continue. 
* If either script fails for any reason pinpoint will continue to run.

### Usage
The most common usage for pinpoint's `preflight` and `postflight` scripts is to upload client data to a reporting system. 