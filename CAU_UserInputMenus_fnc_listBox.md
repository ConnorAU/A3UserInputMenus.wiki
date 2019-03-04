### [CAU_UserInputMenus_fnc_listBox](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displayListbox.sqf)

#### Description:
Create a list dialog for a user to select an item, then execute code with their choice as the argument.

#### Syntax:
* `Mode`: String - Always use `"init"`
* `Arguments`: Array of String, Code and Array  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Items`: Array of Array  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Item Data`: Array of String and Array - Any number of arrays defining information used when creating list rows  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `Text Data`: Array of String and Array  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `Text`: String  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `Color`: Array of Number (Optional) - Default `[1,1,1,1]`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `Text Right Data`: Array of String and Array (Optional, same format as `Text Data`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. `Picture Data`: Array of String and Array (Optional, same format as `Text Data`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. `Picture Right Data`: Array of String and Array (Optional, same format as `Text Data`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. `Tooltip`: String (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. `Data`: String (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. `Value`: Number (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;1. `Title`: String (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;2. `Button Left Text`: String (Optional) - Default "Ok"  
&nbsp;&nbsp;&nbsp;&nbsp;3. `Button Left Code`: Code (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;4. `Button Right Text`: String (Optional) - Default "Cancel"  
&nbsp;&nbsp;&nbsp;&nbsp;5. `Button Right Code`: Code (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;**Note 1:** If `Button Right Text` and `Button Right Code` remain as their default values (`""` and `{}` respectively), the option to cancel will be disabled.  
&nbsp;&nbsp;&nbsp;&nbsp;**Note 2:** Arguments provided to button code are: `[selected row index (Number),lbData (String),lbValue (Number)]`.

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
	"init",
	[
		_vehicles,
		"Vehicle selection",
		"", // reverts to default
		{
			params ["_index","_data","_value"];
			hint format["_index: %1\n_data: %2\n_value: %3",_index,_data,_value];
		},
		"", // reverts to default
		{
			hint "No vehicle selected"
		}
	]
] call CAU_UserInputMenus_fnc_listbox;
```
![Example1.png](https://i.imgur.com/OFKDjdj.png)

#### Example 2:
```sqf
// Hides the option to cancel
[
	"init",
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
		"Faction Selection",
		"Confirm",
		{
			params ["_index","_data","_value"];
			hint format["_index: %1\n_data: %2\n_value: %3",_index,_data,_value];
		}
	]
] call CAU_UserInputMenus_fnc_listbox;
```
![Example2.png](https://i.imgur.com/0KaETF2.png)