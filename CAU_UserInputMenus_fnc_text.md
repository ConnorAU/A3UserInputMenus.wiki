### [CAU_UserInputMenus_fnc_text](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displayText.sqf)

#### Description:
Create a text dialog for a user to provide text input, then execute code with their text input as the argument.

#### Arguments:
`Parameters` : Array - Data applied to the display when created  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Multiline`: Bool (Optional, default: false) - Single or Multiline dialog  
&nbsp;&nbsp;&nbsp;&nbsp;1. `Start Text`: String (Optional) - Text printed to the edit control when the display opens  
`Title`: String (Optional)  
`Button Clicked Code`: Code OR Array (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;If Array, format is `[Code,Any]` where `Any` is arguments provided as `_this`  
&nbsp;&nbsp;&nbsp;&nbsp;`Special Variables`:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_confirmed`: Bool - `true` if user clicked confirm button, `false` if they clicked cancel button  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_text`: String - Contents of the text input control  
`Button Confirm Text`: String (Optional) - Default "Ok"  
`Button Cancel Text`: String (Optional) - Default "Cancel". If not defined, the cancel option will be disabled  
`Parent Display`: Display (Optional) - Used when you need to force the dialog to open on top of a display  

#### Example 1:
```sqf
[
    [true,""],
    "Send alert to all players",
    {
        if _confirmed then {
            systemchat format["Message content: %1",_text];
        } else {
            systemchat "Message cancelled";
        };
    },
    "Send",
    ""  // reverts to default
] call CAU_UserInputMenus_fnc_text;
```
![Example1.png](https://i.imgur.com/SES1fUp.png)

#### Example 2:
```sqf
// Disable cancel option
[
    [false,""],
    "Name a flavour of ice-cream",
    {
        systemchat format["Submitted flavour: %1",_text];
    },
    "Submit"
] call CAU_UserInputMenus_fnc_text;
```
![Example2.png](https://i.imgur.com/wdG386f.png)
