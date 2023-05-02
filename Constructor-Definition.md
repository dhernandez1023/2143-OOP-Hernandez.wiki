# Constructor
A constructor is a special member function that will create an object. 

### Example
Square has a default constructor that will create an object with the default values 10 for length and 5 for width. There is also an overloaded constructor that you can pass your own values into and it will create an object with those values.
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