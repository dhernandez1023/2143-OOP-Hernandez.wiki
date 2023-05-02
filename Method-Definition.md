# Method
A method is a member function defined inside of a class. 

### Example
The getArea member function is a method of the Square class.

```
#include <iostream>
using namespace std;

class Square {
public:
    int width;
    int length;

    Square(int length, int width);

    // Member function
    int getArea();

};
```