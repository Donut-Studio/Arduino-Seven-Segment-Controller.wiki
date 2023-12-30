# Constructor

## `SegmentController(bool commonAnode, int segmentPins[8], int digitPins[], byte displayLength, byte refreshTime)`
Creates an instance of the controller class with the necessary information about the display.
- `bool commonAnode` -> display type: true=common anode; false=common cathode
- `int segmentPins[8]` -> the segment pins (if you did not connect the decimal pin, just set its value to 0)
- `int digitPins[]` -> the digit pins (any size; **Attention** for displays with a size greater than 6, change the `MAXDIGITS` value in the header file to your preferences)
- `byte displayLength` -> how many digits does your display have?
- `byte refreshTime` -> the time (in milliseconds) to refresh the display (if you notice flickering reduce this value)


***

# Main

## `void refresh()` 
Refreshes the display (has to be called in the loop).

## `void clear()`
Cleares the display.

## `void transform(int shift)`
Move the displayed bytes to the right(positive value) or left(negative value).

## `void setBrightness(byte brightness)`
Sets the brightness (0=off; 255=max).

## `void getBrightness()`
_Returns_ the current brightness.


***

# Display

## `void setByte(byte b[])`
Displayes a byte array on the display.
- `byte b[]` -> the byte array to display (make sure it has the same length as your digit count)

## `void setInt(int number, bool showLeadZeros = false)`
Displayes a integer on the display. The function breaks if the number is too large to be displayed.
- `int number` -> the number to display
- `bool showLeadZeros` -> lead zeros after the actual number will be displayed if true

## `void setString(String text, int shift = 0)`
Displayes a string on the display.
- `String text` -> the string to display
- `int shift` -> if you wish to shift the text to the right(positive value) or left (negative value)

## `void setDigit(byte digitIndex, byte b)`
Changes the displayed byte on a specific digit.
- `byte digitIndex` -> the index of the digit
- `byte b` -> the new byte 

## `byte getDigit(byte digitIndex)`
_Returns_ the current displayed byte on a specific digit.
- `byte digitIndex` -> the index of the digit

## `void setDigitSegment(byte digitIndex, byte segmentIndex, bool value)`
Enables/disables a segment of a specific digit.
- `byte digitIndex` -> the index of the digit
- `byte segmentIndex` -> the index of the segment
- `bool value` -> the value of the segment (false=off, true=on)


***

# Scroller

## `void setScroller(String text)`
Starts the scroller with a text.
- `String text` -> the string to be displayed on the display

## `void setScroller(byte bytes[], int size)`
Starts the scroller with an array of bytes.
- `byte bytes[]` -> the array of bytes
- `int size` -> the length of the array

## `void appendScroller(String text)`
Add text to the end of the scroller.
- `String text` -> the string to add

## `void appendScroller(byte bytes[], int size)`
Add an array of bytes to the end of the scroller.
- `byte bytes[]` -> the array of bytes 
- `int size` -> the length of the array

## `void setScrollElement(byte index, byte b)`
Changes a byte of the scroller at a specific index.
- `byte index` -> the index of where to change the byte
- `byte b` -> the new byte

## `byte getScrollElement(byte index)`
_Returns_ the byte at a specific index of the scroller.
- `byte index` -> the index of the byte

## `byte getScrollerLength()`
_Returns_ the length of the scroller.

## `void setScrollerUpdateTime(unsigned int updateTime)`
Changes the time when the next character of the scroller is printed on the display.
- `unsigned int updateTime` -> the time in milliseconds

## `unsigned int getScrollerUpdateTime()`
_Returns_ the update time of the scroller.


***

# Get

## `byte getNumber(int number)`
_Returns_ the corresponding byte of a number.
- `int number` -> a number from 0 to 9

## `byte getCharacter(char character)`
_Returns_ the corresponding byte of a character.
- `char character` -> a character (0-9, a-z, `, ! ? = > < ( ) / \ * " ^`)

## `byte getMinus()`
_Returns_ the minus (`0b01000000`, g segment).

## `byte getDot()`
_Returns_ the dot (`0b10000000`, decimal point).

## `byte getSegment(byte segmentIndex)`
_Returns_ one of the segments as a byte.
- `byte segmentIndex` -> the index of the segment


***

# Bytes

## `byte combineBytes(byte byte1, byte byte2)`
_Returns_ the two bytes combined with the and operation.
- `byte byte1` -> the first byte
- `byte byte2` -> the second byte

## `byte subtractBytes(byte byte1, byte subtraction)`
_Returns_ a new byte where the enabled segments from `subtraction` are disabled on `byte1`.
- `byte byte1` -> the byte to subtract from
- `byte subtraction` -> the segments to disable in the first byte

## `byte setSegment(byte byte1, byte segmentIndex, bool value)`
_Returns_ a new byte where a specific segment is enabled/disabled.
- `byte byte1` -> the byte to enable/disable the segment
- `byte segmentIndex` -> the index of the segment
- `bool value` -> the value of the segment (false=off, true=on)

## `bool isSegmentActive(byte byte1, byte segmentIndex)`
_Returns_ true if the specific segment of a byte is active.
- `byte byte1` -> the byte to check
- `byte segmentIndex` -> the index of the segment


***

# Effects

## `void setDigitState(byte digitIndex, bool value)`
Enable/disable a digit of the display.
- `byte digitIndex` -> the index of the digit
- `bool value` -> the value of the digit (true=enabled, false=disabled)

## `void setDigitStateAll(bool value)`
Enables/disables all digits of the display.
- `bool value` -> the value of the digits (true=enabled, false=disabled)

## `bool getDigitState(byte digitIndex)`
_Returns_ true if a digit is enabled, false if not.
- `byte digitIndex` -> the index of the digit

## `void setBlinking(byte digitIndex, bool value)`
Enable/disable blinking on a digit of the display.
- `byte digitIndex` -> the index of the digit
- `bool value` -> the value of the blink effect (true=enabled, false=disabled)

## `void setBlinkingAll(bool value)`
Enables/disables blinking on all digits of the display.
- `bool value` -> the value of the blink effect (true=enabled, false=disabled)

## `bool getBlinking(byte digitIndex)`
_Returns_ true if a digit blinks, false if not.
- `byte digitIndex` -> the index of the digit

## `void setBlinkInterval(unsigned int blinkInterval)`
Sets the interval of the blink effect. The blink interval defines how long the digit is enabled/disabled.
- `unsigned int blinkInterval` -> the blink interval in milliseconds

## `unsigned int getBlinkInterval()`
_Returns_ the blink interval.

## `void resetEffects()`
Resets all effects.


***

# Other

## `bool isNumberInRange(int number)`
_Returns_ true if the number can be shown on the display, false if not.
- `int number` -> the number to verify

## `bool isNumberInRange(float number)`
_Returns_ true if the number can be shown on the display, false if not.
- `float number` -> the number to verify

## `bool isDigitInRange(byte digitIndex)`
_Returns_ true if the index is in range, false if not.
- `byte digitIndex` -> the index to verify

## `bool isSegmentInRange(byte segmentIndex)`
_Returns_ true if the index is in range, false if not.
- `byte segmentIndex` -> the index to verify