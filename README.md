Expense Tracker

Difficulty

⭐⭐⭐ Medium

---

Real-World Problem

Have you ever wondered where your money goes every month?

Example:

Category| Amount
Food| ₹500
Travel| ₹300
Recharge| ₹200
Movies| ₹400

Total Expense

₹1400

An Expense Tracker helps us:

- Add Expenses
- View Expenses
- Calculate Total Expenses
- Delete Expenses
- Exit the Program

---

Concepts Covered

Concept| Used
Variables| ✅
Lists| ✅
Dictionaries| ✅
Loops| ✅
if-elif-else| ✅
CRUD Operations| ✅
Calculations| ✅
Menu Driven Program| ✅

---

How Will We Store Expenses?

Each expense contains:

- Category
- Amount

Example:

expense = {
    "category": "Food",
    "amount": 500
}

We store all expenses inside a list:

expenses = []

---

Visualizing the Data

After adding two expenses:

expenses = [
    {
        "category": "Food",
        "amount": 500
    },
    {
        "category": "Travel",
        "amount": 300
    }
]

Explanation

- List → Stores multiple expenses
- Dictionary → Stores details of one expense

---

Program Menu

===== EXPENSE TRACKER =====

1. Add Expense
2. View Expenses
3. Total Expense
4. Delete Expense
5. Exit

---

Feature 1: Add Expense

User enters:

Food
500

Stored as:

{
    "category": "Food",
    "amount": 500
}

Added to:

expenses = [
    {
        "category": "Food",
        "amount": 500
    }
]

---

Feature 2: View Expenses

Suppose:

expenses = [
    {"category": "Food", "amount": 500},
    {"category": "Travel", "amount": 300}
]

Output:

1 Food 500
2 Travel 300

---

Feature 3: Calculate Total Expense

Example Data:

Food    500
Travel  300
Movie   200

Calculation:

total = 0

Loop 1:

total = 500

Loop 2:

total = 800

Loop 3:

total = 1000

Output:

Total Expense = 1000

---

Feature 4: Delete Expense

Suppose:

1 Food
2 Travel
3 Movie

User enters:

2

Code:

expenses.pop(1)

Removed:

Travel

Remaining:

Food
Movie

---

Feature 5: Exit

print("Thank You")
break

Program stops running.

---

Complete Program

expenses = []

while True:

    print("\n===== EXPENSE TRACKER =====")

    print("1. Add Expense")
    print("2. View Expenses")
    print("3. Total Expense")
    print("4. Delete Expense")
    print("5. Exit")

    choice = input("Enter Choice: ")

    if choice == "1":

        category = input("Enter Category: ")

        amount = float(
            input("Enter Amount: ")
        )

        expense = {
            "category": category,
            "amount": amount
        }

        expenses.append(expense)

        print("Expense Added Successfully")

    elif choice == "2":

        if len(expenses) == 0:

            print("No Expenses Found")

        else:

            print("\nExpenses:")

            for i in range(len(expenses)):

                print(
                    i + 1,
                    expenses[i]["category"],
                    expenses[i]["amount"]
                )

    elif choice == "3":

        total = 0

        for expense in expenses:

            total += expense["amount"]

        print("Total Expense =", total)

    elif choice == "4":

        if len(expenses) == 0:

            print("No Expenses Available")

        else:

            expense_no = int(
                input("Enter Expense Number: ")
            )

            expenses.pop(expense_no - 1)

            print("Expense Deleted")

    elif choice == "5":

        print("Thank You")

        break

    else:

        print("Invalid Choice")

---

Sample Run

===== EXPENSE TRACKER =====

1. Add Expense
2. View Expenses
3. Total Expense
4. Delete Expense
5. Exit

Enter Choice: 1

Enter Category: Food
Enter Amount: 500

Expense Added Successfully

Enter Choice: 1

Enter Category: Travel
Enter Amount: 300

Expense Added Successfully

Enter Choice: 2

Expenses:
1 Food 500
2 Travel 300

Enter Choice: 3

Total Expense = 800

---

Main Learning Outcome: List of Dictionaries

expenses = [
    {
        "category": "Food",
        "amount": 500
    },
    {
        "category": "Travel",
        "amount": 300
    }
]

Remember

- One Dictionary = One Expense
- List = Collection of Expenses

This is one of the most important data structures used in real-world Python applications.

---

Project Summary

This Expense Tracker project helps users manage daily expenses using Python. It demonstrates how Lists and Dictionaries work together to store and manage data while practicing CRUD operations, loops, conditions, and calculations.