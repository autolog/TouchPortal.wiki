These tutorials are not meant to take the place of the documentation
available from [Touch Portal](https://www.touch-portal.com).

## Creating a Touch Portal Button

1. Within the Touch Portal Desktop (TPD software), click the window where
   you would like the new button to appear.
1. Define the look and feel of the button in the right-hand pane.

   ***Important!*** Touch Portal buttons *must* have a title defined in
   order to be processed by TPD. If the button title is blank, TPD will
   ignore it.
   
   ![Touch Portal Editor Tabs](images/img_touch_portal_functions.png)
   
##### On Press
  On Press functions define what will happen when your button is pressed.
  
  For example, when the button is pressed, toggle the On/Off state
  of an Indigo device (the Action). See [actions](https://github.com/autolog/TouchPortal/wiki/actions) 
  for more details.
  
##### On Event
  On Event functions define what will happen when something external
  happens, like the value of a variable changing.
  
  For example, when the On/Off state of an Indigo device becomes ON 
  (the Event), change the color of a button from black to white. See
  [events](https://github.com/autolog/TouchPortal/wiki/events) for 
  more details.
  
##### On Hold
  On Hold functions define what will happen when your button is pressed
  and held.

  Touch Portal does not currently support On Hold functions for 
  third-party plugins, however, you can still use native On Hold
  functions with your buttons.
