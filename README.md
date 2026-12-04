# Purchase-entry
by the help of this code we can entre the new product of your company and also entre the quantity, price by which we ccan se  the bill and at last if you want to return the product you can do it also

# ABC COMPANY - PURCHASE AND RETURN MANAGEMENT SYSTEM

products = {}

company_name = "ABC Company"
total_purchase = 0
total_refund = 0


def add_product():
    global total_purchase

    print("\n========== ADD NEW PRODUCT ==========")

    name = input("Enter product name: ").strip().title()

    if not name:
        print("Product name cannot be empty!")
        return

    quantity = int(input("Enter quantity: "))
    price = float(input("Enter price per product: ₹"))

    if quantity <= 0 or price < 0:
        print("Invalid quantity or price!")
        return

    if name in products:
        products[name]["quantity"] += quantity
        products[name]["total_quantity"] += quantity
        products[name]["price"] = price
        products[name]["purchase_cost"] += quantity * price
    else:
        products[name] = {
            "quantity": quantity,
            "total_quantity": quantity,
            "price": price,
            "purchase_cost": quantity * price,
            "returned": 0,
            "refund": 0
        }

    total_purchase += quantity * price

    print("\nProduct added successfully!")
    print("Product:", name)
    print("Total cost: ₹", quantity * price)


def display_products():
    print("\n========== PURCHASE DETAILS ==========")

    if not products:
        print("No products available!")
        return

    print("-" * 90)
    print(f"{'Product':<15}{'Purchased':<12}"
          f"{'Returned':<12}{'Remaining':<12}"
          f"{'Price':<12}{'Cost':<12}")
    print("-" * 90)

    for name, details in products.items():

        print(f"{name:<15}"
              f"{details['total_quantity']:<12}"
              f"{details['returned']:<12}"
              f"{details['quantity']:<12}"
              f"₹{details['price']:<11.2f}"
              f"₹{details['purchase_cost']:.2f}")

    print("-" * 90)
    print(f"Total purchase amount: ₹{total_purchase:.2f}")
    print(f"Total refund amount: ₹{total_refund:.2f}")
    print(f"Net purchase cost: ₹{total_purchase-total_refund:.2f}")


def return_product():
    global total_refund

    print("\n========== RETURN DAMAGED PRODUCT ==========")

    name = input("Enter product name to return: ").strip().title()

    if name not in products:
        print("Product not found!")
        return

    details = products[name]

    print("Available quantity:", details["quantity"])
    print("Price per product: ₹", details["price"])

    quantity = int(input("Enter damaged quantity to return: "))

    if quantity <= 0:
        print("Invalid quantity!")
        return

    if quantity > details["quantity"]:
        print("You cannot return more than the available quantity!")
        return

    refund = quantity * details["price"]

    # Update product details
    details["quantity"] -= quantity
    details["returned"] += quantity
    details["refund"] += refund

    total_refund += refund

    print("\nProduct returned successfully!")
    print("Returned product:", name)
    print("Returned quantity:", quantity)
    print("Refund amount: ₹", refund)
    print("Remaining quantity:", details["quantity"])


def update_product():
    global total_purchase

    print("\n========== UPDATE PRODUCT ==========")

    name = input("Enter product name to update: ").strip().title()

    if name not in products:
        print("Product not found!")
        return

    details = products[name]

    print("\n1. Update product name")
    print("2. Update remaining quantity")
    print("3. Update product price")
    print("4. Update all details")

    choice = input("Enter your choice: ")

    if choice == "1":
        new_name = input("Enter new product name: ").strip().title()

        if not new_name:
            print("Invalid name!")
            return

        if new_name in products:
            print("This product name already exists!")
            return

        products[new_name] = products.pop(name)

        print("Product name updated successfully!")

    elif choice == "2":
        new_quantity = int(input("Enter new remaining quantity: "))

        if new_quantity < 0:
            print("Quantity cannot be negative!")
            return

        old_quantity = details["quantity"]
        difference = new_quantity - old_quantity

        details["quantity"] = new_quantity
        details["total_quantity"] += difference
        details["purchase_cost"] += difference * details["price"]
        total_purchase += difference * details["price"]

        print("Quantity updated successfully!")

    elif choice == "3":
        new_price = float(input("Enter new price: ₹"))

        if new_price < 0:
            print("Price cannot be negative!")
            return

        old_cost = details["purchase_cost"]
        details["price"] = new_price

        # Recalculate cost of remaining products
        details["purchase_cost"] = (
            details["total_quantity"] * new_price
        )

        total_purchase += details["purchase_cost"] - old_cost

        print("Price updated successfully!")

    elif choice == "4":
        new_quantity = int(input("Enter new remaining quantity: "))
        new_price = float(input("Enter new price: ₹"))

        if new_quantity < 0 or new_price < 0:
            print("Invalid quantity or price!")
            return

        old_cost = details["purchase_cost"]

        details["total_quantity"] = (
            new_quantity + details["returned"]
        )
        details["quantity"] = new_quantity
        details["price"] = new_price
        details["purchase_cost"] = (
            details["total_quantity"] * new_price
        )

        total_purchase += details["purchase_cost"] - old_cost

        print("Product details updated successfully!")

    else:
        print("Invalid choice!")


def return_report():
    print("\n========== RETURN REPORT ==========")

    found = False

    for name, details in products.items():

        if details["returned"] > 0:
            found = True

            print("\nProduct:", name)
            print("Returned quantity:", details["returned"])
            print("Refund amount: ₹", details["refund"])

    if not found:
        print("No products have been returned yet.")

    print("\nTotal refund: ₹", total_refund)


# MAIN PROGRAM

while True:

    print("\n")
    print("=" * 45)
    print("       ABC COMPANY MANAGEMENT SYSTEM")
    print("=" * 45)

    print("1. Add new product")
    print("2. Display purchase details")
    print("3. Return damaged product")
    print("4. Update product details")
    print("5. View return report")
    print("6. Exit")

    choice = input("\nEnter your choice: ")

    if choice == "1":
        add_product()

    elif choice == "2":
        display_products()

    elif choice == "3":
        return_product()

    elif choice == "4":
        update_product()

    elif choice == "5":
        return_report()

    elif choice == "6":
        print("\n========== FINAL BILL ==========")
        print("Company:", company_name)
        print("Total purchase: ₹", total_purchase)
        print("Total refund: ₹", total_refund)
        print("Net cost: ₹", total_purchase - total_refund)
        print("\nThank you for using the system!")
        break

    else:
        print("Invalid choice! Please try again.")
