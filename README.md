Discount Calculator
This Python script is a simple console application that calculates the final price of an item after applying a discount. It's a great example of using functions, conditional logic, and basic user input in Python.

Features
Conditional Discount: The program only applies a discount if the percentage is 20% or higher. If the discount is less than 20%, the original price is returned.

Function-Based Logic: The core logic is contained within a dedicated function, calculate_discount(price, discount_percent), promoting clean and reusable code.

Interactive Interface: The script prompts the user to input the original price and discount percentage.

Robust Error Handling: It includes a try-except block to prevent the program from crashing if a user enters text or other non-numeric characters.

How to Run the Script
Prerequisites: Ensure you have Python 3 installed on your system. You can download it from the official Python website.

Save the file: Save the provided code as a Python file named discount_calculator.py.

Open your terminal: Navigate to the directory where you saved the file using your terminal or command prompt.

Execute the script: Run the program by typing the following command:

Bash

python discount_calculator.py

Example Usage
Example 1: Discount Applied
In this scenario, a 25% discount is applied to a $100 item.

$ python discount_calculator.py
Enter the original price of the item: 100
Enter the discount percentage: 25
The final price after the discount is: $75.00

Example 2: No Discount Applied
Here, a 15% discount is too low, so the original price is returned.

$ python discount_calculator.py
Enter the original price of the item: 50
Enter the discount percentage: 15
No discount applied. The original price is: $50.00

Example 3: Handling Invalid Input
The program handles non-numeric input gracefully, preventing a crash.

$ python discount_calculator.py
Enter the original price of the item: fifty
Invalid input. Please enter numerical values for price and percentage.