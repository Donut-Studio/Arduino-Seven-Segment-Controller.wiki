# Constructor
## `SegmentController(bool commonAnode, int segmentPins[8], int digitPins[], byte displayLength, byte refreshTime);`
- `bool commonAnode` -> display type: true=common anode; false=common cathode
- `int segmentPins[8]` -> the segment pins (if you did not connect the decimal pin, just set its value to 0)
- `int digitPins[]` -> the digit pins (any size; **Attention** for displays with a size greater than 6, change the `MAXDIGITS` value in the header file to your preferences)
- `byte displayLength` -> how many digits does your display have?
- `byte refreshTime` -> the time (in milliseconds) to refresh the display (if you notice flickering reduce this value)


***

# Main

## `void refresh()` 
refreshes the display (has to be called in the loop) 

## `void clear()`
cleares the display

## `void transform(int shift)`
move the displayed bytes to the right(positive value) or left(negative value)

## `void setBrightness(byte brightness)`
sets the brightness (0=off; 255=max)

## `void getBrightness()`
_returns_ the current brightness 


***

# Display