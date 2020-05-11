1. Download the script version of this mod from the [releases](https://github.com/ConnorAU/A3UserInputMenus/releases) page
2. Drag and drop the `cau` folder into your mission root
3. Open your existing mission `description.ext`
4. Add the following line inside `CfgFunctions`
```cpp
#include "cau\userinputmenus\CfgFunctions.cpp"
```
5. At the bottom of your `description.ext`, add the following lines
```cpp
#include "cau\userinputmenus\systems\_macros.inc"
#include "cau\userinputmenus\systems\_defines.inc"
#include "cau\userinputmenus\controls.cpp"
#include "cau\userinputmenus\systems\displayColorPicker.cpp"
#include "cau\userinputmenus\systems\displayGuiMessage.cpp"
#include "cau\userinputmenus\systems\displayListbox.cpp"
#include "cau\userinputmenus\systems\displayListboxMulti.cpp"
#include "cau\userinputmenus\systems\displayProgressBar.cpp"
#include "cau\userinputmenus\systems\displaySlider.cpp"
#include "cau\userinputmenus\systems\displayText.cpp"
#include "cau\userinputmenus\systems\displayTextMulti.cpp"
```

An example `description.ext` can be found inside the script release files if you are confused by any of the instructions above.