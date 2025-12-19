# Calculator
# This is my First Project in Python 
import math

def addition(a, b):
    return a + b
def subtraction(a, b):
    return a - b
def multiply(a, b):
    return a * b
def divide(a, b):
    return "Error" if b == 0 else a / b
def power(a, b):
    return a ** b
def square_root(a):
    return "Error" if a < 0 else math.sqrt(a)
def modulus(a, b):
    return "Error" if b == 0 else a % b
def percentage(a, b):
    return "Error" if b == 0 else (a / b) * 100


while True:
    print("\n===== Calculator =====")
    print("1. Add")
    print("2. Subtract")
    print("3. Multiply")
    print("4. Divide")
    print("5. Power")
    print("6. Square Root")
    print("7. Modulus")
    print("8. Percentage")
    print("9. Exit")

  choice = input("Enter choice (1-9): ")

   if choice == "9":
        print("Exit")
        break

   elif choice in ["1","2","3","4","5","7","8"]:
        a = float(input("Enter first number: "))
        b = float(input("Enter second number: "))

   if choice == "1":
            print("Result:", addition(a, b))
        elif choice == "2":
            print("Result:", subtraction(a, b))
        elif choice == "3":
            print("Result:", multiply(a, b))
        elif choice == "4":
            print("Result:", divide(a, b))
        elif choice == "5":
            print("Result:", power(a, b))
        elif choice == "7":
            print("Result:", modulus(a, b))
        elif choice == "8":
            print("Result:", percentage(a, b))

   elif choice == "6":
        a = float(input("Enter number: "))
        print("Result:", square_root(a))

   else:
        print("Invalid choice")
