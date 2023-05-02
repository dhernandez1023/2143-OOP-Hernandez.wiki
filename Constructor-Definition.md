# Constructor
A constructor is a special member function that will create an object. 

### Example

```
#include <iostream>

class Square {
public:
    int length;
    int width;

    // Default Constructor
    Square() {
        length = 10;
        width = 5;

    // Overloaded Constructor
    Square(int l, int w) {
        length = l;
        width = w;
    }
};
```