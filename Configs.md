## Configs

Config folder separately maintained to centralise all framework control/config parameter.
Below diagram will give an idea about how **configs hierarchy** is managed

<p align="center">
  <img src="https://github.com/Suraj151/esp8266-framework/blob/master/doc/configs-hierarchy.png">
</p>

common configs required by all other config files are kept in common config file and finally all configs merged together in single config file which later provided to all over framework to access globally