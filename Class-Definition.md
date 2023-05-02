# Class
A class is a data type that is defined by the programmer that acts like a layout for an object. A class can contain data members and member functions. 

### Basic Code Example
```
#include <iostream>
using namespace std;

// Class definition with no implementation
class Square {
public:
    // Constructor
    Square(int length, int width);

    // Member functions
    int getArea();
    int getPerimeter();

    // Member variables (attributes)
    int width;
    int height;
};
```
