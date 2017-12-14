You can do some actions from the right-click popup menu on GraphBoard.
If you customize this menu, define the following two functions.

## GraphBoard_Menu(graphNames) 
This is a function that receive the selected graph names as a text wave and return a string indicating the popup menu items.
The returned string is a list of menu items delimited by `;`.

If you use the default popup menu items, use returned value of `GraphBoard_DefaultMenu(graphNames)`.
```
// Example:
// When one graph is selected，add "send to clipboard" to the popup menu.
Function/S GraphBoard_Menu(graphNames)
  WAVE/T graphNames
  String list = GraphBoard_DefaultMenu(graphNames) // use default menu items, too
	
  switch(numpnts(graphNames))
    case 1:
      list += "----------;" // separator line
      list += "send to clipboard;"
      break
    default:
  endswitch	

  return list
End
```

## GraphBoard_MenuAction(action, graphNames)
This is a function that receive the selected action and selected graph names, and do action to the selected graph(s). 

If you use the default popup menu actions, call `GraphBoard_DefaultMenuAction(action, graphNames)`.

```
// Example:
// When "send to clipboard" is selected from the popup menu, send an image of the selected graph to the clipboard.
Function GraphBoard_MenuAction(action, graphNames)
  String action; WAVE/T graphNames
  
  GraphBoard_DefaultMenuAction(action, graphNames) // use default actions, too
  
  strSwitch(action)
    case "send to clipboard":
      SavePICT/WIN=$graphNames[0] as "Clipboard"
      break
    default:  
  endSwitch
End
```