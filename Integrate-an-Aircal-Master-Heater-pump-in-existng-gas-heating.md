## Welcome to the Heat pump integration HowTo!
Many houses are already equipped with gas heating for hot water and heating.

This HowTo shows an example how you could integrate a heat pump into an existing gas heating without disabling the gas heater. The integrated heat pump is an [AirCal Master Heater monobloc heatpump](https://www.aircalheatpump.com/product/detail/r32-monobloc-heating-and-cooling-dc-inverter-heat-pump.html)

![HeatPumpInPlace](https://drive.google.com/file/d/1S_BtJKShPNGgQesDrt_Zhucv4Fi4WYou/preview" width="640" height="480")

The heating logic to run the heat pump in coexistence with the gas heater and without installing an additional buffer tank is based on [this heat pump adapter](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter) which itself is based on [the tuya java connector](https://github.com/tuya/tuya-connector)   