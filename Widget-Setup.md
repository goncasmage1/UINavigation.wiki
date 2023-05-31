In order to allow your widgets to be navigated using the plugin, you'll have to do some modifications to them:
- Change your widget blueprint's parent class to **UINavWidget**
- Replace all your buttons with **UINavComponents**:
  - UINavComponents are a subclass of **UserWidget** which has a mandatory Button and optional Text Block. They are the core navigation components of the plugin and you should always use them when representing an element that you want the player to navigate to with the keyboard and gamepad.
  - UINavComponents have **OnClicked**, **OnPressed** and **OnReleased** events that will be called regardless of the input method you're using.
  - **OnHovered** and **OnUnhovered** events will only be triggered by the mouse, so you should use the **OnNavigate** event in the UINavWidget instead. UINavComponents also have **OnNavigatedTo** and **OnNavigatedFrom** events, which are called when they are navigated to (i.e. hovered) and navigated from (i.e. unhovered).
  - Override **GetInitialFocusComponent** to specify which UINavComponent should be navigated to (i.e. focused) when this widget is navigated to (i.e. focused). By default, it's the first UINavComponent in the hierarchy.

**Important Note**: Buttons that are only supposed to be clicked with the mouse should be normal Buttons and should NOT be focusable. In your project, the only widgets that should be Focuseable are your UINavWidgets,  your UINavComponents and the Buttons inside the UINavComponents, nothing else!

If a UserWidget doesn't have any buttons to navigate at any point in its lifetime, it doesn't need to be a UINavWidget.