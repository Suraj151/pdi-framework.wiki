# Common configs

Common file contains mostly enable/disable actions for features and services,
for example below directives used to enable or disable GPIO / MQTT services are found in common config file

#### Toggle GPIO / MQTT Service (enabled by default)
```c
/**
 * enable/disable gpio and mqtt feature here
 */
#define ENABLE_MQTT_SERVICE
#define ENABLE_GPIO_SERVICE
```
Just comment any service line, it will make disappear respective feature/service from front panel.

#### Toggle Email Service (enabled by default)
To enable/disable mail service in same way use below option
```c
/**
 * enable/disable email service here
 */
#define ENABLE_EMAIL_SERVICE
```
#### Toggle Exception Notifier Service (disabled by default)
We have a exception notifier service which makes use of file system and mail service. whenever exception happens notifier will keep its stack traced data in file system and will send it to user through existing mail channel if mail service is enabled. it is useful in remote application where user can not monitor device exceptions. from received exception we can decode the exception and can find out a immediate solution on it.
```c
/**
 * enable/disable exception notifier
 */
// #define ENABLE_EXCEPTION_NOTIFIER
```

#### Toggle HTTP Server (enabled by default)
Let disable server to decrease memory overheads and keep device working in background with their defined tasks
```c
/**
 * enable/disable http server feature here
 */
#define ENABLE_EWING_HTTP_SERVER
```

#### Ignore free relay connections (enabled by default)
This is to ignore special case of relay connections. suppose if we create network of more than one esp's with the same ssid and password for every device ( to connect freely to each other ) then the free relay connections starts. This is one of possible case considered when we have to keep internet repeating functionality for any area coverage using more than one esp's devices for single router then based on internet status devices keep disconnecting and connecting to nearby devices within specific provided timeout.
To avoid this in normal conditions we have to enable this option. there are still many dependencies configs which needed to this config takes effect
```c
/**
 * ignore free relay connections created by same ssid
 */
#define IGNORE_FREE_RELAY_CONNECTIONS
```

#### Toggling subnetting (disabled by default)
As we discussed above about free relay connections using same ssid for esp's in network, this config is used to enable dynamic subnetting. 

Now what it does, actually whenever esp change its connections to another router ( due to internet unavailability on existing router ) then whatever sub network ip it gets from router ( another esp can also be router in ap mode ) it takes that idea of routers network and creates its own sub network by adding +1 to its subnet octet

e.g. if device get 192.168.0.1 with subnet mask of 255.255.255.0 then it start its network with 192.168.1.1 with same subnet mask

with this we can also get to know that at which hope a corresponding device is operating at
```c
/**
 * enable/disable network subnetting ( dynamically set ap subnet,gateway etc. )
 */
// #define ENABLE_DYNAMIC_SUBNETTING
```
