# GPIO Configs

GPIO configs consist of many gpio operation related parameters as

* **gpio modes** : the mode in which corresponding gpio is operating like **OFF**, **DIGITAL_WRITE**, **DIGITAL_READ**, **ANALOG_WRITE**, **ANALOG_READ**
* **gpio readings** : will keep the gpio actual reading values
* **gpio alert comparators** : comparators like **EQUAL**, **GREATER_THAN**, **LESS_THAN** are assigned to gpios if the gpio is enabled.
* **gpio alert channel** : alert channels are those which are to signal the user about gpio has matched alert condition set by them. alert condition uses alert comparators and alert values set by users for particular gpio to check whether gpio reading are satisfying alert condition. currently only **Email** as alert channel is supported.
* **gpio alert values** : values those set by user along with comparator for gpio. once gpio reading satisfy this value and assigned comparator condition it alerts the user via alert channel

* **gpio host** : user can add any server host to which he wish device should send all gpio status table
* **post frequency** : this is to define data sending rate to given gpio host server

these all parameters for each gpio are saved in database as gpio config table.

also note that these configs will get excluded if user undefine gpio service from common config file