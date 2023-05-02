# Encapsulation
Encapsulation is when data members and member functions are all combined into one class and access to them is limited using specifiers like public, private, or protected.

### Example
In this example, int length and int width are both private data members and to access them, you will need to use the public member function setDimensions.

```
#include <iostream>

class Square {
private:
    int length;
    int width;

public:
    void setDimensions(int newLength, int newWidth) {
        length = newLength;
        width = newWidth;
    }
};
```