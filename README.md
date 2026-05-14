question 1 

#include <iostream>
using namespace std;

void congratulate() {
    string name;

    cout << "Enter your name: ";
    cin >> name;

    cout << "Congratulations " << name << "!";
}

int main() {
    congratulate();

    return 0;
}

question 2 

#include <iostream>
using namespace std;

float addNumbers(float a, float b, float c, float d) {
    return a + b + c + d;
}

int main() {
    float sum;

    sum = addNumbers(2.5, 3.2, 4.1, 5.0);

    cout << "Sum = " << sum;

    return 0;
}

question 3 

#include <iostream>
using namespace std;

int fibonacci(int n) {
    if (n == 0)
        return 0;

    if (n == 1)
        return 1;

    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    int n;

    cout << "Enter number of terms: ";
    cin >> n;

    for (int i = 0; i < n; i++) {
        cout << fibonacci(i) << " ";
    }

    return 0;
}

question 4

Types of functions
Library (Built-in) Functions
Already provided by C++.
Example: sqrt(), pow(), strlen().
User-defined Functions
Created by the programmer.
How to implement a function

A function is implemented in 3 steps:

Function declaration (prototype)
int add(int, int);
Function definition
int add(int a, int b) {
    return a + b;
}
Function call
add(2, 3);

question 5

Yes.
A void function can take parameters, but it does not return a value.

Example:

#include <iostream>
using namespace std;

void greet(string name) {
    cout << "Hello " << name;
}

int main() {
    greet("John");

    return 0;
}

question 6

A recursive algorithm is an algorithm where a function calls itself repeatedly until a stopping condition is reached.

Factorial using recursion

Mathematically:

n!=n×(n−1)!

Example:

5!=5×4×3×2×1=120

n!=n×(n−1)!

#include <iostream>
using namespace std;

int factorial(int n) {
    if (n == 0 || n == 1)
        return 1;

    return n * factorial(n - 1);
}

int main() {
    int num;

    cout << "Enter a number: ";
    cin >> num;

    cout << "Factorial = " << factorial(num);

    return 0;
}


  thank you sir !!!!!
