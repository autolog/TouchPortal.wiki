There is currently only one type of Touch Portal device for Indigo. The 
Touch Portal Desktop (TPD) device 
is the conduit between Indigo and the Touch Portal software, so you must create 
at least one device in order to use the plugin.

![device configuration dialog](images/img_device_configuration_dialog.png)

##### Touch Portal Folder Location
  This field should contain the full path to the location where
  the Touch Portal Desktop software saves its files. On Mac, this typically
  defaults to the Documents folder of the active user.

##### Auto-Connect
  If enabled, the plugin will attempt to automatically connect to the Touch Portal
  Host.

##### Socket Timeout
  The amount of time (in seconds) that the plugin will wait for data to be received from Touch Portal
  until it times out to check whether there is a message to send to Touch Portal. 
  Having checked, if there is data to send it will send it and either case try and read data again. This is repeated
  until empty data is received which signifies the connection to Touch Portal has been lost. 

  Typically the Socket Timeout value should be 1-2 seconds otherwise if the plugin wants to send an update to Touch Portal
  and the timeout is longer, the delay will become apparent to the user.

  In the initial proof-of-concept the timeout can be longer as no updates are being sent to Touch Portal.

##### Time Between Socket Retries
  The amount of time (in seconds) that the plugin will wait before trying to re-establish a connection
  communication with the Touch Portal Host once communication has been lost.

##### Retries Silent After
  The number of times the plugin will notify you of connection attempts in the Indigo 
  log. Once the number has been exceeded, the plugin will continue to attempt to 
  re-establish communication (if configured), but will stop posting attempt messages to the Indigo 
  log.

##### Log Variable Value Messages
  Check to show variable value on receipt of 'Set Variable' message. This option is only selectable if 
  Hide Messages isn't checked.

##### Add/Update Item
  To set up a new item, select "Add New Item" otherwise select an
  existing item to update it.

##### Item Name (optional)
  Choose a unique name for the new item. Leave it empty to use the 
  Indigo name for the item.
  
  <img style="float: left;" src="images/img_important.png" alt="Important!"/><br>
  ***It is highly recommended that you use a custom Item Name in publishing
  an Indigo object. This makes it much simpler on you if you decide to change
  the name of the item later in the Indigo UI.***

##### Indigo Item to Connect
  This control allows you to select among Indigo Devices, Actions, or
  variable. When you select one of the items, additional controls will
  display in the dialog depending on your choice.

##### Indigo Action / Indigo Device / Indigo Variable (Create Variable State)
  Depending on the selection you chose for Indigo Item to Connect, these
  are the controls that will display:

  - Indigo Action: This control will display all the Indigo Actions 
    available to the plugin.
  
  - Indigo Device: This control will display all the Indigo Devices
    available to the plugin.
  
  - Indigo Variable (Create Variable State): This control will display 
    all the Indigo Variables available to the plugin. An additional 
    control will display that allows you to create a state and assign it
    to the variable in TPD. You can assign a boolean state or a text state
    to the variable.

##### Published Items
  This list displays all of the items you have published to Touch Portal.
  Items are marked with an [a], [d], or [v] to designate whether it is an
  Action, Device or Variable.  Any new items that you have added within
  the configuration dialog will also appear here. 
  
  <img style="float: left;" src="images/img_important.png"/><br>
  ***You must select 'Save'
  to publish these new items, otherwise the changes will not be saved
  permanently.*** 
