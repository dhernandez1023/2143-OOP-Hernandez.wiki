# Object
An object is just an instance of a class. It can hold data and do different actions based on member functions provided by the class.

### Example

```
#include <iostream>
using namespace std;

// Class definition with no implementation
class Square {
public:
    // Data members
    int length;
    int width;

    // Constructors
    Square();

    Square(int length, int width);

    // Member function
    int getArea();

};

int main() {
    
    // Initialization of an object and adding data
    Square sq1;
    sq1.width = 5;
    sq1.length = 5;

    // Member function call to get area of object sq1
    sq1.getArea();
}
```