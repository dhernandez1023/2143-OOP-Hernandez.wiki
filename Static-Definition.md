# Static
When something is declared static in a class, it will belong only to that class and will be shared among all instances of the class. This can apply to member functions and data members.

### Example
In this example, there are 3 cube objects. The static data member, objectCount, was increment by 1 each time an instance of it was created. All 3 instances of Cube share objectCount being equal to 3.

![staticex](https://simplesnippets.tech/wp-content/uploads/2018/03/static_data_members_in_cpp-1280x720.png)