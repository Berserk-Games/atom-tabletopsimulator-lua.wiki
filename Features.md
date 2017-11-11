# Features

## Connected to Tabletop Simulator

The package connects Atom to Tabletop Simulator; the two communicate to each other so you can edit your code in Atom and sent it to TTS, and then TTS can send feedback (such as error messages) back to Atom.  If you select an object in TTS and select the menu option to edit its code, that code will be sent to Atom.

## Autocomplete

The package knows the Tabletop Simulator API, as well as the API for all the Lua packages available in the TTS environment, and it will provide suggestions for them as you type.  For some TTS API functions it will also provide a second, verbose snippet; functions which take a Table of parameters will be expanded out for you if you select this second option, letting you figure out what options you need without having to jump back to the API docs.
![Example of createButton verbose expansion](https://i.imgur.com/NaKFlzb.png)