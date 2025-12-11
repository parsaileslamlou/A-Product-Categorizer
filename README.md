# Product Organizer System

**Overview / Summary**

This project implements a flexible product organizer using **object-oriented design** and **polymorphism** in C++. Key advanced concepts demonstrated:

- **Inheritance and virtual methods** for a common `Product` interface  
- **Polymorphic behavior** allowing storage and management of different product types via base-class pointers  
- **Dynamic memory management** with proper allocation/deallocation  
- **Robust keyword search** with case-insensitive matching and whitespace handling  
- **Formatted output** using `iomanip` for clean, precise product information  
- **Test-driven validation** using `assert()` for correctness  

The system models a professional-quality inventory management framework suitable for retail, e-commerce, or cataloging applications.

---

## Product Base Module

Defines the common interface for all product types.

**Implemented capabilities:**
- Stores product `name` and `price`  
- Provides read-only accessors (`getName()`, `getPrice()`)  
- Virtual destructor for safe polymorphic deletion  
- Supports virtual methods for category identification, keyword matching, and info display  

This module provides a robust foundation for all derived product types.

---

## Book Module

Represents a book product with author information.

**Core functionality:**
- Stores and retrieves the `author`  
- Category: `"Book"`  
- Case-insensitive keyword matching against name and author  
- Displays formatted product info including author  

This module ensures accurate search and clean display for book products.

---

## Clothing Module

Represents a clothing product with size specification.

**Core functionality:**
- Stores and retrieves `size`  
- Category: `"Clothing"`  
- Case-insensitive keyword matching against name and size  
- Displays formatted product info including size  

Supports efficient tracking and filtering of apparel items.

---

## Electronics Module

Represents an electronic product with warranty information.

**Core functionality:**
- Stores and retrieves `warrantyMonths`  
- Category: `"Electronics"`  
- Case-insensitive keyword matching against name and warranty  
- Displays formatted product info including warranty period  

Facilitates cataloging of tech products with precise warranty details.

---

## Testing

The `main.cpp` file includes a comprehensive set of `assert()` tests verifying:

- Case-insensitive keyword matching for all product types  
- Empty or whitespace-only keyword rejection  
- Partial matches for name, author, size, or warranty fields  
- Polymorphic access via `Product*` pointers  
- Correct retrieval of name, price, and category  
- Formatted output through `printInfo()`  
- Proper memory management with `delete` of all dynamically allocated objects  

All tests pass and demonstrate correct behavior under normal and boundary conditions.

]
