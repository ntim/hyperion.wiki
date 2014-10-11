Hyperion supports Philips Hue by using the official [RESTful API](http://www.developers.meethue.com/).

# Lights

The lights and their position should be configured with the [HyperCon](https://github.com/tvdzwan/hyperion/wiki/Configuration) tool.

# Device configuration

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

## Switch lights off on black color

Not all [colors](http://www.developers.meethue.com/documentation/core-concepts) can be displayed by the Philips Hue devices and black will be displayed bluish, dark. Therefore, you can let Hyperion switch off your lights when the light should be black:

```json
"switchOffOnBlack" : true
```

# Rate limitation

The performance of the Philips Hue system is limited. The bridge can handle up to 10-30 requests / second. 
Due to this limitation, the framegrabber frequency should be set to _10 / number-of-lights Hz_. This is an example for two lights

```json
 "framegrabber" :
        {
                "width" : 64,
                "height" : 64,
                "frequency_Hz" : 5.0
        },
```

## Smoothing

Should be turned off since it results in too frequent requests to the bridge.

```json
"smoothing" :
                {
                        "type"            : "none",
                        ...
                }
```