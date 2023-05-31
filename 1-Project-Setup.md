Please note that the UI Navigation plugin's latest 3.0 version only supports Enhanced Input.

In order to setup the plugin, do the following steps:

- Go to ProjectSettings --> User Interface (inside "Engine" category) --> and set Render Focus Rule to "Never"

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
    - Using the PlayerController, add the UINavWidget to the viewport as you normally would, with CreateWidget and AddToViewport.