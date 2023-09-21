![HeatPumpCommunication](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/HeatPumpCommunication-en.jpg)

* 1. * The heat pump controller sends state updates using a tuya proprietary protocol to the tuya cloud services (blue).
* 1. > * The cloud services in return send state updates to the home controller using a messaging protocol (red).

* 1. * A client device (smartphone / PC) can send commands to the home controller (raspberry pi) (violet). 
* 1. >* The Home controller sends commands to the cloud services using the tuya API using https and json (violet).
* 1. > > * A) The cloud services in return send response to the home controller using https and json (red).
* 1. > > * B) The cloud services in return send commands to the heat pump controller (yellow) using the proprietary tuya protocol.
* 1. > > > * The Home controller processes the response and sends the result to the client device (red).