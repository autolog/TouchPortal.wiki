There is currently only one type of Touch Portal device for Indigo. The device 
is the conduit between Indigo and the Touch Portal software, so you must create 
at least one device in order to use the plugin.

![device configuration dialog](images/img_device_configuration_dialog.png)

## Host IP
This is the IP of the host machine running the Touch Portal software.  
If Touch Portal and Indigo are installed on the same machine, this value 
should be 127.0.0.1

## Auto-Connect
If enabled, the plugin will attempt to automatically connect to the Touch Portal
Host.

## Socket Timeout
The amount of time (in seconds) that the plugin will hold the communication socket 
open before considering communication to be lost.

## Time Between Connect
The amount of time (in seconds) that the plugin will wait before trying to re-establish 
communitation with the Touch Portal Host once the socket has timed out.

## Socket Connect Retries Silent After
The number of times the plugin will notify you of connection attempts in the Indigo 
log. Once the number has been exceeded, the plugin will continue to attempt to 
re-establish communication (if configured), but will stop posting attempt messages to the Indigo 
log.
