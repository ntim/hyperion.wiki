Hyperion supports Philips Hue by using the official [RESTful API](http://www.developers.meethue.com/).

# Configuration

To enable the support, set "type" to "philipshue" and as output the IP adress of your [bridge](https://www.meethue.com/api/nupnp) in the device section of your hyperion config:

```json
"device" :
         {
                 "name"       : "MyPi",
                 "type"       : "philipshue",
                 "output"     : "192.168.178.33",
                 "colorOrder" : "rgb",
                 "switchOffOnBlack" : false
         }
```

