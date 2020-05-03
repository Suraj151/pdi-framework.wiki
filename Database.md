# Database

Database adds fine way to store all device configuration and important data for any application. all device [configurations](https://github.com/Suraj151/esp8266-framework/wiki/Configs) are stored in database with their individual structure format as a database table. 
Currently we are using device soft EEPROM as storage place for database. It has max size of 4096(SPI flash sector size).

#### EEPROM api's for data
we have three template api to fetch(load), save and clear any structure type data from/to eeprom. they have same argument i.e. first is structure object and second is its address in eeprom
```c
/**
 * template to load table from database by their address in table object
 *
 * @param   type of database table struct  _object
 * @param   uint16_t  	configStart
 */
template <typename T> void loadConfig ( T * _object, uint16_t configStart );
/**
 * template to save table in database by their address from table object
 *
 * @param   type of database table struct  _object
 * @param   uint16_t  	configStart
 */
template <typename T> void saveConfig ( T * _object, uint16_t configStart );
/**
 * template to clear tables in database by their address
 *
 * @param   const type of database table struct  _object
 * @param   uint16_t  	_address
 */
template <typename T> void clearConfigs( const T * _object, uint16_t _address );
```

#### Database table api's
These are table apis which are used by individual tables to register, get, set and clear their data & structure from/to database. These api's uses above eeprom apis to perform table operations.
Register table take address and table default data copy as argument. this api is called internally while initialising database tables
All other api's takes table address only except set_table api which takes additional table data argument to set at given address
```c
/**
 * register table with address and default copy
 *
 * @param   uint16_t  _table_address
 * @param   const T *  _default_table_copy
 */
void register_table( uint16_t _table_address, const T * _default_table_copy);
/**
 * set table in database by their address
 *
 * @param   type of database table struct  _object
 * @param   uint16_t  _address
 * @return  bool
 */
bool set_table( T * _object, uint16_t _address );
/**
 * return table in database by their address
 *
 * @param   uint16_t  _address
 * @return  type of database table
 */
T get_table( uint16_t _address );
/**
 * clear table in database by their address
 *
 * @param   uint16_t  _address
 * @return  bool
 */
bool clear_table( uint16_t _address );
```

#### Default Database Tables
By default framework uses some database tables to store the required default confrontational data by individual service. the available default tables are
* **Global Table** : Stores [Global Configs](https://github.com/Suraj151/esp8266-framework/wiki/Global-Configs)
* **Email Table** : Stores [Email Configs](https://github.com/Suraj151/esp8266-framework/wiki/Email-Configs)
* **Gpio Table** : Stores [GPIO Configs](https://github.com/Suraj151/esp8266-framework/wiki/GPIO-Configs)
* **Login Table** : Stores [Server Configs](https://github.com/Suraj151/esp8266-framework/wiki/Server-Configs)
* **OTA Table** : Stores [OTA Configs](https://github.com/Suraj151/esp8266-framework/wiki/OTA-Configs)
* **Mqtt Tables** : Stores [MQTT Configs](https://github.com/Suraj151/esp8266-framework/wiki/MQTT-Configs)
* **WiFi Table** : Stores [WiFi Configs](https://github.com/Suraj151/esp8266-framework/wiki/WiFi-Configs)