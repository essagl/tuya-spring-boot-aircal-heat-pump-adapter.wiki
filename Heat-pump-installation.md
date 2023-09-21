## Integrate the heat pump with existing gas boiler!
Many houses are already equipped with a gas boiler for hot water and heating.

This Howto shows an example how to combine a heat pump with an existing gas boiler without disabling the gas boiler. The controller for domestic hot water (9) is part of the mono-block heat pump. The additional three way valve switches between room heating and domestic hot water and is controlled by the heat pump controller. Three check valves are needed to guarantee the correct water flow.

![Hydraulicplan](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/Hydraulicplan-tree-way-valve-in-return-line.jpg)

In this example the integrated heat pump is an [AirCal Master Heater mono-block heatpump](https://www.aircalheatpump.com/product/detail/r32-monobloc-heating-and-cooling-dc-inverter-heat-pump.html)

![Heat Pump image](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/47_WaermepumpeFront.jpg)

In our case we had to integrate the three way valve (8) and two check valves (7) into the existing piping.

![back line gas boiler](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/BacklineGasBoilerMarked.jpg)

The prepared valve block is ready to be mounted:

![prepared valves](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/PreparedValves.jpg)

After integration into the existing pipes:

![mounted valves](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/MountedValves.jpg)

The return water can now flow back to the gas heater and back to the heat pump. Depending of the three way valve state the water flow 
comes from the heating pipe or the domestic hot water pipe.

![water flow](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/MountedValvesFlow.jpg)

The gas boiler is running again and the feed-line and back-line connections for the heat pump are in place:

![feedline_backline](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/feedline_backline.jpg)

The third check valve is mounted in the back line to the heat pump:

![heatpump_backline](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/checkValveHeatPumpBackline.jpg)

At this point the hydraulic plan has been implemented. As there is no additional buffer tank installed, the heating logic build into the heat pump does not satisfy the requirements. 

The heating logic to run the heat pump in coexistence with the gas heater and without installing an additional buffer tank is based on [this heat pump adapter](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter) which itself is based on [the tuya java connector](https://github.com/tuya/tuya-connector) 
 