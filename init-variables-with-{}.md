# Why is so important the use of {} in variable initialization

The difference between int var; and int var{0}; inn C++ is related to the initialization of the variable.

"int var;" → is a declaration without initialization (variable "var" is declared, but it´s value is still undefined).

Depending on the context, it´s value can be undefined or contain trash memory. In case "var" is a local variable, it´s value will be undefined until some data would be assigned to it.

On the other hand, "int var{0}" → uses an initialization with brackets {} (c++11 and furthers). This initializes the value with 0 since the begining.

## Uniform initialization

The sintaxis {} is commonly known as **uniform initialization**, and it´s been introduced in c++11.

This one it´s safer because it avoid dangerous implicit conversions.

This kind of initialization works properly with complex types and avoid initialization ambiguities.

## Example of the difference

#include <iostream>

int main() 
{

    int a;        // Non initialized (can contain trash)
    int b{0};     // Initialzed to 0

    std::cout << "a: " << a << std::endl;  // Can print random values
    std::cout << "b: " << b << std::endl;  // Will always print 0

    return 0;
}

## Conclusion

✔ To use {} is highly recommended, specially in modern c++, because avoids initialization problems and unexpected conversions. ❌ Not to initialize a variable (int var;) may cause errors if it´s used before assigning a value.
