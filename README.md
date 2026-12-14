# Shop-Inventory-System

[TEST_PLAN.md](https://github.com/user-attachments/files/36318482/TEST_PLAN.md)
[InventoryManagerTest.java](https://github.com/user-attachments/files/36318481/InventoryManagerTest.java)
[README.md](https://github.com/user-attachments/files/36318480/README.md)
[InventoryManager.java](https://github.com/user-attachments/files/36318479/InventoryManager.java)
[ShopInventoryApp.java](https://github.com/user-attachments/files/36318476/ShopInventoryApp.java)
[ProductNotFoundException.java](https://github.com/user-attachments/files/36318475/ProductNotFoundException.java)
[InventoryException.java](https://github.com/user-attachments/files/36318474/InventoryException.java)
[InventoryFullException.java](https://github.com/user-attachments/files/36318473/InventoryFullException.java)
[Category.java](https://github.com/user-attachments/files/36318471/Category.java)
[Product.java](https://github.com/user-attachments/files/36318470/Product.java)
## Overview

This is an improved version of the original console-based Shop Inventory project.
It retains the original purpose and core features:

- A fixed-size array holds up to 10 products.
- An `ArrayList` holds the product categories.
- Four categories are supplied when the program starts: Fruits, Bakery, Grains and Dairy.
- Product IDs and category IDs are generated automatically.
- A category is reused when a matching category name is entered (case-insensitive); otherwise a new category is created.
- Users can add products, view the inventory, view categories and view available products.
- Products with five or fewer units trigger the original low-stock warning.

The improvements add input validation, smaller methods, encapsulated model classes, restocking, clearer package organisation, custom exceptions and automated tests.

## Project structure

```text
ShopInventoryImproved/
├── src/
│   └── shopinventory/
│       ├── application/
│       │   └── ShopInventoryApp.java
│       ├── exception/
│       │   ├── InventoryException.java
│       │   ├── InventoryFullException.java
│       │   └── ProductNotFoundException.java
│       ├── model/
│       │   ├── Category.java
│       │   └── Product.java
│       └── service/
│           └── InventoryManager.java
├── test/
│   └── shopinventory/
│       └── InventoryManagerTest.java
├── docs/
│   └── TEST_PLAN.md
└── README.md
```

## Compile and run (Windows)

Open Command Prompt or the terminal in your IDE, change directory to the project folder, then run:

```bat
if not exist out mkdir out
javac -encoding UTF-8 -d out src\shopinventory\exception\*.java src\shopinventory\model\*.java src\shopinventory\service\*.java src\shopinventory\application\*.java
java -cp out shopinventory.application.ShopInventoryApp
```

The `-encoding UTF-8` option makes sure the `£` symbol compiles correctly on Windows. A JDK is required to compile and run Java source code. A free OpenJDK distribution can be used; a paid JDK is not required.

## Compile and run the automated tests

From the project folder:

```bat
if not exist out mkdir out
javac -encoding UTF-8 -d out src\shopinventory\exception\*.java src\shopinventory\model\*.java src\shopinventory\service\*.java test\shopinventory\InventoryManagerTest.java
java -cp out shopinventory.InventoryManagerTest
```

The tests use the Java standard library and do not require JUnit or another external dependency. They print a PASS line for each successful check and stop with an `AssertionError` if a check fails.

## Menu

1. Add a product
2. View inventory
3. View Product Categories
4. View Available Products
5. Restock a product
6. Exit

## Design notes

- `Product` is the single place where product rules are validated. Its `restock`, `isLowStock` and `isAvailable` methods keep product-related rules with the product, and `LOW_STOCK_THRESHOLD` names the original low-stock rule (five units).
- `Category` stores its products and exposes a read-only list to prevent outside code from changing the category's collection directly. Categories are equal when their IDs match.
- `InventoryManager` owns the product array and category list. It handles adding products, category matching, searching and restocking. It relies on `Product` and `Category` for validation, and registers a new category only after its product has been created successfully.
- `exception` package: `InventoryFullException` and `ProductNotFoundException` extend `InventoryException`. A shared parent lets the console interface catch every inventory-specific failure in one place, while invalid arguments still use `IllegalArgumentException`.
- `ShopInventoryApp` handles console input and output. Its input helpers give immediate feedback; the model classes still enforce the real rules, so the program stays correct if another interface is added later.
- The array holds products because the shop's capacity is fixed at ten; an `ArrayList` holds categories because their number is not known in advance.

## Scope and limitations

This remains a small console application rather than a database-backed stock system. It does not save products after the program closes. Product prices use `double` to keep the project at an introductory programming level; production financial software would normally use `BigDecimal`. `Product` has no subclasses: the only inheritance is the exception hierarchy, because adding product subclasses (for example perishable items) would be needed only if the shop had behaviour that differs by product type. Automated tests use a small hand-written runner rather than JUnit so that no external library is needed.

## Version control evidence

Use Git as you develop, committing meaningful changes as they are made. Do not create retrospective commits that imply work happened at a different time. Example commit messages for genuine development stages:

- `Create Product and Category model classes`
- `Add inventory manager and category matching`
- `Separate console menu from inventory logic`
- `Validate user input and add restocking`
- `Add automated inventory tests`
