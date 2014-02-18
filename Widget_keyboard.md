# Options

_This widget hasn't any option._

# Methods

_This class hasn't any method._

# Static methods

* _Boolean_ $.webos.keyboard.**pressed**(**keys**) : Check if some keys are currently pressed.
 * _String|Array_ **keys** Keys. For multiple keys, you can either give an array or separate keys by a plus sign (e.g. `ctrl+alt+del`).
* _Boolean_ $.webos.keyboard.**systemKeyDown**() : Check if the system key is pressed.
* _String_ $.webos.keyboard.**keycode2Name**(**keycode**) : Translate a key code to a key name.
 * _Number_ **keycode** The key code.
* _Number_ $.webos.keyboard.**name2Keycode**(**name**) : Translate a key name to a key code.
 * _String_ **name** The key name.
* $.webos.keyboard.**bind**(**el**, **keycode**, **callback**) : Listen when a key is pressed.
 * _jQuery_ **el** Check if the window containing this element is active.
 * _String_ **keycode** The keys sequence. See `$.webos.keyboard.pressed`.
 * _Function_ **callback** The callback function.
