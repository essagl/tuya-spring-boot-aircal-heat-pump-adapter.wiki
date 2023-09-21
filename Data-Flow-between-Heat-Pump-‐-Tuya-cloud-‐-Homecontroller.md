![HeatPumpCommunication](https://github.com/essagl/tuya-spring-boot-aircal-heat-pump-adapter/blob/master/documentation/images/HeatPumpCommunication-en.jpg)

### Communication between heat pump controller and cloud services

* The heat pump controller sends state updates using a tuya proprietary protocol to the tuya cloud services (blue).
> * The cloud services in return send state updates to the home controller using a messaging protocol (red).


### Communication between home controller and cloud services

* A client device (smartphone / PC) sends commands to the home controller (raspberry pi) (violet). 
>* The Home controller sends commands to the cloud services using the tuya API using https and json (violet).
> > * A) The cloud services in return send response to the home controller using https and json (red).
> > * B) The cloud services in return send commands to the heat pump controller (yellow) using the proprietary tuya protocol.
> > > * The Home controller processes the response and sends the result to the client device (red).