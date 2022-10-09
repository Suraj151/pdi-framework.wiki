# GPIO Service
The GPIO service is the main region of interest as it enables device to be monitored / controlled by remote services. Default monitor / control format (json) is fixed for GPIO operation through which user can enable/disable any available GPIO for operation. One can do it locally from portal as well.

GPIO naming conventions are given by their function i.e. digital pin uses D+pin number and analog A+pin number. So D0 is 0 numbered digital pin on nodemcu boards.

### GPIO Modes
GPIO work in any one of below available modes. By default all GPIO set to OFF (0) mode. ANALOG_READ (5) mode available only for analog pin.
```c
enum GPIO_MODE {
  OFF=0,
  DIGITAL_WRITE=1,  // direction => out, value for this mode are 1(HIGH) and 0(LOW)
  DIGITAL_READ=2,   // direction => in
  DIGITAL_BLINK=3,  // direction => out, value for this mode is in millisecond. you can apply blink duration with this mode
  ANALOG_WRITE=4,   // direction => out, value for this mode are written on pin as pwm value (analog write)
  ANALOG_READ=5,    // direction => in
  GPIO_MODE_MAX
};
```
You can easily set GPIO mode from portal.
* In Portal goto gpio section select **gpio modes**
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/gpio-control-menu.jpg">
</p>

* In gpio modes you can enable any gpio with available mode
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/gpio-mode-config.jpg">
</p>


### Default data Format (json)
By default all GPIO data taken in json format. Each gpio pin data consist of its running mode and value to corresponding mode. this json format is used in both way (bidirectional) i.e. in monitoring operation device will send all gpio data in below format and in controlling operation one can send gpio controls in below formats to device
```js
{
 "data":{
  "D0":{
   "mode":0,
   "val":0
  },
  "D1":{
   "mode":0,
   "val":0
  },
  "D2":{
   "mode":0,
   "val":0
  },
  "D4":{
   "mode":0,
   "val":0
  },
  "D5":{
   "mode":0,
   "val":0
  },
  "D6":{
   "mode":0,
   "val":0
  },
  "D7":{
   "mode":0,
   "val":0
  },
  "D8":{
   "mode":0,
   "val":0
  },
  "A0":{
   "mode":0,
   "val":0
  }
 }
}
```

for example if you enabled only D1 pin in DIGITAL_READ mode and if it is LOW then you will get below data. this operation is called monitor operation in which device sends its gpio data to server

```js
{
 "data":{
  "D0":{
   "mode":0,
   "val":0
  },
  "D1":{
   "mode":2,
   "val":0
  },
  "D2":{
   "mode":0,
   "val":0
  },
  "D4":{
   "mode":0,
   "val":0
  },
  "D5":{
   "mode":0,
   "val":0
  },
  "D6":{
   "mode":0,
   "val":0
  },
  "D7":{
   "mode":0,
   "val":0
  },
  "D8":{
   "mode":0,
   "val":0
  },
  "A0":{
   "mode":0,
   "val":0
  }
 }
}
```

Now if you want to write digital HIGH to D1 pin then you need to enable it in DIGITAL_WRITE mode and send below data to device. this operation is called control operation in which device gets the gpio control data from server.

```js
{
 "data":{
  "D0":{
   "mode":0,
   "val":0
  },
  "D1":{
   "mode":1,
   "val":1
  },
  "D2":{
   "mode":0,
   "val":0
  },
  "D4":{
   "mode":0,
   "val":0
  },
  "D5":{
   "mode":0,
   "val":0
  },
  "D6":{
   "mode":0,
   "val":0
  },
  "D7":{
   "mode":0,
   "val":0
  },
  "D8":{
   "mode":0,
   "val":0
  }
 }
}
```
### How to send & receive gpio data ?
For now MQTT service is available through which this GPIO operations can be monitered/controlled. By default GPIO data will get published on specified MQTT publish topic. GPIO can be controlled from subscribed topic.

Refer MQTT Service to set mqtt configs and all other settings.

### Local GPIO Control
You can control gpio locally without having remote server setup. just from above gpio menu section select **gpio control** option you will get below controls depend on gpio modes.
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/gpio-control.jpg">
</p>

### GPIO Alerts
GPIO alerts are provided to get notified on specific condition met. from local server GPIO alert conditions can be set in GPIO alert control from above gpio menu section. 
conditions are specified in between pin name and **?** mark in panel.
and Alert channel can be selected next to it. 

for now only two alert channels are available i.e. **MAIL**,**HTTPSERVER**  as shown in below snap

**Note** for digital pin gpio should be in DIGITAL_READ mode and for analog it will always be in ANALOG_READ mode

* for digital pin only two conditions are available i.e. if pin digitally reads LOW or HIGH
* for analog pin three conditions are available i.e. equal(=), greater than(>) and less than(<) to select
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/gpio-alert-control.jpg">
</p>

### GPIO Server
If you want to get gpio data on your http server. then simply put server url address in below gpio server form with the post frequency (in seconds). By default json format gpio data (discussed in above sections) will be posted on server url.
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/gpio-server-config.jpg">
</p>
