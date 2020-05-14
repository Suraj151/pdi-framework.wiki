# MQTT Service
This lightweight messaging protocol service can be used to monitor or control device itself or sensors/actuators that are connected to the device.

This service runs in background and use [MQTT Config table](https://github.com/Suraj151/esp8266-framework/wiki/MQTT-Configs) for their operations. MQTT configurations can be modified manually from application or from web portal.

Below is web portal interface through which one can set MQTT settings. 
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/mqtt-submenu.jpg">
</p>

#### MQTT General Settings
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/mqtt-general-config.jpg">
</p>

#### MQTT LWT Settings
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/mqtt-lwt-config.jpg">
</p>

#### MQTT Publish and Subscribe Settings
<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/mqtt-pubsub-config.jpg">
</p>


Web portal is easy way to configure MQTT service. By default two publish and subscribe topics with their individual QoS settings are allowed, you can increase them from [MQTT Config file](https://github.com/Suraj151/esp8266-framework/wiki/MQTT-Configs). 

Publish frequency field is given in publish / subscribe settings to set the publish rate in seconds. By default it kept to 0 which means it will not publish data

Once all configurations done, MQTT service immediately starts to publish GPIO json format data (if [GPIO Service](https://github.com/Suraj151/esp8266-framework/wiki/GPIO-Service) and default mqtt payload is enabled. By default they are enabled ) on publish topics. Service also subscribe the topics mentioned in subscription list and starts to listen on it. By default if [GPIO Services](https://github.com/Suraj151/esp8266-framework/wiki/GPIO-Service) and default mqtt payload is enabled then GPIO json format data is accepted on subscribed topics to control device GPIOs. 

You can find more detail on GPIO json format to monitor and control device GPIOs in [GPIO Services](https://github.com/Suraj151/esp8266-framework/wiki/GPIO-Service)

#### Custom Publish Data Callback
If you want to modify default gpio publish data with your custom data format then you can provide the publish callback to service where you will get payload and its max length parameters. in that callback function you can set you custom data to that payload which will get published. this callbacks called whenever service triggers the publish cycle. you can follow MQTT example in examples section of this framework. Use below service api to set pblish data callback.
```c
/**
 * set publish data callback. used to set data before send
 *
 * @param   MqttPublishDataCallback _cb
 */
void setMqttPublishDataCallback( MqttPublishDataCallback _cb );
```
```c
Usage :

void publish_callback( char* _payload, uint16_t _length ){
  memset( _payload, 0, _length );
  String _data_to_publish = "Your custom data";
  _data_to_publish.toCharArray( _payload, _length );
}

__mqtt_service.setMqttPublishDataCallback( publish_callback );

```

#### Custom Subscribe Data Callback
You can set subscribe callback also, callback will get triggered with topic and data received once service receive any payload on subscribed topics. Use below service api to set subscribe data callback.
```c
/**
 * set subscribe data callback. used to get data received on subscribed topic
 *
 * @param   MqttSubscribeDataCallback _cb
 */
void setMqttSubscribeDataCallback( MqttSubscribeDataCallback _cb );
```
```c
Usage :

void subscribe_callback( uint32_t *args, const char* topic, uint32_t topic_len, const char *data, uint32_t data_len ){

  char *topicBuf = new char[topic_len+1], *dataBuf = new char[data_len+1];

  memcpy(topicBuf, topic, topic_len);
  topicBuf[topic_len] = 0;

  memcpy(dataBuf, data, data_len);
  dataBuf[data_len] = 0;

  #ifdef EW_SERIAL_LOG
  Logln(F("\n\nMQTT: Subscribe data callback"));
  Serial.printf("MQTT: Receive topic: %s, data: %s \n\n", topicBuf, dataBuf);
  #endif

  delete[] topicBuf; delete[] dataBuf;
}

__mqtt_service.setMqttSubscribeDataCallback( subscribe_callback );

```


Anytime you can update MQTT settings from portal and they will get applied immediately.