# Welcome Introduction Program

A simple Python project that collects user information and displays it in a clean and formatted way.

## Features
- Takes user input
- Stores data in variables
- Displays formatted output
- Beginner-friendly Python project

## Technologies Used
- Python 3

## How It Works
The program asks the user to enter:
- Name
- Age
- Hobby
- City

After taking the input, it prints the information in a professional format.

## Code Example

```python
print("=" * 40)
print("      WELCOME INTRODUCTION PROGRAM")
print("=" * 40)

# Taking user input
name = input("Enter your name: ")
age = int(input("Enter your age: "))
hobby = input("Enter your hobby: ")
city = input("Enter your city: ")

# Displaying output
print("\n" + "=" * 40)
print("         USER INFORMATION")
print("=" * 40)

print(f"👤 Name   : {name}")
print(f"🎂 Age    : {age} years old")
print(f"🎯 Hobby  : {hobby}")
print(f"🏙️ City   : {city}")

print("\nThank you for using the program!")
print("Have a wonderful day 😊")
print("=" * 40)