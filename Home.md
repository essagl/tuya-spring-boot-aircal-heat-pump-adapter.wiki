## Welcome to the Heat pump integration HowTo!
Many houses are already equipped with gas heating for hot water and heating.

This HowTo shows an example how you could integrate a heat pump into an existing gas heating without disabling the gas heater. 

![Hydraulicplan](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/Hydraulicplan-tree-way-valve-in-return-line.jpg)

The integrated heat pump is an [AirCal Master Heater monobloc heatpump](https://www.aircalheatpump.com/product/detail/r32-monobloc-heating-and-cooling-dc-inverter-heat-pump.html)

![Heat Pump image](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/47_WaermepumpeFront.jpg)

The heating logic to run the heat pump in coexistence with the gas heater and without installing an additional buffer tank is based on [this heat pump adapter](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter) which itself is based on [the tuya java connector](https://github.com/tuya/tuya-connector)   