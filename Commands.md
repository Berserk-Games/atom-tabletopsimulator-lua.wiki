# Commands

These commands are accessible via Atom's ```Packages->Tabletop Simulator``` menu, or via the right-click ```Tabletop Simulator``` context menu.  You may assign keyboard shortcuts to them in your ```keymap.cson``` file (use the command name listed under the command title).

## Get Objects 
`tabletopsimulator-lua:getObjects`

Downloads all existing scripts in a loaded Tabletop Simulator game. When you activate this command the state of the table will be transferred to Atom - the location and size of all objects in the game.  When you subsequently do a ```Save And Play``` it is this state that will be restored in Tabletop Simulator; i.e. no matter how your script changes the objects in the game (or you manually edit the objects in the game), they will be restored to this condition.  If you make changes to the game in TTS and wish to keep them you have to do another ```Get Objects``` to store those changes in Atom.


## Save And Play
`tabletopsimulator-lua:saveAndPlay`

Save all open scripts and send them to Tabletop Simulator, as well as restore the state of the game to that which was stored on the last ```Get Objects```.  By default this will close all open scripts, though this behaviour can be changed in the package settings.

## Go To Function...
`tabletopsimulator-lua:gotoFunction`

## tabletopsimulator-lua:jumpToFunction

## tabletopsimulator-lua:gotoLastError
## tabletopsimulator-lua:displayCurrentFunction
## tabletopsimulator-lua:selectFunction
## tabletopsimulator-lua:expandSelection
## tabletopsimulator-lua:retractSelection
## tabletopsimulator-lua:toggleSelectionCursor
