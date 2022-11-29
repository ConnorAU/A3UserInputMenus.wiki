### [CAU_UserInputMenus_fnc_slider](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displaySlider.sqf)

#### Description:
Create a slider dialog for a user to select a value within a range, then execute code with their selected value as the argument.

#### Arguments:
`Parameters` : Array - Data applied to the display when created  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Range`: Array  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `Minimum`: Number - Minimum slider value  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `Maximum`: Number - Maximum slider value  
&nbsp;&nbsp;&nbsp;&nbsp;1. `Position`: Number (Optional) - Starting value between the min and max range  
&nbsp;&nbsp;&nbsp;&nbsp;2. `Speed`: Array (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `Line`: Number - Value to move when clicking the outer arrows  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `Page`: Number - Value to move when clicking inside the slider bar  
`Title`: String (Optional)  
`Format Code`: Code (Optional) - Default {_position}. Used to format the value output displayed in the title bar  
&nbsp;&nbsp;&nbsp;&nbsp;`Special Variable`:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_position`: Number - Position of the slider  
`Button Clicked Code`: Code OR Array (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;If Array, format is `[Code,Any]` where `Any` is arguments provided as `_this`  
&nbsp;&nbsp;&nbsp;&nbsp;`Special Variables`:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_confirmed`: Bool - `true` if user clicked confirm button, `false` if they clicked cancel button  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_position`: Number - Position of the slider  
`Button Confirm Text`: String (Optional) - Default "Ok"  
`Button Cancel Text`: String (Optional) - Default "Cancel". If not defined, the cancel option will be disabled  
`Parent Display`: Display (Optional) - Used when you need to force the dialog to open on top of a display  

#### Example 1:
```sqf
[
    [
        [1,60],
        30,
        [1,1]
    ],
    "Set charge timer",
    {format["%1 seconds",round _position]},
    {
        if _confirmed then {
            systemchat format["Charge set to explode in %1 seconds",round _position];
        } else {
            systemchat "Setting charge aborted";
        };
    },
    "Set Timer",
    "Abort"
] call CAU_UserInputMenus_fnc_slider;
```
![Example1.png](https://i.imgur.com/WjttaZK.png)

#### Example 2:
```sqf
// Disable cancel option
[
    [
        [1,10],
        5,
        [1,1]
    ],
    "Rate your experience",
    {format["%1 out of 10",round _position]},
    {
        systemchat format["Rating %1 submitted",round _position];
    },
    "Submit"
] call CAU_UserInputMenus_fnc_slider;
```
![Example2.png](https://i.imgur.com/cRIprO5.png)
