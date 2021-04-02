In order to setup the plugin, do the following steps:

- Go to ProjectSettings --> User Interface (inside "Engine" category) --> and set Render Focus Rule to "Never"

- Open UINavInput.ini located in this plugin's Content folder, and copy all the ActionMappings in that file to your project's DefaultInput.ini file, located in your project's Config folder. If your project doesn't have this ini file, simply add an input action to it, and that file will be generated. After you've done this, restart the editor for the changes to take place. (Backup your previous DefaultInput.ini file just in case!)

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
    - Create new UserWidget, change its parent to UINavWidget
    - Setup the widget as indicated in this blueprint
    - Using the PlayerController, add the UINavWidget to the viewport, like in the UINavPC blueprint