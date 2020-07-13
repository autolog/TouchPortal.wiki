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
The amount of time (in seconds) that the plugin will wait for data to be received from Touch Portal
until it times out to check whether there is a message to send to Touch Portal. 
Having checked, if there is data to send it will send it and either case try and read data again. This is repeated
until empty data is received which signifies the connection to Touch Portal has been lost. 

Typically the Socket Timeout value should be 1-2 seconds otherwise if the plugin wants to send an update to Touch Portal
and the timeout is longer, the delay will become apparent to the user.

In the initial proof-of-concept the timeout can be longer as no updates are being sent to Touch Portal.

## Time Between Connect
The amount of time (in seconds) that the plugin will wait before trying to re-establish a connection
communication with the Touch Portal Host once communication has been lost.

## Socket Connect Retries Silent After
The number of times the plugin will notify you of connection attempts in the Indigo 
log. Once the number has been exceeded, the plugin will continue to attempt to 
re-establish communication (if configured), but will stop posting attempt messages to the Indigo 
log.

## Hide Messages
Check to hide reporting of messages received from Touch Portal Desktop.

## Variable Values
Check to show variable value on receipt of 'Set Variable' message. This option is only selectable if 
Hide Messages isn't checked.
