### [CAU_UserInputMenus_fnc_listBox](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displayListbox.sqf)

#### Description:
Create a list dialog for a user to select an item, then execute code with their choice as the argument.

#### Arguments:
`Parameters` : Array - Data applied to the display when created  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Items`: Array  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Item Data`: Array - Any number of arrays defining information used to create list rows  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `Text Data`: Array  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `Text`: String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `Color`: Array (Optional) - Default `[1,1,1,1]`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `Text Right Data` (Optional, same format as `Text Data`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. `Picture Data` (Optional, same format as `Text Data`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. `Picture Right Data` (Optional, same format as `Text Data`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. `Tooltip`: String (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. `Data`: String (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. `Value`: Number (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;1. `Start Index`: Number (Optional) - Default 0. List row index selected when the display opens  
&nbsp;&nbsp;&nbsp;&nbsp;2. `Multi Select`: Bool (Optional) - Default false. Enables selecting multiple list entries  
`Title`: String (Optional)  
`Button Clicked Code`: Code OR Array (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;If Array, format is `[Code,Any]` where `Any` is arguments provided as `_this`  
&nbsp;&nbsp;&nbsp;&nbsp;`Special Variables`:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_confirmed`: Bool - `true` if user clicked confirm button, `false` if they clicked cancel button  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_index`: Number - Index of the selected row (Array of numbers when multi select is enabled)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_data`: String - lbData of the selected row (Array of strings when multi select is enabled)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_value`: Number - lbValue of the selected row (Array of numbers when multi select is enabled)  
`Button Confirm Text`: String (Optional) - Default "Ok"  
`Button Cancel Text`: String (Optional) - Default "Cancel". If not defined, the cancel option will be disabled  
`Parent Display`: Display (Optional) - Used when you need to force the dialog to open on top of a display  

#### Example 1:
```sqf
private _vehicles = [
	"C_Hatchback_01_sport_F",
	"C_Kart_01_F",
	"C_Offroad_02_unarmed_F",
	"C_Offroad_01_F",
	"C_Quadbike_01_F",
	"C_SUV_01_F",
	"C_Van_01_box_F"
] apply {
	[
		[getText(configFile >> "CfgVehicles" >> _x >> "displayName")],
		[],
		[getText(configFile >> "CfgVehicles" >> _x >> "picture")],
		[getText(configFile >> "CfgVehicles" >> _x >> "icon"),[random 1,random 1,random 1,1]],
		getText(configFile >> "CfgVehicles" >> _x >> "displayName"),
		_x,
		getNumber(configFile >> "CfgVehicles" >> _x >> "scope")
	]
};

[
	[
		_vehicles,
		4, // Selects the quadbike by default
		false // Multi select disabled
	],
	"Vehicle selection",
	{
		systemchat format["_confirmed: %1",_confirmed];
		systemchat format["_index: %1",_index];
		systemchat format["_data: %1",_data];
		systemchat format["_value: %1",_value];
	},
	"", // reverts to default
	""  // reverts to default, disable cancel option
] call CAU_UserInputMenus_fnc_listbox;
```
![Example1.png](https://i.imgur.com/OFKDjdj.png)

#### Example 2:
```sqf
// Disable cancel option
[
	[
		[
			[
				[localize "STR_WEST"],
				[format["%1 active units",west countSide allPlayers]],
				[
					getText(configfile >> "RscDisplayMultiplayerSetup" >> "west"),
					(configfile >> "RscDisplayMultiplayerSetup" >> "controls" >> "CA_B_West" >> "colorActive") call BIS_fnc_colorConfigToRGBA
				],
				[], 
				localize "STR_WEST", "west", 1
			],
			[
				[localize "STR_EAST"],
				[format["%1 active units",east countSide allPlayers]],
				[
					getText(configfile >> "RscDisplayMultiplayerSetup" >> "east"),
					(configfile >> "RscDisplayMultiplayerSetup" >> "controls" >> "CA_B_East" >> "colorActive") call BIS_fnc_colorConfigToRGBA
				],
				[], 
				localize "STR_EAST", "east", 0
			],
			[
				[localize "STR_GUERRILA"],
				[format["%1 active units",independent countSide allPlayers]],
				[
					getText(configfile >> "RscDisplayMultiplayerSetup" >> "guer"),
					(configfile >> "RscDisplayMultiplayerSetup" >> "controls" >> "CA_B_Guerrila" >> "colorActive") call BIS_fnc_colorConfigToRGBA
				],
				[], 
				localize "STR_GUERRILA", "independent", 2
			],
			[
				[localize "STR_CIVILIAN"],
				[format["%1 active units",civilian countSide allPlayers]],
				[
					getText(configfile >> "RscDisplayMultiplayerSetup" >> "civl"),
					(configfile >> "RscDisplayMultiplayerSetup" >> "controls" >> "CA_B_Civilian" >> "colorActive") call BIS_fnc_colorConfigToRGBA
				],
				[], 
				localize "STR_CIVILIAN", "civilian", 3
			]
		],
		0,false
	],
	"Faction Selection", 
	{
		systemchat format["_confirmed: %1",_confirmed];
		systemchat format["_index: %1",_index];
		systemchat format["_data: %1",_data];
		systemchat format["_value: %1",_value];
		systemchat format["_selection: %1",_selection];
	},
	"Confirm"
] call CAU_UserInputMenus_fnc_listbox;
```
![Example2.png](https://i.imgur.com/0KaETF2.png)
