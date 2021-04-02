In order to setup the plugin, do the following steps:

- Go to ProjectSettings --> User Interface (inside "Engine" category) --> and set Render Focus Rule to "Never"

- Copy the following ActionMappings into your project's DefaultInput.ini file, located in your project's Config folder. If your project doesn't have this ini file, simply add an input action to it, and that file will be generated. After you've done this, restart the editor for the changes to take place. (Backup your previous DefaultInput.ini file just in case!)
  - MenuUp, MenuDown, MenuLeft, MenuRight: Navigate the menus in each direction
  - MenuSelect: Select the option currently navigated upon
  - MenuReturn: Return to the previous Widget/Menu

  `+ActionMappings=(ActionName="MenuUp",Key=W,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuDown",Key=S,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuLeft",Key=A,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuRight",Key=D,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuSelect",Key=Enter,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuReturn",Key=Tab,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuSelect",Key=SpaceBar,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuUp",Key=Gamepad_DPad_Up,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuDown",Key=Gamepad_DPad_Down,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuLeft",Key=Gamepad_DPad_Left,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuRight",Key=Gamepad_DPad_Right,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuSelect",Key=Gamepad_FaceButton_Bottom,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuReturn",Key=Gamepad_FaceButton_Right,bShift=False,bCtrl=False,bAlt=False,bCmd=False)`

  `+ActionMappings=(ActionName="MenuNext",bShift=False,bCtrl=False,bAlt=False,bCmd=False,Key=Gamepad_RightShoulder)`

  `+ActionMappings=(ActionName="MenuNext",bShift=False,bCtrl=False,bAlt=False,bCmd=False,Key=E)`

  `+ActionMappings=(ActionName="MenuPrevious",bShift=False,bCtrl=False,bAlt=False,bCmd=False,Key=Gamepad_LeftShoulder)`

  `+ActionMappings=(ActionName="MenuPrevious",bShift=False,bCtrl=False,bAlt=False,bCmd=False,Key=Q)`

- Either:
  - 1:
    - Change GameMode to UINavGameMode (included in plugin content folder)
    - Play game
  - 2:
    - Create a new or use an existing Player Controller
    - Either:
      - 1:
        - Change its parent from PlayerController to UINavController
      - 2:
        - Add an UINavPCComponent to your existing Player Controller and add the UINavPCReceiver interface.
    - Make sure this new UINavController is being used by the GameMode
    - Setup the widget you want to add to the screen as indicated in the following wiki page
    - Using the PlayerController, add the UINavWidget to the viewport, like in the UINavPC blueprint