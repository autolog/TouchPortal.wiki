These tutorials are not meant to take the place of the documentation
available from [Touch Portal](https://www.touch-portal.com) and are 
just to help you get started.

First, you need to decide what you want your button to do. For this example,
we are going to toggle an Indigo Lamp Device.

## Creating a Touch Portal Toggle Button

1. Place the Button:
   Within the Touch Portal Desktop (TPD) software, click the window where
   you would like the new button to appear.
   
1. Format the Button:
   Define the look and feel of the button in the right-hand pane.

   ***Important!*** Touch Portal buttons *must* have a defined title in
   order to be processed by TPD. If the button title is blank, TPD will
   ignore it.
   
   For now, let's just give the button a title.  We can come back at any
   time to adjust things like color and font styles. These things are 
   obviously set in the right-hand pane.

1. Define the Action:
   The center pane is where the functions for your button are defined. There 
   are three types of functions you can assign to your button and one 
   button can support all three (although only one type of function is
   required unless you don't want the button to do anything--like act as
   a label.

   ![Touch Portal Editor Tabs](images/img_touch_portal_functions.png)
   

##### On Press Functions
  On Press functions define what will happen when your button is pressed.
  
  For this example, when the button is pressed, we want the associated
  Indigo device to toggle On/Off (the Action). You'll find a bunch of
  Touch Portal Actions in the left pane. Scroll down in the left pane
  and find the Indigo plugin (if you don't see the Indigo plugin in 
  the left pane, head to the 
  [installation](https://github.com/autolog/TouchPortal/wiki/installation) 
  instructions and then come back here.)  Within the Indigo tree, find
  the Action labelled "Device Toggle". Then, after making sure that the
  On Press tab is active, double-click the device toggle action and it will
  be added to the On Press tab. The action will look something like
  this:
  
  ![Touch Portal Editor Tabs](images/img_device_toggle.png)
  
  Select the device you would like to toggle. If the device is not
  listed here, you'll need to add it to the list of published devices
  in the Indigo Touch Portal Handler device. See [actions](https://github.com/autolog/TouchPortal/wiki/actions) 
  for more details about Touch Portal actions.
  
1. Sync Your changes:
   In Touch Portal Mobile, click the refresh icon to download the 
   latest pages.
   
That's it!  If everything has gone as planned, you should now be able
to see your new button in Touch Portal Mobile. When you press the button,
it should turn the lamp on. Press it again and the lamp should go off.

You can also add On Event functions and On Hold functions.
