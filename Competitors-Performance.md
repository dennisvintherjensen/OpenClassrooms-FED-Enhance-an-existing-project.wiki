# Network Performance
This is where we test how fast the site loads which includes loading all the resources for the site.

## Test conditions
1. Network throttling has for all tests been set to 6Mb/s which is half that of the [average connection speed in most developed countries](https://www.fastmetrics.com/internet-connection-speed-by-country.php). This is to ensure that the performance is measured against a realistic experience - which is that a large percentage of users have below average network speeds.
2. Cache has been disabled to best reflect what a user will experience when visiting the site on first visit.

## Loading
It takes above 3 seconds before the site is completely loaded. This is in large due to the following points:
* DOM Content (content of the root document) loaded in 1.58 s
  * Many small resources being downloaded individually
  * Many resources being downloaded from same domain
  * Render blocking resources being downloaded in head/body
* Entire load (above including resources requested by scripts) is done in 3.10 s
  * Dependency on social media sourced code
* Content downloaded is 1.2 MB

## Possible improvements
### General resources
* Change to HTTP2 which will allow for more open connections per domain (simultaneous downloads).
_In case the icons are joined into a sprite, then this improvement becomes less urgent._

### Scripts
#### Move render blocking scripts (external scripts mid-body) to end of body
Use preload to load them early if needed
* show_ads.js: 200 ms TTFB / 200 ms load
* widgets.js (twitter): 200 ms TTFB / 350 ms load
* all.js (facebook): 200 ms TTFB / 500 ms load
#### 

### Styles
#### Move render blocking styles (styles included in head) to end of body and keep only critical style in head
* Google font: 600 ms
* jquery-ui: 700 ms
* site style: 750 ms

### Images
* Gather all icons in a sprite to avoid multiple server requests
![Developer Tools todolistme.net](https://github.com/dennisvintherjensen/Screenshots/blob/master/Developer-Tools-todolistme.net.png)
* Use newer image types as JPEG 2000 or JPEG XR which has better compression than PNG or JPEG.
