BASICS

1. Variables

What it is:
A variable is a named container that stores data.

Think: a labeled box that holds a value.

Example:

int age = 18;     // stores whole number
double gpa = 3.7; // stores decimal
char grade = 'A'; // stores single character
2. Operators

What it is:
Operators are symbols that perform actions on variables.

Common ones:
+ add
- subtract
* multiply
/ divide
= assign value

Example:

int a = 10;
int b = 5;

int sum = a + b;      // 15
int diff = a - b;     // 5
int product = a * b;  // 50
int quotient = a / b; // 2
3. Types

What it is:
Types tell C++ what kind of data a variable stores.

Common types:
int → whole numbers
double → decimals
char → single character
string → text

Example:

int num = 10;
double price = 9.99;
char letter = 'X';
string name = "Yusuf";
4. Console I/O

What it is:
Used to print to the screen and get input from the user.

cout → output
cin → input

Example:

#include <iostream>
using namespace std;

int main() {
    int age;

    cout << "Enter your age: "; // output
    cin >> age;                 // input

    cout << "You are " << age << " years old." << endl;

    return 0;
}

Super Simple Summary
Variables = store data
Operators = do math/actions
Types = kind of data
Console I/O = talk to user






SELECTION

1. Boolean Statements

What it is:
A Boolean statement is something that is either true or false.

Think: a yes/no question.

Common comparisons:
== equal
!= not equal
> greater than
< less than
>=, <=

Example:

int x = 10;

bool result = (x > 5); // true
bool check = (x == 3); // false
2. if / else

What it is:
Lets your program make decisions.

Think: “If this is true → do this, otherwise → do something else”

Example:

int age = 18;

if (age >= 18) {
    cout << "Adult";
} else {
    cout << "Minor";
}
3. switch

What it is:
Used when you have many specific cases for one variable.

Think: cleaner than many if statements.

Example:

int day = 2;

switch (day) {
    case 1:
        cout << "Monday";
        break;
    case 2:
        cout << "Tuesday";
        break;
    default:
        cout << "Other day";
}
4. Nested if / else

What it is:
An if statement inside another if.

Think: check something, then check deeper.

Example:

int age = 20;
bool hasID = true;

if (age >= 18) {
    if (hasID) {
        cout << "Allowed in";
    } else {
        cout << "Need ID";
    }
} else {
    cout << "Too young";
}
5. Multi-way if / else

What it is:
Checking multiple conditions in order.

Think: more than just two choices.

Example:

int score = 85;

if (score >= 90) {
    cout << "A";
} else if (score >= 80) {
    cout << "B";
} else if (score >= 70) {
    cout << "C";
} else {
    cout << "F";
}
Super Simple Summary
Boolean = true/false
if/else = 2 choices
switch = many fixed choices
nested if = inside another if
multi-way = many conditions


LOOPS

1. while loop

What it is:
Repeats code as long as something is true

Important words:

Condition = the rule being checked (true or false)

👉 Example condition: num != 0 → “num is NOT 0”

Example:

int num;
int sum = 0;

cout << "Enter numbers (0 to stop): ";
cin >> num;

while (num != 0) {   // condition = num is not 0
    sum += num;      // add number to sum
    cin >> num;      // ask again (IMPORTANT: updates condition)
}

cout << "Sum = " << sum;

Key idea:
If you don’t update num, the loop runs forever ❗

2. do-while loop

What it is:
Runs the code once first, then checks condition

Why it matters:
Even if condition is false, it still runs one time

Example:

int choice;

do {
    cout << "Enter 1 to continue, 0 to stop: ";
    cin >> choice;
} while (choice != 0);

Key idea:

Code runs → THEN condition checked
3. for loop

What it is:
A loop where everything is written in one line

Structure:
for (initialization; condition; update)
What each word means:
Initialization → starting value
👉 where the loop begins
Condition → rule to keep looping
👉 loop runs while this is true
Update → how the variable changes each time
👉 usually +1 or -1
Example:
for (int i = 1; i <= 5; i++)

Break it down:

int i = 1 → initialization (start at 1)
i <= 5 → condition (keep going until 5)
i++ → update (add 1 each time)
Full Example:
for (int i = 1; i <= 5; i++) {
    cout << i << endl;
}

👉 Output:

1
2
3
4
5
4. Nested loops

What it is:
A loop inside another loop

Simple idea:

Outer loop = rows
Inner loop = columns
Example:
for (int i = 1; i <= 3; i++) {        // outer loop
    for (int j = 1; j <= 2; j++) {    // inner loop
        cout << "* ";
    }
    cout << endl;
}

👉 Output:

* * 
* * 
* * 

Key idea:
Inner loop runs fully every time outer loop runs

5. break & continue
break

What it does:
Stops the loop completely

for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        break; // stops everything
    }
    cout << i << endl;
}

👉 Output:

1
2
continue

What it does:
Skips just one loop round

for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        continue; // skip 3
    }
    cout << i << endl;
}

👉 Output:

1
2
4
5
🔑 Beginner Summary (super clear)
Condition = rule (true/false)
Initialization = starting point
Update = how it changes each loop
while → check first, then run
do-while → run first, then check
for → everything in one line
nested → loop inside loop
break → stop loop
continue → skip one turn


FUNCTIONS

1. Return Type

What it is:
The type of value a function gives back

Important words:

Return = send a value back
Type = kind of data (int, double, etc.)

👉 Example:

int add(int a, int b) {
    return a + b;
}

Break it down:

int → return type (it returns a whole number)
return a + b; → sends answer back
Using it:
int result = add(3, 4); // result = 7
Special case:
void sayHi() {
    cout << "Hi!";
}

👉 void = returns nothing

2. Arguments

What it is:
Values you give to a function

Important words:

Argument = actual value (like 3, 4)
Parameter = variable inside function (a, b)
Example:
int multiply(int a, int b) {
    return a * b;
}

Call it:

multiply(2, 5);

👉 2, 5 = arguments
👉 a, b = parameters

3. Variable Scope

What it is:
Where a variable can be used in your program

Important words:

Scope = where the variable exists
Example:
void test() {
    int x = 10; // local variable
    cout << x;
}

int main() {
    // cout << x; ❌ ERROR (x doesn't exist here)
}

👉 x only works inside test()

Global variable:
int x = 5; // global

int main() {
    cout << x; // works
}
4. Call by Value vs Call by Reference

Call by Value

What it is:
A copy of the variable is sent

👉 Changes do NOT affect original

void change(int x) {
    x = 100;
}

int main() {
    int num = 5;
    change(num);
    cout << num; // still 5
}

Call by Reference

What it is:
The actual variable is sent

👉 Changes DO affect original

Important symbol:

& = reference (means “use original variable”)
Example:
void change(int &x) {
    x = 100;
}

int main() {
    int num = 5;
    change(num);
    cout << num; // now 100
}

✅ Pass by Value
A copy of the variable is sent to the function.
Changes inside the function do NOT affect the original variable in main().
The original value in main() stays the same no matter what the function does.

Analogy: You give someone a photocopy of a document—they can scribble all they want, but your original stays intact.

✅ Pass by Reference
The function receives a reference (alias) to the original variable using &.
Changes inside the function DO affect the original variable in main().
Any modification is immediately reflected in main().

Analogy: You hand someone your actual document—they’re writing on the original, so changes are permanent.

🔑 Quick Memory Tip
Value = copy → safe
Reference = original → can change
Optional Visual:
Pass by value:
main:num -> 5
function:x -> copy of 5
change x = 100
main:num -> 5 (unchanged)

Pass by reference:
main:num -> 5
function:x -> alias to num
change x = 100
main:num -> 100 (changed)

🔑 Super Clear Summary
Return type → what comes back
Arguments → values you give
Scope → where variable works
Call by value → copy (no change outside)
Call by reference → real variable (changes outside)
⚠️ Common Beginner Mistakes
Forgetting return in non-void functions
Mixing up argument vs parameter
Trying to use variables outside their scope
Forgetting & when using reference


FILE I/O

1. Input and Output Streams

What it is:
Streams are how data flows in and out of your program

Important words:

Input = data coming INTO program
Output = data going OUT
Stream = flow of data
Types:
cin → input from keyboard
cout → output to screen
ifstream → input from file
ofstream → output to file
Example:
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ofstream outFile; // output to file
    outFile.open("test.txt");

    outFile << "Hello file!" << endl;

    outFile.close();
}

👉 This sends text into a file instead of the screen

2. Opening and Closing Files

What it is:
You must open a file before using it, and close it when done

Important words:

open() = connect program to file
close() = disconnect (very important!)
Example:
ofstream file;

file.open("data.txt");  // open file

file << "Saving data";

file.close();           // always close!
Why closing matters:
Saves data properly
Prevents errors
Frees memory
3. Reading from and Writing to Files
Writing to a file

What it is:
Sending data INTO a file

ofstream file("numbers.txt");

file << 10 << endl;
file << 20 << endl;

file.close();

👉 File now contains:

10
20
Reading from a file

What it is:
Getting data OUT of a file

#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ifstream file("numbers.txt");
    int num;

    while (file >> num) {  // keeps reading until no data left
        cout << num << endl;
    }

    file.close();
}
🔑 Important line explained:
while (file >> num)

👉 Means:

Try to read a number
If it works → keep looping
If no more data → stop
⚠️ Common Beginner Mistakes
Forgetting #include <fstream>
Not calling close()
Trying to read a file that doesn’t exist
Mixing up ifstream vs ofstream
🔑 Super Clear Summary
Stream = flow of data
ifstream = read from file
ofstream = write to file
open() = start using file
close() = finish using file
file >> x = read
file << x = write
