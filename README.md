# C Switch Case 

This repository contains simple and beginner-friendly C programs
to understand the Switch Case statement, its syntax,
working process, and practical examples.

---

## 🔹 What is Switch Case in C?

Switch is a decision control statement in C.

It allows a variable (or expression) to be tested against
multiple constant values and executes the matching case block.

👉 In simple words:
Switch is used when we have multiple choices for one variable.

---

## 🔹 Why Do We Use Switch?

We use switch when:

✔ There are multiple conditions based on one variable  
✔ We want cleaner and more readable code  
✔ We want to avoid long if-else-if ladders  
✔ We need structured decision making  

---

## 🔹 Syntax of Switch Case in C

switch(expression) {

  case constant1:
        // statements
        break;

  case constant2:
        // statements
        break;

  case constant3:
        // statements
        break;

  default:
        // default statements
}

---

## 🔹 How Switch Works

1. Expression is evaluated once.
2. It compares with each case constant.
3. If a match is found, that case block executes.
4. break statement stops further execution.
5. If no case matches, default block executes.

---

## 🔹 Example Program

#include<stdio.h>

int main() {

  int choice = 2;

  switch(choice) {

  case 1:
            printf("Option 1 Selected");
            break;

  ase 2:
            printf("Option 2 Selected");
            break;

  case 3:
            printf("Option 3 Selected");
            break;

  default:
            printf("Invalid Choice");
    }

   return 0;
}

---

## 🔹 Important Notes

✔ case values must be constants  
✔ break is important to prevent fall-through  
✔ default is optional but recommended  
✔ switch works with int, char (not float or double)  

---

## 🔹 Purpose of This Repository

✔ To understand switch statement clearly  
✔ To practice multiple condition handling  
✔ To compare switch with if-else  
✔ To learn break and default usage  
✔ To strengthen C programming fundamentals  

---

# 👩‍💻 Author

Sri Dhanya  
