Minimap Button Frame Revisited v3.2 Readme.txt

Maintained by: Dyrella
Repository: https://github.com/missdyrella/wotlk-335a-mbf-revisited

Based on Minimap Button Frame Enhanced (v3.1) by Angelouss, which itself
updated the original Minimap Button Frame (3.3.5a):
   Original Curse Link: http://wow.curse.com/downloads/wow-addons/details/minimap-button-frame.aspx

Installation
------------
1. Download or clone the repository:
   git clone https://github.com/missdyrella/wotlk-335a-mbf-revisited.git
2. Place the "Minimap_Button_Frame_Revisited" folder inside:
   <WoW_dir>\Interface\AddOns\
3. Restart WoW (or run /reload if updating).

Minimap Button Controls
-----------------------
  - Left-click          : Open the configuration screen
  - Right-click         : Show / hide the frame and all collected buttons
  - Shift + Right-click : Open the rearrange menu
  - Right-click + drag  : Move the minimap button anywhere

Slash Commands
--------------
  /mbf                  : Opens the options / command line help
  /mbf add [button]     : Adds a non-gathered button (or button under cursor)
  /mbf remove [button]  : Removes a gathered button (or button under cursor)
  /mbf show             : Shows the main MBF frame
  /mbf hide             : Hides the main MBF frame
  /mbf info             : Prints debug info about the frame under the cursor
  /mbf config           : Opens the configuration screen
  /mbf help             : Displays command help

History
-------
Revisited 3.2   Fixed  - Alphabetical sorting now uses dataObject.label and strips
                         LibDBIcon10_/FuBarPlugin prefixes and common button suffixes
                         instead of sorting by raw internal frame names or live
                         text (such as BugSack error counts or Questie quest status).
                Fixed  - Cached sort keys in sortChildren() so both Alphabetical and
                         Blizzard First/Last modes sort consistently.
                Change - Renamed to Minimap Button Frame Revisited by Dyrella (based
                         on Minimap Button Frame Enhanced v3.1 by Angelouss).