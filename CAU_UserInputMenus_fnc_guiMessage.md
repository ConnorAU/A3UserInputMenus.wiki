### [CAU_UserInputMenus_fnc_guiMessage](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displayGuiMessage.sqf)

#### Description:
Create a popup message for a user to accept or deny, then execute code based on their decision.

#### Arguments:
`Parameters` : Array - Data applied to the display when created  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Text`: String - Used as structured text  
`Title`: String (Optional)  
`Button Clicked Code`: Code OR Array (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;If Array, format is `[Code,Any]` where `Any` is arguments provided as `_this`  
&nbsp;&nbsp;&nbsp;&nbsp;`Special Variable`:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_confirmed`: Bool - `true` if user clicked confirm button, `false` if they clicked cancel button  
`Button Confirm Text`: String (Optional) - Default "Ok"  
`Button Cancel Text`: String (Optional) - Default "Cancel". If not defined, the cancel option will be disabled  
`Parent Display`: Display (Optional) - Used when you need to force the dialog to open on top of a display  

#### Example 1:
```sqf
[
	["Do you accept these terms and conditions?"],
	"Agreement",
	{
		if _confirmed then {
			systemchat "You accepted the T&C's";
		} else {
			systemchat "You rejected the T&C's";
		};
	},
	"", // reverts to default
	""  // reverts to default, disable cancel option
] call CAU_UserInputMenus_fnc_guiMessage;
```
![Example1.png](https://i.imgur.com/miHLplp.png)

#### Example 2:
```sqf
// Disable cancel option, executes no additional code on confirmation
[
	["You are entering a restricted zone!"],
	"Warning:"
] call CAU_UserInputMenus_fnc_guiMessage;
```
![Example2.png](https://i.imgur.com/gb02paG.png)
