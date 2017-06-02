# System Overview

## Devices
Any external entity of the system providing interaction with the real world.  Comprised of sensed `states` and/or controllable `actions`.

### Examples
A light bulb has a sensed `state` of on or off as well as a controllable `action` to toggle `states`.

A thermometer has a sensed `state` of the current temperature but no controllable `actions`.

# Protocols

For the most part `devices` within the system are self contained and can manage themselves.  The `Hub` communicates with these `devices`.  There are three main points of communication:
- Discovering
- Polling
- Controlling

## Discovering

The `hub` shall listen to any incoming requests for joining the network.
The `device` shall broadcast it's request to join the network, providing the following:
- unique identifier
- device name
- current state of sensor(s) (This should include an identifier for type, discrete/int/float?)
- current available action(s) (This should include an identifier for type, discrete/int/float?)

Upon receipt of the `device` request the `hub` shall either accept or reject the message.
If the `hub` accepts the `device` it shall add it to the list of connected devices.