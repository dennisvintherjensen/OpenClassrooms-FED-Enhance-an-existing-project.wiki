# Network Performance
This is where we test how fast the site loads which includes loading all the resources for the site.

## Test conditions
1. Network throttling has for all tests been set to 6Mb/s which is half that of the [average connection speed in most developed countries](https://www.fastmetrics.com/internet-connection-speed-by-country.php). This is to ensure that the performance is measured against a realistic experience - which is that a large percentage of users have below average network speeds.
2. Cache has been disabled to best reflect what a user will experience when visiting the site on first visit.

## Loading
It takes 6 seconds before the site is completely loaded. This is in large due to the following

**DOM Content (content of the root document)**
Loads in 2.14 s
* Many resources being downloaded
  * 12 images
  * 8 JavaScripts
  * 3 stylesheets
  * 21 HTML files
* Many resources being downloaded from same domain
  * 12 images are being downloaded from todolistme.net
* Render and parsing blocking resources being downloaded in head/body
  * Stylesheets in head
  * JavaScripts in body (before end)

**Entire load (above including resources requested by scripts) is done in 6.8 s**
* JavaScripts for social media actions pulls in further JavaScript code.
  * Google ads
    * sdf
  * Google analytics
  * Google+
  * Facebook
  * Twitter

**Content downloaded is 1.2 MB**
* Images 

## Possible improvements
### General resources
* Change to HTTP2 which will allow for more open connections per domain (simultaneous downloads).
  * HTTP2 also allows for pushing additional resources to the client on initial connection - removing the need for the browser to send additional requests for these (will save time on lookup, TTFB, etc for connections).

### Scripts
#### Move render blocking scripts (scripts mid-body) to end of body or add the defer property to them. These are ads and like buttons for social medias.
* show_ads.js: 200 ms TTFB / 200 ms load
* widgets.js (twitter): 200 ms TTFB / 350 ms load
* all.js (facebook): 200 ms TTFB / 500 ms load

#### Bundle JavaScript files that are controlled by todolistme.net
After bundling, the file may be fetched as early as possible by preloading it using a link tag - this is code needed to actually use the todo list on the site.
* lists.js: 200 ms TTFB / 200 ms load
* lib.js: 200 ms TTFB / 40 ms load
* javascript_e.js: 200 ms TTFB / 250 ms load
<link rel="preload" as="script" href="app.js" onload="launch()" />

### Styles
#### Keep only critical style inline in head and fetch the rest using preload.
* Google font: 600 ms
* jquery-ui: 700 ms
* site style: 750 ms
Preload example: `<link rel="preload" href="style.css" as="style" onload="this.rel='stylesheet'">`
#### Preload fonts so that we do not have to wait until the CSS is parsed before fetching them
Fonts will not be fetched until the CSS has been parsed. If preloaded, we ensure they are ready when the CSS has been parsed.
Preload example: `<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>`

### Images
* Gather all icons in a sprite to avoid multiple server requests
![Developer Tools todolistme.net](https://github.com/dennisvintherjensen/Screenshots/blob/master/Developer-Tools-todolistme.net.png)
* Use newer image types as JPEG 2000 or JPEG XR which has better compression than PNG or JPEG.
