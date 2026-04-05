# python-assignment-part2
# Restaurant Order Management System
**Course:** Data Structures Assignment — Part 2  
**Author:** [Your Name]  
**Language:** Python 3.x

---

## 📌 Project Overview
This project is a CLI-based management system for a restaurant. It demonstrates the effective use of Python's core data structures—specifically **nested dictionaries** and **lists of dictionaries**—to manage complex data relationships and business logic.

## 📂 Repository Structure
The project is organized as follows:
- `part2_order_system.py`: The main Python script containing the implementation for all four assignment tasks.
- `README.md`: This documentation file providing an overview and instructions.

## 🚀 Tasks Implemented

### 1. Menu Exploration
- Groups and prints menu items by category (Starters, Mains, Desserts).
- Computes menu statistics: total item count, availability count, and identifying the most expensive item.

### 2. Cart Operations
- A dynamic cart system that validates item existence and availability.
- Features logic to update quantities for existing items instead of creating duplicates.
- Generates a formatted **Order Summary** with Subtotal, GST (5%), and Total Payable.

### 3. Inventory Tracking
- Demonstrates the use of `copy.deepcopy()` to protect original data.
- Deducts items based on orders and triggers **Reorder Alerts** when stock reaches threshold levels.

### 4. Sales Log Analysis
- Analyzes multi-day sales data to find daily revenue.
- Identifies the best-selling day and the most frequently ordered item.
- Uses `enumerate` to output a clean, numbered transaction history.

## 🛠️ How to Run
1. Ensure you have **Python 3** installed.
2. Open your terminal or command prompt.
3. Navigate to the project directory:
   ```bash
   cd python-assignment-part2
