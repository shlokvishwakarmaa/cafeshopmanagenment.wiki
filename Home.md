Welcome to the cafeshopmanagenment wiki!
# --------------------------------------------
# Cafe Management System – Console Application
# --------------------------------------------

import sys
import time

# ---------------------------
# Initial Menu & Inventory
# ---------------------------
menu = {
    "Coffee": 50,
    "Tea": 30,
    "Sandwich": 80,
    "Burger": 120,
    "Pizza": 180
}

inventory = {
    "Coffee": 20,
    "Tea": 30,
    "Sandwich": 15,
    "Burger": 10,
    "Pizza": 8
}


# ---------------------------
# Helper Functions
# ---------------------------
def show_menu():
    print("\n------- MENU -------")
    for item, price in menu.items():
        print(f"{item:10} : ₹{price} ({inventory[item]} available)")
    print("---------------------\n")


def take_order():
    bill = 0
    order_list = []

    while True:
        show_menu()
        item = input("Enter item to order (or 'done' to finish): ").title()

        if item.lower() == 'done':
            break

        if item not in menu:
            print("❌ Item not found in menu.")
            continue

        qty = int(input(f"Enter quantity of {item}: "))

        if qty > inventory[item]:
            print(f"❌ Only {inventory[item]} {item} left in stock.")
            continue

        cost = menu[item] * qty
        bill += cost
        inventory[item] -= qty

        order_list.append((item, qty, cost))
        print(f"✔ Added {qty} {item}(s) — ₹{cost}")

    return order_list, bill


def print_bill(order_list, total):
    print("\n======= BILL RECEIPT =======")
    for item, qty, cost in order_list:
        print(f"{item:10} x {qty} = ₹{cost}")
    print("-----------------------------")
    print(f"Total Bill: ₹{total}")
    print("=============================\n")


def admin_panel():
    while True:
        print("\n----- ADMIN PANEL -----")
        print("1. Add Menu Item")
        print("2. Update Price")
        print("3. Update Inventory")
        print("4. View Menu")
        print("5. Back")
        
        choice = input("Enter choice: ")

        if choice == "1":
            item = input("Enter new item name: ").title()
            price = int(input("Enter price: "))
            stock = int(input("Enter starting stock: "))
            menu[item] = price
            inventory[item] = stock
            print("✔ Item added successfully.")

        elif choice == "2":
            item = input("Enter item name to update price: ").title()
            if item in menu:
                new_price = int(input("Enter new price: "))
                menu[item] = new_price
                print("✔ Price updated.")
            else:
                print("❌ Item not found.")

        elif choice == "3":
            item = input("Enter item name to update stock: ").title()
            if item in inventory:
                new_stock = int(input("Enter new stock quantity: "))
                inventory[item] = new_stock
                print("✔ Stock updated.")
            else:
                print("❌ Item not found.")

        elif choice == "4":
            show_menu()

        elif choice == "5":
            break

        else:
            print("❌ Invalid choice, try again.")


# ---------------------------
# Main Program Loop
# ---------------------------
def main():
    while True:
        print("\n==== CAFE MANAGEMENT SYSTEM ====")
        print("1. Customer Order")
        print("2. Admin Panel")
        print("3. Exit")

        choice = input("Enter choice: ")

        if choice == "1":
            order, total_bill = take_order()
            print_bill(order, total_bill)

        elif choice == "2":
            password = input("Enter admin password: ")
            if password == "admin123":
                admin_panel()
            else:
                print("❌ Incorrect password.")

        elif choice == "3":
            print("Exiting... Thank you!")
            time.sleep(1)
            sys.exit()

        else:
            print("❌ Invalid choice, try again.")


# Run the system
if __name__ == "__main__":
    main()
