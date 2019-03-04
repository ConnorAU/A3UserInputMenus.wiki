### [CAU_UserInputMenus_fnc_slider](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displaySlider.sqf)

#### Description:
Create a slider dialog for a user to select a value within a range, then execute code with their selected value as the argument.

#### Syntax:
* `Mode`: String - Always use `"init"`
* `Arguments`: Array of String, Code, Number and Array  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Range`: Array of Number  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `Minimum`: Number - Minimum slider value  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `Maximum`: Number - Maximum slider value  
&nbsp;&nbsp;&nbsp;&nbsp;1. `Position`: Number (Optional) - Starting value between the min and max range  
&nbsp;&nbsp;&nbsp;&nbsp;2. `Speed`: Array of Number  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `Line`: Number - Value to move when clicking the outer arrows  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `Page`: Number - Value to move when clicking inside the slider bar  
&nbsp;&nbsp;&nbsp;&nbsp;3. `Title`: String (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;4. `Button Left Text`: String (Optional) - Default "Ok"  
&nbsp;&nbsp;&nbsp;&nbsp;5. `Button Left Code`: Code (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;6. `Button Right Text`: String (Optional) - Default "Cancel"  
&nbsp;&nbsp;&nbsp;&nbsp;7. `Button Right Code`: Code (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;8. `Format Code`: Code (Optional) - Used to format the value output displayed in the title bar (special variable `_value`)  
&nbsp;&nbsp;&nbsp;&nbsp;**Note 1:** If `Button Right Text` and `Button Right Code` remain as their default values (`""` and `{}` respectively), the option to cancel will be disabled.  
&nbsp;&nbsp;&nbsp;&nbsp;**Note 2:** Arguments provided to button code are: `[value (Number)]`.

#### Example 1:
```sqf
[
    "init",
    [
        [1,60],
        30,
        [1,1],
        "Set charge timer",
        "Set Timer",
        {
            params ["_value"];
            systemchat format["Charge set to explode in %1 seconds",round _value];
        },
        "Abort",
        {
            systemchat "Setting charge aborted";
        },
        {format["%1 seconds",round _value]}
    ]
] call CAU_UserInputMenus_fnc_slider;
```
![Example1.png](https://i.imgur.com/WjttaZK.png)

#### Example 2:
```sqf
// Hides the option to cancel
[
    "init",
    [
        [1,10],
        5,
        [1,1],
        "Rate your experience",
        "Submit",
        {
            params ["_value"];
            systemchat format["Rating %1 submitted",round _value];
        },
        "",
        {},
        {format["%1 out of 10",round _value]}
    ]
] call CAU_UserInputMenus_fnc_slider;
```
![Example2.png](https://i.imgur.com/cRIprO5.png)