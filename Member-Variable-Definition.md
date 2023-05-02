# Member Variable
A member variable is any data member that is declared inside of a class.

### Example
Int width and int length are both member variables.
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