# Getting Started
First of all, you'll have to connect a seven segment display to your microcontroller.
It doesn't matter what type your are using and how many digit your display has.
However, to make use of the brightness setting connect the pwm pins to the digit pins on the display.

With that done, you can import the library by downloading/cloning this repository and pasting the folder into the libraries folder of the Arduino IDE.
Now create a new Sketch, import the library and define your pins:
```cpp
#include "DonutStudioSevenSegment.h"

//                 a,  b, c, d, e, f,  g, dp
int segments[] = { 8, 12, 4, 5, 3, 7, 13, 2 };
//               d1, d2, d3, d4
int digits[] = { 11, 10, 6, 9 };
```
If you did not connect the decimal pin, just set its corresponding value to 0.
Also change the size of the digits array according to your amount of digits on your display.

Now you can create an instance of the controller class.
In the constructor you pass in your display type, the two arrays, amount of digits and refresh time.
```cpp
// display type: true=common anode; false=common cathode; segment pins; digit pins; 4 digits; 2ms refresh time
SegmentController disp = SegmentController(true, segments, digits, 4, 2);
```
To display something on the display you firstly have to call a display-function. More information can be found further dowm.
Finally, you have to call the `disp.refresh();` method in your loop.
Your sketch should look something like this:
```cpp
#include "DonutStudioSevenSegment.h"

int segments[] = { 8, 12, 4, 5, 3, 7, 13, 2 };
int digits[] = { 11, 10, 6, 9 };
SegmentController disp = SegmentController(true, segments, digits, 4, 2);

void setup() {
    disp.setInt(1234);
}
void loop() {
    disp.refresh();
}

```