# Public
Public is an access specifier that allows a classes data members and member functions to be accessed outside of the class.

# Private
Private is an access specifier that will not allow a classes data members and member functions to be accessed outside of the class.

# Protected
Protected is an access specifier that will not allow a classes data members and member functions to be accessed outside of the class, but will allow for derived classes to access them.

### Example
Int width and int length will not be allowed to be accessed outside of the Square class, but the getArea() and Square() functions will.
```
#include <iostream>
using namespace std;

class Square {
private:
    int width;
    int length;

public:
    Square(int length, int width);

    // Member function
    int getArea();

};
```