# Virtual
The keyword virtual is used to declare a member function in a base class that will be overriden by a member function in a derived class.

### Example
This will print "Inside Derived"
```
#include <iostream>
using namespace std;

class Base {
   public:
    virtual void print() {
        cout << "Inside Base" << endl;
    }
};

class Derived : public Base {
   public:
    void print() {
        cout << "Inside Derived" << endl;
    }
};

int main() {
    Base *base1 = new Derived;
    
    base1->print();

    return 0;
}
```