# 🍋 Little Lemon Database

A comprehensive MySQL database management system for Little Lemon, a family-owned Mediterranean restaurant. This project demonstrates Python-MySQL integration using the `mysql-connector-python` library for efficient database operations, connection pooling, and stored procedures.

---

## 📋 Project Overview

Little Lemon is developing a Python-based application that connects with a MySQL database to manage:
- **Bookings** - Restaurant table reservations
- **Menu Items** - Food and drink offerings
- **Orders** - Customer orders and billing
- **Employees** - Staff management

The restaurant owner aims to leverage this stored data for data-driven decision-making to increase revenue.

---

## 🗄️ Database Schema

### Tables

| Table | Description | Key Fields |
|-------|-------------|------------|
| **MenuItems** | Menu offerings with pricing | ItemID, Name, Type, Price |
| **Menus** | Cuisine-based menu groupings | MenuID, ItemID, Cuisine |
| **Bookings** | Guest reservations | BookingID, TableNo, GuestName, BookingSlot, EmployeeID |
| **Orders** | Customer orders | OrderID, TableNo, MenuID, BookingID, BillAmount, Quantity |
| **Employees** | Staff information | EmployeeID, Name, Role, Address, Contact, Email, Salary |

### Entity Relationship

```
MenuItems ──┐
            ├── Menus (Cuisine groupings: Greek, Italian, Turkish)
            │
Employees ──┼── Bookings ── Orders
            │
```

---

## ⚙️ Features

### 1. Database Connection Management
- Establishes MySQL connection using `mysql-connector-python`
- Implements **connection pooling** with configurable pool size
- Error handling for connection failures

### 2. Stored Procedures

| Procedure | Description |
|-----------|-------------|
| `PeakHours()` | Identifies busiest hours based on booking counts |
| `GuestStatus()` | Returns guest order status based on assigned employee role |
| `BasicSalesReport()` | Generates sales statistics (total, average, min, max) |

### 3. Data Analysis & Reporting
- Manager identification queries
- Highest salary employee lookup
- Guest count by time range
- Waiting guests report (sorted by booking time)
- Upcoming bookings display for kitchen screen

### 4. Connection Pool Management
- Demonstrates handling multiple simultaneous connections
- Graceful handling of pool overflow scenarios
- Proper connection return and resource cleanup

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- MySQL Server
- Jupyter Notebook (optional, for interactive execution)

### Required Python Packages

```bash
pip install mysql-connector-python
```

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/erai221203/Little_Lemon_Database.git
   cd Little_Lemon_Database
   ```

2. **Start MySQL Server** and ensure it's running on localhost

3. **Configure Database Credentials**
   Update the connection parameters in the notebook:
   ```python
   connection = connector.connect(user="root", password="your_password")
   ```

4. **Run the Jupyter Notebook**
   ```bash
   jupyter notebook little_lemon.ipynb
   ```

---

## 📊 Sample Data

### Menu Items (Mediterranean Cuisine)
- **Starters**: Olives, Flatbread, Minestrone, Tomato bread, Falafel, Hummus
- **Main Courses**: Greek salad, Bean soup, Pizza, Kabasa
- **Desserts**: Greek yoghurt, Ice cream, Cheesecake
- **Drinks**: Athens White wine, Corfu Red Wine, Turkish Coffee

### Cuisines
- 🇬🇷 **Greek** - Menu ID: 1
- 🇮🇹 **Italian** - Menu ID: 2
- 🇹🇷 **Turkish** - Menu ID: 3

### Staff Roles
- Manager, Assistant Manager, Head Chef, Assistant Chef, Head Waiter, Receptionist

---

## 📈 Sample Outputs

### Peak Hours Analysis
```
booking_hour | number_of_bookings
19           | 2
15           | 1
17           | 1
18           | 1
20           | 1
```

### Guest Status Report
```
GuestFullName      | Status
Anna Iversen       | Ready to pay
Joakim Iversen     | Ready to pay
Vanessa McCarthy   | Ready to serve
Marcos Romero      | Preparing Order
Hiroki Yamane      | Ready to pay
Diana Pinto        | Order served
```

### Basic Sales Report
```
Total Sales    : $243
Average Sale   : $48.60
Min Bill Paid  : $37
Max Bill Paid  : $86
```

---

## 🛠️ Technologies Used

- **Python 3.10+**
- **MySQL 8.0+**
- **mysql-connector-python** - MySQL database adapter
- **Jupyter Notebook** - Interactive development environment

---

## 📁 Project Structure

```
Little_Lemon_Database/
├── README.md                 # Project documentation
├── little_lemon.ipynb        # Main Jupyter notebook with all implementations
└── .git/                     # Git repository
```

---

## 🎯 Learning Outcomes

This project demonstrates:
- ✅ Python-MySQL database connectivity
- ✅ CRUD operations (Create, Read, Update, Delete)
- ✅ Connection pooling for efficient resource management
- ✅ Stored procedures for reusable database logic
- ✅ Complex SQL queries with JOINs and aggregations
- ✅ Error handling and connection management best practices

---

## 👨‍💻 Author

**Erai**

---

## 📄 License

This project is part of the Meta Database Engineer Professional Certificate capstone project.

---

## 🙏 Acknowledgments

- Meta Database Engineer Professional Certificate
- Little Lemon Restaurant (Fictional business case)
