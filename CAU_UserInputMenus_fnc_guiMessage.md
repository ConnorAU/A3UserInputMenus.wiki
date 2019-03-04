### [CAU_UserInputMenus_fnc_guiMessage](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displayGuiMessage.sqf)

#### Description:
Create a popup message for a user to accept or deny, then execute code based on their decision.

#### Syntax:
* `Mode`: String - Always use `"init"`
* `Arguments`: Array of String and Code  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Text`: String - Used as structured text  
&nbsp;&nbsp;&nbsp;&nbsp;1. `Title`: String (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;2. `Button Left Text`: String (Optional) - Default "Ok"  
&nbsp;&nbsp;&nbsp;&nbsp;3. `Button Left Code`: Code (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;4. `Button Right Text`: String (Optional) - Default "Cancel"  
&nbsp;&nbsp;&nbsp;&nbsp;5. `Button Right Code`: Code (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;**Note:** If `Button Right Text` and `Button Right Code` remain as their default values (`""` and `{}` respectively), the option to cancel will be disabled.

#### Example 1:
```sqf
[
	"init",
	[
		"Do you accept these terms and conditions?",
		"Agreement",
		"", // reverts to default
		{
			systemchat "You accepted the T&C's";
		},
		"", // reverts to default
		{
			systemchat "You rejected the T&C's";
		}
	]
] call CAU_UserInputMenus_fnc_guiMessage;
```
![Example1.png](https://i.imgur.com/gqnMefe.png)

#### Example 2:
```sqf
// Hides the option to cancel, executes no additional code on confirmation
[
	"init",
	[
		"You are entering a restricted zone!",
		"Warning:"
	]
] call CAU_UserInputMenus_fnc_guiMessage;
```
![Example2.png](https://i.imgur.com/TOE19oQ.png)