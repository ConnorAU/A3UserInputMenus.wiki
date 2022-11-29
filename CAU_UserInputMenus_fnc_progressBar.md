### [CAU_UserInputMenus_fnc_progressBar](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displayProgressBar.sqf)

#### Description:
Create a progress bar display/overlay to show action progress with the option to abort if desired.

#### Arguments:
`Parameters` : Array - Data applied to the display when created  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Duration`: Number - Duration the progress bar will be active for (in seconds)  
&nbsp;&nbsp;&nbsp;&nbsp;1. `Image`: String (Optional) - Image file path to use an icon on the progress bar  
&nbsp;&nbsp;&nbsp;&nbsp;2. `Overlay`: Bool (Optional) - Default `true`. `true` to create as an overlay. `false` to create as a clickable dialog.  
&nbsp;&nbsp;&nbsp;&nbsp;3. `Arguments`: Any (Optional) - Arguments provided to `Condition` as `_this`.  
&nbsp;&nbsp;&nbsp;&nbsp;4. `Condition`: Code (Optional) - Condition to keep the progress bar alive. Return false to abort.  
&nbsp;&nbsp;&nbsp;&nbsp;5. `onProgress`: Code (Optional) - Code to execute on every progress iteration (every frame)  
`Title`: String (Optional) - Default: `"Progress"`  
`Code`: Code OR Array (Optional) - Executed when the progress bar closes  
&nbsp;&nbsp;&nbsp;&nbsp;If Array, format is `[Code,Any]` where `Any` is arguments provided as `_this`  
&nbsp;&nbsp;&nbsp;&nbsp;`Special Variables`:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_completed`: Bool - `true` if the progress bar reached 100%, `false` if it was aborted or interrupted  
`Parent Display`: Display (Optional) - Default: `Display 46`. Defines which display the progress bar will be created on. If overlay is `false`, the progress bar will use a sub-display created on the defined display.  

#### Example 1:
```sqf
[
	[
		10,"a3\ui_f\data\gui\cfg\notifications\tridentenemy_ca.paa",
		false, // Clickable mode
		stance player,
		{stance player == _this}, // Abort if player changes stance
		{systemchat format["onProgress %1",diag_tickTime]}
	],
	"My progress",
	{systemchat (["Aborted","Completed"] select _completed)},
	displayNull // Defaults to Display 46
] call CAU_UserInputMenus_fnc_progressBar;
```
![Example1.png](https://i.imgur.com/JLYWlvI.png)

#### Example 2:
```sqf
[
	[
		10,"a3\ui_f\data\gui\cfg\notifications\tridentenemy_ca.paa",
		true, // Overlay mode
		stance player,
		{stance player == _this}, // Abort if player changes stance
		{systemchat format["onProgress %1",diag_tickTime]}
	],
	"My progress",
	{systemchat (["Aborted","Completed"] select _completed)},
	findDisplay 12 // Create this progress bar on the map display
] call CAU_UserInputMenus_fnc_progressBar;
```
![Example2.png](https://i.imgur.com/UeMvcti.png)
