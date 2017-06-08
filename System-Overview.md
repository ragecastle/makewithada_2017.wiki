# Project
The project consists of a central `Hub` and externally connected `Devices`.  The `Hub` is a STM32F469 Discovery board that will handle the display and control of `Devices`.  The `Devices` are __TBD__ boards that will handle the monitoring/controlling of the actual "things", as well as the communication to the `Hub`.
 
## States
The current detected state of a device within the system.

#### Examples
A light bulb has a `state` of on or off.  
An advances light bulb has a `state` of on or off as well as red, yellow, or blue.  
A thermometer has a `state` of temperature reading (-50 .. 150).  

## Actions
The desired state of a device within the system.

#### Examples
A light bulb has a `action` of toggle.  
An advanced light bulb has an `action` of toggle as well as color selection (red, yellow, blue).  
A thermometer has no `actions` but a heater has an `action` of on or off.

## Devices
Any external entity of the system providing interaction with the real world.  Comprised of sensed `states` and/or controllable `actions`.

#### Examples
A light bulb has a sensed `state` of on or off as well as a controllable `action` to toggle.  
A thermometer has a sensed `state` of the current temperature but no controllable `actions`.

## Hub
The central view and control of the system providing a view of `states` and control of `actions`.  Provides an interface to interact with the `devices` and allows a configuration of `actions` based on `states`.

#### Examples
A light bulb displays `state` on, provides `action` toggle.  
If thermometer `state` >= 50 then heater `action` = on.  

## Protocols
For the most part `devices` within the system are self contained and can manage themselves.  The `hub` communicates with these `devices` and provides the connection between `states` and `actions`.  There are four main points of communication:
- Discovering 
- Polling
- Updating
- Controlling

### Discovering
This is the handshaking between available `devices` and the `hub`.  It is where the device makes the request to join the `hub's` network.

The `hub` shall listen to any incoming requests for joining the network.  
The `device` shall broadcast it's request to join the network, providing the following:
- unique identifier
- device name
- current state of sensor(s)
- current available action(s)

Upon receipt of the `device` request the `hub` shall either accept or reject the message via user input.  
If the `hub` accepts the `device` it shall add it to the stored list of connected devices and provide a response with the following:
- unique identifier
- hub network name
- Anything else?

### Polling
The `hub` shall periodically request the `states` of any `device` on the network.  
The `device` shall respond with a report of the current `state` of all sensors. (Updating)

### Updating
The `device` shall inform the `hub` of any change in `state`.  
The `hub` shall update the indication of the `device` `state`.

### Controlling
The `hub` shall issue `actions` to `devices` as necessary.  
The `hub` shall continue to issue `actions` until the desired `state` has been achieved.    

