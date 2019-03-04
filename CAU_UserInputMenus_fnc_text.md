### [CAU_UserInputMenus_fnc_text](https://github.com/ConnorAU/A3UserInputMenus/blob/master/addon/systems/displayText.sqf)

#### Description:
Create a text dialog for a user to provide text input, then execute code with their text input as the argument.

#### Syntax:
* `Mode`: String - Always use `"init"`
* `Arguments`: Array of String, Code, Number and Array  
&nbsp;&nbsp;&nbsp;&nbsp;0. `Multiline`: Bool (Optional, default: false) - Single or Multiline dialog  
&nbsp;&nbsp;&nbsp;&nbsp;1. `Title`: String (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;2. `Button Left Text`: String (Optional) - Default "Ok"  
&nbsp;&nbsp;&nbsp;&nbsp;3. `Button Left Code`: Code (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;4. `Button Right Text`: String (Optional) - Default "Cancel"  
&nbsp;&nbsp;&nbsp;&nbsp;5. `Button Right Code`: Code (Optional)  
&nbsp;&nbsp;&nbsp;&nbsp;**Note 1:** If `Button Right Text` and `Button Right Code` remain as their default values (`""` and `{}` respectively), the option to cancel will be disabled.  
&nbsp;&nbsp;&nbsp;&nbsp;**Note 2:** Arguments provided to button code are: `[input (text)]`.

#### Example 1:
```sqf
[
    "init",
    [
        true,
        "Send alert to all players",
        "Send",
        {
            params ["_input"];
            systemchat format["Message content: %1",_input];
        },
        "", // reverts to default
        {
            systemchat "Aborted sending message to all players";
        }
    ]
] call CAU_UserInputMenus_fnc_text;
```
![Example1.png](https://i.imgur.com/SES1fUp.png)

#### Example 2:
```sqf
// Hides the option to cancel
[
    "init",
    [
        false,
        "Name a flavour of ice-cream",
        "Submit",
        {
            params ["_input"];
            systemchat format["Submitted flavour: %1",_input];
        }
    ]
] call CAU_UserInputMenus_fnc_text;
```
![Example2.png](https://i.imgur.com/wdG386f.png)