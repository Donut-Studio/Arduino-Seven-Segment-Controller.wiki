# BYTES
Most common seven segment displays have 7 segments (a to g) and one decimal point.
These eight segments can be enabled or disabled to display a specific number, character or symbol.
Coincidentally, one byte contains eight bits, which can be rather on(1) or off(2).
Thus, one byte can define the state of all the segments on one digit.

This library uses the following byte-definition for the segments:
```cpp
0b00000001 = a segment
0b00000010 = b segment
...
0b01000000 = g segment
0b10000000 = decimal point
```

With this you can define different bytes for specific characters.
Those are all the functions to get an preprogrammed byte:
```cpp
byte getNumber(int number);
byte getCharacter(char character);
byte getMinus();
byte getDot();
byte getSegment(byte segmentIndex);
```
