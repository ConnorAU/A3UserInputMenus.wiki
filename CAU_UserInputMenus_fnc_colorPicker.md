### [CAU_UserInputMenus_fnc_colorPicker](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displayColorPicker.sqf)

#### Description:
Create a color picker dialog where the user can select a color using RGBA1, RGBA256, HTML and the grid selector, then execute code with their selected color as the argument.

#### Arguments:
`Parameters` : Array - Data applied to the display when created  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Color`: String or Array - Defines the selected color when the display opens. Accepts RGBA1 and RGBA256 color array and HTML string formats. Defaults to profile color  
`Title`: String (Optional)  
`Button Clicked Code`: Code OR Array (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;If Array, format is `[Code,Any]` where `Any` is arguments provided as `_this`  
&nbsp;&nbsp;&nbsp;&nbsp;`Special Variables`:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_confirmed`: Bool - `true` if user clicked confirm button, `false` if they clicked cancel button  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_colorRGBA1`: Array - Selected color in RGBA1 format (eg: `[1,0,0,0.5]`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_colorRGBA256`: Array - Selected color in RGBA256 format (eg: `[255,0,0,128]`)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_colorHTML`: String - Selected color in HTML format (eg: `"#80FF0000"`)  
`Button Confirm Text`: String (Optional) - Default "Ok"  
`Button Cancel Text`: String (Optional) - Default "Cancel". If not defined, the cancel option will be disabled  
`Parent Display`: Display (Optional) - Used when you need to force the dialog to open on top of a display  

#### Example 1:
```sqf
[
    [[1,0,0,1]],
    "Please select a color",
    {
        if _confirmed then {
            player setObjectTexture [0,format(["#(argb,8,8,3)color(%1,%2,%3,%4)"]+_colorRGBA1)];
            hint parseText format["<t color='%1'>Hi there</t>",_colorHTML];
        };
    },
    "",""
] call CAU_UserInputMenus_fnc_colorPicker;
```
![Example1.png](https://i.imgur.com/IigqjlD.png)

#### Example 2:
```sqf
// Disable cancel option
[
    ["#00C7A5"],
    "Please select a color",
    {
        if _confirmed then {
            uiNameSpace setVariable ["Display3DENCopy_data",[
                "Color Selected",
                [
                    "// RGBA1",_colorRGBA1,"",
                    "// RGBA256",_colorRGBA256,"",
                    "// HTML",_colorHTML
                ] joinString endl
            ]];
            createDialog "Display3DENCopy";
        };
    }
] call CAU_UserInputMenus_fnc_colorPicker;
```
![Example2.png](https://i.imgur.com/4ZF4wsj.png)
![Example2Result.png](https://i.imgur.com/d23OHSt.png)
