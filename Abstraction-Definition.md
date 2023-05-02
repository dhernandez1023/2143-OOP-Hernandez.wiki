# Abstraction

In Object Oriented Programming, abstraction refers to programs only providing the necessary information and hiding the complex details that go into providing the necessary information. An example of this can be shown in abstract classes.

### Basic Code Example
```
#include <iostream>

using namespace std;

// Abstract class
class Shape {
public:
    virtual void draw() = 0;  // Pure virtual function

};

// Class derived from Shape
class Circle : public Shape {
public:
    void draw() {
        cout << "Drawing a circle." << endl;
    }
};
```
