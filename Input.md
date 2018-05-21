I've decided to split input handling on two parts: Dispatcher that is responsible for managing Input instances, reading input events(and forwarding them to active Input instances), defining default keybindings and other managing stuff.  
And most important class: Input, Input is responsible for storing callbacks mapped to particular events.

### Usage:
```
input->action("ctrl-k").name().on([]{}).hold([]{}).off([]{});
input->defined("exit function").on([]{});
input->action("LMB").on([](float x, float y){});
input->forwardAction([](string action){})
```
First you need to define binding "ctrl-k", then in any order actions that will be performed when key combination will be pressed, repeated, or released.   
Name is obligatory, mainly for debug purposes.  
defined is for extracting already prepared bindings, i.e. defined by user.  
Mouse/joypad callbacks provides adequate values.  

### Features and behaviour
* Multiple bindings can be defined, all will be executed
* Input instance can be (de)activated
* When binding with modifier key will not be found, version without modifier will be executed, just in case of accidental press.
* Modifier keys can be used also as regular keys, just do not define key.
* forwardAction should not be overused, originally created to provide UI more contextual behaviours, like handling 'esc' in specific states. 

### Named keys, i think that I don't to explain them:  
"space"  
"esc"  
"enter"  
"tab"  
"backspace"  
"insert"  
"delete"  
"right", "left", "down", "up"  
"pageUp", "pageDown"  
"home", "end"  
"capsLock"  
"scrollLock"  
"printScreen"  
"pause"  
"f1"-"f12"  
"menu"  
"shift","ctrl","alt","super"  
"scrollUp", "scrollDown"  
"LMB", "MMB", "RMB"  
"minus"  
"LT", "RT"  
"MousePosition"  
"MouseMove"  

### Future
* Support for controller will be added
* Ranges of keys, i.e. values between 0-9 or a-z, with forwarding key to function
* Forwarding keys to functions
